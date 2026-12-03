# Ransomware

## What it is

Malware o actor que deja los datos inaccesibles (cifrándolos o borrándolos) y pide un rescate. El modelo moderno es la **doble extorsión**: primero exfiltra los datos y después cifra. Así, aunque tengas backups, te amenaza con publicar lo robado.

## How it encrypts: cifrado híbrido

Es el mismo patrón que [TLS y envelope encryption](03_symmetric-vs-asymmetric.md):

1. Genera una **clave simétrica** (AES/ChaCha20) por archivo, porque es rápida. RSA sobre TBs sería demasiado lento.
2. Cifra cada clave simétrica con la **clave pública del atacante**, que va incluida en el malware.
3. Borra las claves simétricas en claro.

La **privada** solo la tiene el atacante. Que la pública vaya en el malware no importa, porque no sirve para descifrar. Si usara solo claves simétricas, la clave estaría en la máquina de la víctima y se podría recuperar.

## En AWS

Muchas veces ni siquiera necesita su propio cifrado:
- **Borrar y extorsionar**: exfiltra, borra los objetos y sus versiones, y pide el rescate.
- **SSE-C con una clave del atacante**: re-escribe los objetos pidiendo a S3 que los cifre con una clave que *aporta él* y que AWS no guarda. Caso real: "Codefinger", 2025. Control: denegar SSE-C en la bucket policy o en una SCP si no se usa.

## Ejemplo: exfiltración + cifrado + borrado de versiones en un bucket del data lake

**CIA, por momento:**
- **Exfiltra** → **C**.
- **Cifra o sobrescribe** → **I** (modificación no autorizada) y **A**.
- **Borra versiones** → **A** irrecuperable. Este es el paso que convierte un incidente en desastre.

**Controles (NIST CSF):**
- **Protect**: IAM de mínimo privilegio, sin access keys de larga duración, MFA, denegar `s3:DeleteObjectVersion` y `s3:PutBucketVersioning` salvo para roles concretos.
- **Detect**: GuardDuty (S3 Protection detecta exfiltración y borrados anómalos), CloudTrail **con data events de S3**, alertas sobre `DeleteObjectVersion` masivos.
- **Recover**: **S3 Object Lock** en modo compliance (nadie, ni siquiera root, borra antes de que expire la retención), AWS Backup con Vault Lock, y replicación a **otra cuenta** con credenciales distintas.

Clave: un backup que la identidad comprometida puede borrar no es un backup.

## Connection to my knowledge

- **Iceberg time travel no protege** contra esto: los snapshots apuntan a archivos de S3. Si el atacante los cifra o los borra, el snapshot apunta a basura.
- KMS no protege si la identidad comprometida tiene `kms:Decrypt` (ver [cia-and-nist-csf.md](02_cia-and-nist-csf.md)).

## Practical application

- Crear un bucket de prueba con **Object Lock** (modo governance, retención de 1 día), subir un objeto e intentar borrar la versión. Observar el error y qué permiso permite saltárselo (`s3:BypassGovernanceRetention`).
- Revisar si en las cuentas de trabajo están activados los **data events de S3** en CloudTrail para los buckets críticos.
