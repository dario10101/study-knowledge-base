# Non-repudiation (no repudio)

## What it is

Poder **demostrar ante un tercero** (un juez, un auditor) que alguien hizo algo: que envió un mensaje o firmó una orden. El emisor no puede negarlo de forma creíble. En la variante de recepción, el receptor tampoco puede negar que lo recibió.

## Why integrity + authentication isn't enough

En TLS la sesión se protege con **claves simétricas compartidas** por cliente y servidor. Todo lo que el cliente puede producir, el servidor también puede producirlo, así que el banco podría haber fabricado la orden. Además, TLS normal ni siquiera autentica al cliente. TLS demuestra "nadie de fuera tocó esto", pero no "esto lo hizo *él* y no yo".

**Clave:** el no repudio requiere un secreto que tenga **solo una de las partes**.

## How it works

**Firma digital** con criptografía asimétrica:

- El emisor firma con su **clave privada**, que solo él tiene.
- Cualquiera verifica con su **clave pública**.
- Como el receptor no tiene la privada, no puede fabricar la firma, y el emisor no puede decir "lo inventaste tú".
- Para el no repudio de recepción, el receptor devuelve un **acuse de recibo firmado**.

## Common misunderstandings

- "Tengo HTTPS, tengo no repudio" → no, por las claves compartidas.
- "Con firma digital el no repudio es absoluto" → solo vale lo que valga la protección de la clave privada. Si la clave pudo robarse, el usuario puede alegar "me la robaron". Por eso existen los HSM y las smart cards.

## Connection to my knowledge

- **KMS con claves asimétricas** (`kms:Sign` / `kms:Verify`): la clave privada nunca sale de KMS, y CloudTrail registra cada `Sign`. Así se combinan la protección de la clave y la evidencia.
- **SigV4** (cómo firmas las llamadas a la API de AWS) usa HMAC con una *secret key* que **AWS también conoce**. Es simétrico, así que da autenticación e integridad, pero no no-repudio criptográfico estricto. En la práctica, AWS lo cubre con **CloudTrail** (trazabilidad, *accountability*).
