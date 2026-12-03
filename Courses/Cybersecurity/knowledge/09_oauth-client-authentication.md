# OAuth 2 y autenticación entre servicios

*Origen: caso real en el trabajo (empresa A ↔ capa de integración C ↔ cliente financiero B).*

## Client Credentials: secreto y token NO son alternativas

Es el flujo de OAuth 2 para comunicación servicio a servicio, sin usuario de por medio:

1. El backend envía `client_id` + credencial del cliente al **servidor de autorización** (`/token`).
2. Recibe un **access token** de corta duración.
3. En cada llamada a la API envía **solo el token**: `Authorization: Bearer <token>`.
4. **Reutiliza el token** hasta que caduque. Pedir uno nuevo en cada llamada es un mal uso.

Enviar `client_id`/`client_secret` directamente a la API en cada llamada **no es OAuth 2**: es auth básica o una API key. Todos los flujos de OAuth (Authorization Code, Client Credentials, Device Code...) terminan en un access token; se diferencian en **cómo se obtiene**.

## Por qué dos pasos: cambiar un secreto largo por un token corto

- **Ventana de daño**: si se filtra un token, caduca solo en minutos u horas. Un secreto filtrado sirve hasta que alguien se da cuenta.
- **Exposición inversa al valor**: el secreto viaja **solo al servidor de autorización**, una vez por hora. El token viaja en **cada llamada**, a muchas APIs, y puede acabar en logs. Lo que más se expone es lo que menos vale.
- **Alcance limitado**: el token lleva scopes y audiencia concretos; el secreto da acceso a todo lo que puede pedir el cliente.
- **Revocación**: un JWT normalmente **no se puede revocar** de forma inmediata, porque la API no consulta a nadie. Por eso se hace corto. Lo que se revoca es el secreto o el refresh token.

### En AWS es el mismo patrón

| OAuth 2 | AWS |
|---|---|
| `client_id` | Access Key ID |
| `client_secret` | Secret Access Key (usuario IAM, larga duración) |
| Servidor de autorización `/token` | **STS** (`AssumeRole`) |
| Access token | Credenciales temporales (AccessKeyId + SecretAccessKey + **SessionToken**, de 15 min a 12 h) |

Mejor aún: los **roles de IAM** en Lambda, Glue o EC2 **nunca tienen un secreto de larga duración**, porque reciben credenciales temporales de forma automática. Secrets Manager es otra cosa: **guarda** secretos, no los cambia por tokens.

### Cómo verifica la API un JWT sin llamar a nadie

Estructura: `header.payload.signature`, cada parte en Base64URL. La **firma es la tercera parte** y se calcula sobre `header + "." + payload`. Si se cambia un solo carácter de las dos primeras partes, la firma deja de cuadrar.

El JWT va **firmado** por el servidor de autorización:
- **RS256/ES256** (asimétrico): firma con su privada; la API verifica con la **pública** (publicada en un endpoint JWKS). Es la opción preferida: la API puede verificar pero **no fabricar** tokens.
- **HS256** (HMAC): firma y verificación con la misma clave compartida. Cada API que verifica **también podría fabricar** tokens. Con muchas APIs, eso multiplica el riesgo.

### Ataques al campo `alg`: nunca confiar en el header para decidir cómo verificar

El header lo controla el atacante. Si la librería usa el `alg` *del token* para decidir cómo verificarlo, **el token le dice al verificador cómo verificarse a sí mismo**.

- **`alg: none`**: la especificación permite JWT "sin firma". Algunas librerías lo aceptaban: el atacante pone `none`, borra la firma y cualquier payload pasa como válido.
- **Confusión de algoritmo (RS256 → HS256)**: el servidor verifica con su clave **pública** (RS256). El atacante cambia a `HS256` y firma con HMAC usando **esa clave pública como secreto**, que es pública y la tiene cualquiera. Una librería ingenua usa "la clave que tiene" con el algoritmo que dice el token, y el resultado es válido.

**Defensa**: el algoritmo esperado se fija **en el servidor** (lista permitida explícita), se exige la firma y se rechaza `none`. Esto aplica a simétrico y asimétrico; la confusión de algoritmo, de hecho, ataca la configuración asimétrica.

Principio general: **un dato que controla el atacante nunca decide qué control de seguridad se aplica.**

**Un JWT está firmado, no cifrado**: el payload es Base64 y cualquiera puede leerlo. No hay que meter datos sensibles en él.

## Cómo se autentica el cliente: secreto vs par de claves

- **`client_id`**: solo un identificador, como un nombre de usuario. **No es secreto** y **no es la clave pública**.

| | `client_secret` | Par de claves (`private_key_jwt`, mTLS) |
|---|---|---|
| Modelo | Simétrico: lo conocen ambas partes | Asimétrico: la privada solo la tiene el cliente |
| Cómo se demuestra | **Se envía** el secreto | Se **firma**; la privada nunca viaja |
| Lo que guarda el servidor | El secreto (o su hash) | La pública: si se filtra, no pasa nada |
| No repudio | No | Sí |
| Complejidad | Baja | Media/alta |

Analogías: SSH con contraseña vs SSH con llave. **AWS**: Access Key ID = `client_id`, Secret Access Key = `client_secret` (SigV4 = HMAC, ver [05_non-repudiation.md](05_non-repudiation.md)).

## Cuándo usar cada uno

**`client_secret`** es razonable cuando:
- Es una integración interna o de riesgo moderado, entre partes que confían en cómo guarda el secreto la otra.
- El proveedor solo admite eso (muchos SaaS).
- Se gestiona bien: Secrets Manager, rotación, scopes mínimos, tokens cortos.

**Par de claves** cuando:
- Es un **sector regulado o de alto valor** (finanzas, salud). Open Banking/FAPI suelen exigir `private_key_jwt` o mTLS.
- **No confías del todo en la contraparte** que guardaría tu secreto: si roban su base de datos, solo se llevan tu clave pública.
- Necesitas **no repudio** o evidencia de auditoría.
- **Muchos verificadores**: publicas una sola clave pública (JWKS) en vez de repartir un secreto a N partes, y cada copia es una exposición más.
- **Rotación sin coordinación**: publicas la nueva clave pública junto a la vieja y cambias cuando quieras. Con un secreto, ambas partes tienen que cambiarlo a la vez.
- La privada puede vivir en **KMS o HSM sin poder exportarse**.

**Ninguno de los dos** sirve para **clientes públicos** (SPA, apps móviles): no pueden guardar un secreto, porque cualquiera puede leer el código. Ahí se usa Authorization Code + **PKCE**.

## Common misunderstandings

- "Usamos OAuth 2 con client ID/secret *en vez de* token" → el secreto sirve *para obtener* el token.
- "`client_id` = clave pública, `client_secret` = clave privada" → falso. El primero es un identificador y el segundo es simétrico.
- "No sale a internet, así que la autenticación puede ser más laxa" → la red privada no reemplaza la autenticación (amenaza interna, movimiento lateral → **Zero Trust**).
- "El par de claves siempre es más seguro" → una privada en un `.env` dentro de un repo es peor que un secreto en Secrets Manager con rotación. **La gestión operativa pesa tanto como el modelo.**

- "Secrets Manager cambia secretos por tokens" → eso es **STS**. Secrets Manager solo los guarda y los rota.
- "El JWT oculta su contenido" → solo está firmado.
- "Si cambio el payload en jwt.io, la firma cambia sola" → jwt.io **re-firma con la clave que tiene en su recuadro**. El atacante puede editar el header y el payload, pero sin la clave no puede generar una firma que cuadre. La API recalcula la firma sobre el `header.payload` modificado, no coincide con la firma adjunta y rechaza el token.

## Lecciones del caso

- **Decisión con Capa**: `client_secret` es defendible (solo dos partes, así que JWKS no aporta, y es más simple), **siempre con controles compensatorios**: Secrets Manager, rotación, scopes mínimos, tokens cortos y monitorización. Lo que **no** vale como argumento: "es interno, así que es seguro" (Zero Trust) ni "en el diseño hay que confiar en el proveedor". El riesgo de terceros es justamente algo que se modela; es parte de **Govern** en NIST CSF 2.0 ([02](02_cia-and-nist-csf.md)).
- "Usamos OAuth 2" **no es un contrato**. Hay que especificar el flujo, el endpoint del token, el método de autenticación del cliente, los scopes, la duración del token y el formato.

## Further exploration

- *Complementario*: OpenID Connect (OAuth es autorización; OIDC añade la autenticación de usuarios).
- *Más adelante*: Zero Trust.
