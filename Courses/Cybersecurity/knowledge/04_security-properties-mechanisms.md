# Qué mecanismo da cada propiedad

El mapa que ordena todo lo de criptografía: **cada propiedad necesita su propio mecanismo**. Cifrar no da integridad, y un hash no da autenticación.

| Mecanismo | Clave | Confidencialidad | Integridad vs accidentes | Integridad vs atacante | Autenticación | No repudio |
|---|---|---|---|---|---|---|
| **Cifrado** (AES, RSA) | Simétrica o pública del receptor | ✅ | ❌ | ❌ | ❌ | ❌ |
| **Hash** (SHA-256) | Ninguna | ❌ | ✅ | ❌ | ❌ | ❌ |
| **MAC / HMAC** | Simétrica compartida | ❌ | ✅ | ✅ | ✅ | ❌ |
| **Firma digital** | Privada del emisor | ❌ | ✅ | ✅ | ✅ | ✅ |
| **Cifrado autenticado** (AES-GCM, ChaCha20-Poly1305) | Simétrica | ✅ | ✅ | ✅ | ✅ | ❌ |

## Codificación ≠ criptografía

La **codificación** (Base64, Base64URL, URL encoding, hex, UTF-8) **no da ninguna propiedad de seguridad**. No tiene clave y cualquiera la revierte. Sirve para darle **formato** a los datos y que puedan viajar por un canal: binario dentro de JSON, de un header HTTP o de una URL.

Dónde la he visto disfrazada de seguridad:
- **Payload de un JWT**: es Base64URL, así que se lee sin clave (lo comprobé en jwt.io).
- **`Authorization: Basic`** y el método `client_secret_basic` de OAuth: es `base64(client_id:client_secret)`, que equivale a enviar el secreto en claro. Es un método **estándar y aceptable** porque lo que lo protege es **TLS**, no el Base64. Su riesgo está **donde termina TLS**: no registrar el header `Authorization` en la app, el APM o los proxies. La alternativa que nunca envía el secreto es `private_key_jwt` ([09](09_oauth-client-authentication.md)).
- **Kubernetes Secrets**: se guardan en Base64 por defecto, no cifrados. Es un error clásico.

Prueba rápida: *¿hace falta una clave para revertirlo?* Si la respuesta es no, no protege nada.

## Por qué un hash solo no da integridad frente a un atacante

Si envío `mensaje + SHA256(mensaje)`, el atacante cambia `100 → 900` y **recalcula el hash**. SHA-256 es público y no tiene clave, así que cualquiera puede calcularlo. El receptor compara, todo cuadra y acepta el `900`.

Un hash solo detecta **corrupción accidental** (por ejemplo, el checksum de una descarga, el ETag de S3).

**MAC = hash con clave secreta** (HMAC = `hash(clave + mensaje)`, simplificado). Sin la clave, el atacante no puede producir un MAC válido para el mensaje modificado.

## Por qué cifrar no da integridad

Modificar bits del texto cifrado produce *otro* texto plano válido al descifrar. No siempre sale "basura", y con algunos cifrados (de flujo) el atacante puede **elegir** qué bits cambia. Por eso hoy se usa **cifrado autenticado** (AEAD): cifra y además añade un MAC, y rechaza cualquier modificación. Eso también bloquea los ataques de texto cifrado elegido (ver [cipher-security-principles.md](06_cipher-security-principles.md)).

## Connection to my knowledge

- **SigV4 = HMAC**: integridad y autenticación de cada llamada a la API de AWS, pero **sin no repudio**, porque AWS también conoce la *secret key*. Ver [non-repudiation.md](05_non-repudiation.md).
- **KMS**: `GenerateMac` / `VerifyMac` (HMAC), `Sign` / `Verify` (firma asimétrica). `Encrypt` usa AES-GCM, es decir, cifrado autenticado.
- **TLS**: la integridad de la que hablo en [https-tls.md](07_https-tls.md) la da el AEAD de la sesión, no "el cifrado" a secas.
- **ETag / checksums de S3**: integridad contra corrupción en tránsito, no contra un atacante.

## Common misunderstandings

- "Si alguien modifica el mensaje cifrado, se daña y el receptor lo nota" → no necesariamente.
- "Mando el hash junto al mensaje y así garantizo la integridad" → solo frente a accidentes.
- "El hash autentica" → no tiene clave, así que no prueba quién lo generó.
