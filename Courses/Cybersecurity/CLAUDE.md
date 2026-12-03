# Curso: Ciberseguridad

El método, mi perfil y las convenciones de la KB están en [../../CLAUDE.md](../../CLAUDE.md). Aquí va solo lo específico de este curso.

## Tema y alcance

- **Tema**: ciberseguridad, con enfoque defensivo (empezó el 2026-10-01).
- **Objetivo**: entender los fundamentos (riesgo, criptografía, autenticación, ataques comunes) y aplicarlos a mi trabajo en AWS. La mayor oportunidad es **cloud security**: conozco los servicios de AWS, pero no su semántica de seguridad.

## Conexiones típicas

- Control de acceso → IAM, STS, roles frente a access keys.
- Cifrado → KMS, envelope encryption, S3 (SSE, Object Lock).
- Auditoría y detección → CloudTrail (management vs data events), GuardDuty.
- Autenticación → APIs, OAuth, firmas de peticiones (SigV4).

Para cada concepto nuevo, pregúntame: ¿qué servicio de AWS lo implementa y qué **no** protege?
