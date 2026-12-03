# HTTPS / TLS

## What it is

HTTP sobre TLS. Garantiza tres cosas entre el navegador (cliente) y el servidor:

1. **Autenticación del servidor**: estoy hablando con `banco.com` y no con un impostor.
2. **Confidencialidad**: nadie en el camino puede leer el tráfico.
3. **Integridad**: nadie en el camino puede modificar el tráfico sin que se detecte.

## How it works (conceptual)

- El **servidor** presenta un **certificado**: su clave pública + su dominio, firmado por una **CA** (Certificate Authority) en la que el navegador confía.
- El navegador verifica la firma y que el dominio coincida. Si no cuadra → aviso de seguridad.
- Después negocian claves de sesión y cifran todo.

**La dirección importa:** en HTTPS normal el certificado sirve para que el *cliente* verifique al *servidor*, no al revés. El servidor sabe quién eres por tu contraseña/sesión, no por un certificado.

## Why the certificate matters

Cifrar sin autenticar no sirve: si un atacante se pone en medio y te ofrece su propia conexión cifrada, estarías cifrando perfectamente... hacia el atacante. El certificado es lo que impide ese man-in-the-middle.

## What it does NOT protect

HTTPS solo protege **el tramo en tránsito**. En los extremos los datos están en claro:

- **Cliente**: malware, keyloggers, extensiones maliciosas.
- **Servidor**: después de la terminación TLS (ALB, nginx, la app) el request está en claro → logs, memoria, código.
- **Phishing**: una web falsa puede tener un certificado válido *para su propio dominio*. El candado dice "hablas con este dominio", no "este dominio es de confianza".

## Connection to my knowledge

- **ALB**: termina TLS. Detrás de él el tráfico puede ir en HTTP plano dentro de la VPC, y sus access logs registran la URL completa.
- **mTLS** (TLS mutuo): el cliente *también* presenta certificado. Es la excepción, no el caso web normal: se usa entre servicios, IoT, API Gateway con mTLS.
- **Cifrado en reposo (S3 SSE-KMS)**: mismo principio aplicado al almacenamiento. Protege el disco/snapshots/bucket expuesto, pero un principal con **ambos** permisos (`s3:GetObject` + `kms:Decrypt` sobre la key) ve los datos descifrados de forma transparente. Solo `GetObject` → error de acceso. El cifrado no protege contra una identidad autorizada comprometida; ahí la defensa es IAM mínimo, credenciales de corta duración y detección (CloudTrail registra cada `Decrypt`).

## Common misunderstandings

- "La URL con HTTPS va expuesta" → **falso en tránsito**: la ruta y el query string van cifrados (solo el hostname se filtra, vía DNS/SNI). El problema de poner credenciales en la URL es **dónde se guarda la URL**: ver [password-storage.md](08_password-storage.md#credentials-in-urls).
- "El certificado es para que el servidor sepa quién le escribe" → es al revés (salvo en mTLS).
- "HTTPS = sitio seguro" → solo significa canal seguro hacia ese dominio.
