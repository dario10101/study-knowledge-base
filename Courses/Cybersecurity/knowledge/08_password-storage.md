# Password storage: hashing, salt y slow hashing

## Hashing ≠ cifrado

| | Cifrado | Hashing |
|---|---|---|
| Reversible | Sí, con la clave | No, es de un solo sentido |
| Uso | Datos que necesitas recuperar (KMS, TLS) | Verificar sin guardar el original |
| Para contraseñas | ❌ quien robe la clave las recupera todas | ✅ |

Con contraseñas **no se cifra, se hashea**. Para hacer login: hasheo lo que escribe el usuario y comparo hashes.

## Salt

Es un valor **aleatorio, distinto por usuario**, que se combina con la contraseña antes de hashear. Se guarda **en claro junto al hash**: no es secreto.

Sin salt:
- Si dos usuarios tienen `12345`, tienen el mismo hash → se ve quiénes comparten contraseña.
- El atacante puede usar tablas precalculadas (rainbow tables) y crackear a todos de una vez.

Con salt, el atacante está obligado a atacar **cada usuario por separado** y las tablas precalculadas dejan de servir.

No hay que usar "otros valores del usuario" (username, email) como salt: son predecibles y se repiten entre sistemas. Tiene que ser aleatorio.

**¿Dónde está el salt?** No está escondido: su posición la define el **formato**. O va en una columna aparte, o dentro de un string con campos de largo fijo o separados por `$` (bcrypt: `$2b$12$<salt 22 chars><hash 31 chars>`). Login: leo el salt del registro → `hash(intento + salt)` → comparo con el hash guardado.

## Slow hashing

El salt no frena un ataque de fuerza bruta contra *un* usuario. SHA-256 es **rápido** a propósito: una GPU calcula miles de millones por segundo, así que las contraseñas débiles caen en minutos.

Por eso para contraseñas se usan funciones **lentas y configurables**: **Argon2** (recomendado), bcrypt, scrypt. Están diseñadas para que cada intento cueste tiempo y memoria.

**Regla:** SHA-256 sirve para integridad de archivos y checksums, no para contraseñas.

## Ataques online vs offline

| | Online (contra la app) | Offline (contra hashes robados) |
|---|---|---|
| Velocidad | Limitada por red, rate limit, lockout | Solo por su hardware (GPUs) |
| Defensas | Intentos fallidos, rate limit, CAPTCHA, MFA | Ninguna activa: la app no participa. Solo protegen slow hashing + salt |

Los intentos fallidos protegen el camino online; **no sirven si ya tiene los hashes**. Por eso slow hashing y salt existen para el escenario offline.

Dos ataques online que esquivan el lockout por cuenta:

- **Password spraying**: **una** contraseña común (`Verano2026!`, `123456`) probada contra **muchas cuentas**. Cada cuenta recibe 1 intento, así que ningún contador de fallos salta. Se detecta mirando el patrón agregado (muchas cuentas fallando desde la misma IP/ASN), no el de una cuenta.
- **Credential stuffing**: pares `usuario:contraseña` **reales de otras filtraciones**, probados en mi app. No adivina nada: explota la **reutilización** de contraseñas. Defensa: MFA, rate limit por IP/dispositivo, detección de bots, comprobar contraseñas contra listas de filtradas (p. ej. HIBP).

Diferencia clave: *brute force* clásico = muchas contraseñas contra **una** cuenta; *spraying* = una contraseña contra **muchas** cuentas; *stuffing* = credenciales **conocidas** contra muchas cuentas.

## Credentials in URLs

Enviar credenciales por GET (`/login?pw=12345`) es mala práctica, **aunque haya HTTPS**. La URL va cifrada en tránsito, pero queda guardada en claro en:

- access logs del servidor / ALB / CloudFront (→ S3 → consultables con Athena);
- historial del navegador;
- header `Referer` enviado a terceros;
- proxies corporativos, herramientas de APM y monitorización.

Por eso las credenciales van en el **body de un POST**, que normalmente no se registra.

## Common misunderstandings

- "Con fuerza bruta se **revierte** el hash" → no. El hash no se revierte nunca: se **adivina** un input, se hashea y se compara. Por eso se habla de *crackear*. El compañero que dice "no se puede revertir" tiene razón técnicamente, pero se equivoca en que eso proteja algo.
- "SHA-256 es lento" → al revés: es **rápido**, y ese es justo el problema.
- "Con salt ya está seguro" → salt + SHA-256 sigue cayendo rápido usuario a usuario. El diseño correcto es **salt + slow hash** (Argon2/bcrypt ya incluyen el salt).

## Connection to my knowledge

- **KMS** es cifrado: es reversible para quien tenga `kms:Decrypt`. Precisamente por eso no sirve para contraseñas.
- Los logs del ALB en S3 + Athena son un sitio donde fácilmente podría encontrar secretos filtrados, sobre todo en query strings.
