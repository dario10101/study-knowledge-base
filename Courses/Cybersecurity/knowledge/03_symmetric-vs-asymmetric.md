# Criptografía simétrica vs asimétrica

## What it is

| | Simétrica | Asimétrica |
|---|---|---|
| Claves | Una sola, compartida y secreta | Par: pública (se reparte) + privada (solo la tiene el dueño) |
| Velocidad | Muy rápida (AES) | Cientos o miles de veces más lenta (RSA, ECC) |
| Problema | ¿Cómo hago llegar la clave sin que la intercepten? | ¿Cómo sé que esta clave pública es realmente de quien dice ser? |
| Uso típico | Cifrar los datos en volumen | Intercambiar claves, firmar, autenticar |

## Los dos usos del par de claves

| Operación | Clave que usa | Quién puede hacer la inversa | Propiedad que da |
|---|---|---|---|
| **Cifrar** para alguien | La **pública del receptor** | Solo el receptor (privada) | Confidencialidad |
| **Firmar** | Mi **privada** | Cualquiera verifica (con mi pública) | Autenticidad, integridad, [no repudio](05_non-repudiation.md) |

Usar la clave privada para "cifrar" no es un error: es **firmar**. No oculta nada (cualquiera lo verifica), pero demuestra que lo hiciste tú.

## Hybrid encryption

Cada tipo resuelve el problema del otro, así que se combinan:

1. **Asimétrica** para establecer una clave simétrica de sesión. El interceptor ve el intercambio, pero no puede obtener la clave.
2. **Simétrica** para cifrar todos los datos, porque es rápida.

Así funciona TLS. Detalle: TLS 1.3 no *envía* la clave cifrada, sino que ambos lados la **derivan** con un intercambio Diffie-Hellman (ECDHE) y la firma del certificado autentica ese intercambio.

**Por qué la sesión es simétrica:** por **rendimiento**. Que ambos lados puedan producir los mismos mensajes es una *consecuencia* (y la razón de que no haya no repudio), no el motivo.

## El problema de la asimétrica: ¿de quién es esta clave pública?

Si un atacante sustituye la clave pública del receptor por la suya, cifro para el atacante (man-in-the-middle). El cifrado funciona perfectamente, pero con la persona equivocada.

**Solución: el certificado**, que vincula *clave pública ↔ identidad (dominio)* y lleva la firma de una CA de confianza. El atacante puede tener un certificado válido para `atacante.com`, pero no para `banco.com`. El **navegador** verifica esa firma y aborta *antes* de enviar nada sensible. Ver [https-tls.md](07_https-tls.md).

## Connection to my knowledge

- **Envelope encryption (KMS, S3 SSE-KMS)**: tiene la *misma forma* que el cifrado híbrido. Una **data key** (AES, local, rápida) cifra el objeto; la **KMS key** cifra la data key, y la data key cifrada se guarda junto al objeto. El *motivo* es distinto: KMS solo cifra directamente hasta 4 KB, no tiene sentido mandar TBs por la red a KMS, y la clave maestra nunca sale de KMS. Patrón general: **una clave protegida protege a una clave rápida, y la clave rápida protege los datos**.
- **SSH a una EC2**: el mensaje "The authenticity of host can't be established... fingerprint" es el problema de "¿de quién es esta clave pública?" sin CA. Al aceptar, *confías en el primer uso* (TOFU).
- **KMS asimétrico** (`kms:Sign` / `kms:Verify`): firma con una privada que nunca sale de KMS.

## Common misunderstandings

- "La privada solo sirve para descifrar" → también sirve para **firmar**.
- "Envío mi clave **privada**" → nunca. Lo que se reparte es la **pública**.
- "HTTPS impide que el mensaje llegue al servidor del atacante" → el atacante está en medio y el tráfico le llega igual. Lo que hace HTTPS es que **el navegador detecte** que el certificado no es válido para ese dominio y corte la conexión antes del intercambio de datos.

## Base matemática (por qué Shor rompe la asimétrica y no AES)

- **RSA**: multiplicar dos primos grandes es fácil, pero **factorizar el producto** para recuperarlos es inviable. Es una *función trampa*: fácil en un sentido, difícil en el otro, salvo que tengas el secreto (los primos).
- **ECC y Diffie-Hellman**: no usan factorización, sino el **logaritmo discreto**, otra función trampa.
- **AES**: no se apoya en ningún problema de teoría de números, sino en confusión y difusión.

Shor resuelve **tanto la factorización como el logaritmo discreto**, así que cae toda la asimétrica. AES no tiene esa estructura, así que solo le afecta Grover. Ver [quantum-threat.md](11_quantum-threat.md).

## Further exploration

- *Complementario*: Diffie-Hellman, cómo dos partes acuerdan un secreto en público sin enviarlo.
- *Complementario*: cadena de confianza de las CAs (ya está en [pending.md](../pending.md)).
