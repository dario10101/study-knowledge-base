# Qué hace seguro a un cifrado (asunciones de seguridad)

## 1. Principio de Kerckhoffs

**La seguridad debe depender solo del secreto de la clave, no del secreto del diseño.** Hay que asumir que el atacante conoce el algoritmo.

Por qué: un diseño se filtra (ex-empleados, ingeniería inversa) y cambiarlo cuesta un ciclo de desarrollo completo. Una clave se **rota** en minutos. Además, un algoritmo público lo revisa más gente, es más compatible y es más transparente.

### Seguridad por oscuridad (antipatrón)

Confiar en que algo **no se conozca** en lugar de en un control real. Ejemplo: una API sin autenticación "porque nadie conoce la URL".

- Una URL **no es un secreto**: aparece en logs, historial, bundles de JavaScript, documentación interna, la memoria de ex-empleados... y hay escáneres que adivinan rutas con diccionarios.
- No se puede rotar como una clave.
- Lo correcto es **autenticación y autorización** reales (IAM auth o SigV4 en API Gateway, una API privada con VPC endpoint).

**Matiz:** la oscuridad como **capa adicional** es aceptable (por ejemplo, mover SSH del puerto 22 reduce el ruido de los bots). Lo que no es aceptable es usarla como **único** control.

**Test**: *si quito la oscuridad, ¿el sistema sigue siendo seguro?* Si la respuesta es sí, es una capa aceptable. Si es no, es seguridad por oscuridad.

- Lo que **sí** aporta mover SSH a otro puerto: **menos ruido** en los logs, y así los intentos dirigidos destacan (ayuda a *Detect*).
- Lo que **no** aporta: frente a un atacante dirigido no sirve, porque un escaneo de los 65 535 puertos lo encuentra en segundos.
- En AWS, mejor aún: **no exponer SSH**. Usar **SSM Session Manager** (sin puerto de entrada abierto) o restringir el Security Group a IPs concretas.

## 2. Resistencia a texto plano conocido

Aunque el atacante tenga muchos pares *texto plano ↔ texto cifrado*, no puede obtener la clave. Es imprescindible, porque el atacante casi siempre conoce parte del texto plano (`%PDF`, `GET /`, la estructura de un JSON). Enigma cayó en parte por esto (partes meteorológicos con *"Wetter"*).

Por qué no se puede:

1. **Espacio de claves enorme**: 2¹²⁸ en AES-128. Los pares permiten *verificar* una candidata, pero probarlas todas es inviable.
2. **Confusión y difusión** (Shannon): rondas de sustitución no lineal, mezcla de bits y combinación con la clave. No se puede plantear como un sistema de ecuaciones.
3. **Efecto avalancha**: acertar 127 de los 128 bits da un resultado tan aleatorio como no acertar ninguno. No hay señal de "frío o caliente" ni un gradiente que seguir (lo mismo que en SHA-256).

La seguridad de AES no está demostrada matemáticamente: la confianza viene de décadas de criptoanálisis público. Eso conecta con Kerckhoffs.

## 3. Cifrar no garantiza confidencialidad de extremo a extremo

| | Punto a punto (TLS + ALB) | Extremo a extremo (WhatsApp/Signal) |
|---|---|---|
| Dónde está en claro | ALB (termina TLS), app, memoria, logs, APM, BD | Solo en los dispositivos del emisor y del receptor |
| El servidor lee el contenido | Sí | No |

- **El ALB *es* el balanceador**, y tiene que leer el HTTP en claro para poder enrutar. Aunque re-cifre hacia el target, él lo ve.
- Hashear solo sirve para contraseñas. El resto de los datos (mensajes, nombres) se necesitan de vuelta, así que como mucho se cifran en reposo, y la app los ve.
- El E2E **no protege**: los extremos (un móvil comprometido), los **metadatos** (quién habla con quién, cuándo, desde qué IP) ni los backups que no sean E2E.
- El E2E tiene el problema de "¿de quién es esta clave pública?" (ver [symmetric-vs-asymmetric.md](03_symmetric-vs-asymmetric.md)). El "código de seguridad" de WhatsApp sirve para verificarla manualmente.

## 4. Modelos de ataque (qué capacidades tiene el atacante)

Ordenados por **poder del atacante**, de menor a mayor. En todos se asume que conoce el algoritmo (Kerckhoffs).

| Modelo | El atacante tiene... | Ejemplo real |
|---|---|---|
| **Solo texto cifrado** (COA) | Solo textos cifrados | César: análisis de frecuencias |
| **Texto plano conocido** (KPA) | Pares texto plano ↔ texto cifrado que no eligió | Enigma y *"Wetter"*; cabeceras `%PDF`, `GET /` |
| **Texto plano elegido** (CPA) | Puede cifrar lo que quiera y ver el resultado | **Siempre** en asimétrica: la clave pública es pública |
| **Texto cifrado elegido** (CCA) | Puede hacer que el sistema *descifre* (o valide) textos cifrados que él elige | Ataques *padding oracle*: Bleichenbacher 1998, ROBOT 2017 |

**Hay dos ejes, no uno:**
- *Probabilidad* de que el atacante tenga esas capacidades: COA es la más alta.
- *Poder* del atacante: CCA es el máximo.

Un cifrado que cae en COA es inservible. Pero un cifrado moderno **se exige que resista CCA**, el modelo más fuerte: no diseñas asumiendo un atacante débil. Lo que bloquea CCA en la práctica es el **cifrado autenticado** (AES-GCM): rechaza cualquier texto cifrado manipulado antes de descifrarlo, así que no hay oráculo. Ver [security-properties-mechanisms.md](04_security-properties-mechanisms.md).

### Consecuencia de CPA: el cifrado debe ser aleatorio

Si cifrar fuera **determinista** (misma entrada → misma salida), un atacante con CPA puede adivinar y comprobar. Intercepta un texto cifrado que sabe que es `"SI"` o `"NO"`, cifra los dos con la clave pública y compara. Por eso RSA se usa con padding aleatorio (OAEP) y AES con IV/nonce: **el mismo texto plano da un texto cifrado distinto cada vez**. Es la misma idea que el [salt](08_password-storage.md).

## 5. ¿Cuándo está "roto" un cifrado?

- **Roto criptográficamente**: existe un ataque **más rápido que la fuerza bruta** para obtener la clave o el texto plano. Puede ser solo teórico: AES tiene ataques de ~2¹²⁶ en vez de 2¹²⁸, así que académicamente está "roto" pero en la práctica es seguro.
- **Clave robada** (de un `.env`, por ejemplo) **no** significa que el cifrado esté roto: es un fallo de **gestión de claves**. El algoritmo sigue intacto.

### Ataques de precomputación

El atacante precalcula `cifrar(texto común, clave)` para muchas claves y después solo busca en la tabla. Es la misma idea que las rainbow tables de [contraseñas](08_password-storage.md). Lo inutilizan:
1. Un **espacio de claves enorme**: no se puede precalcular 2¹²⁸.
2. La **aleatorización** (IV/nonce): el mismo texto plano da un texto cifrado distinto cada vez, así que la tabla no coincide. Es el equivalente del salt.

## 6. Esteganografía

- **Criptografía**: oculta el **contenido**; se ve que hay un mensaje, pero no se lee.
- **Esteganografía**: oculta la **existencia** del mensaje; da discreción, no confidencialidad. Si se descubre y el mensaje va en claro, se lee entero.
- **No viola Kerckhoffs por definición**: la buena usa un método público y una **clave** que decide dónde va el mensaje. La que depende de que nadie conozca el truco sí es oscuridad.
- **Combinadas** (cifrar y luego ocultar): el cifrado da la confidencialidad; la esteganografía, que nadie sepa que hay comunicación. Un texto cifrado parece aleatorio y llama la atención; una foto de vacaciones no.
- Interceptar no es modificar: ver el mensaje rompe la **confidencialidad**, no la integridad. La integridad la da un MAC o AEAD, ni la esteganografía ni el cifrado sin autenticar.

### En defensa: casi siempre la usa el atacante
- **Entrada (stegomalware)**: el malware que ya está en la máquina descarga una imagen "inocente" que esconde el siguiente payload o los comandos del C2. Pasa filtros porque la imagen es válida. La imagen **no se ejecuta sola**: necesita un cargador que la extraiga.
- **Salida (exfiltración)**: datos robados escondidos en imágenes o documentos subidos a sitios legítimos. El DLP ve "un JPG a Google Drive". Para detectarlo: volumen y destinos anómalos, no el contenido.

