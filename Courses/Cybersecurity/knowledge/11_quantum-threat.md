# Computación cuántica y criptografía

*Área de exploración. No es necesario dominarla, pero sí entender el impacto.*

## Misconception de base

"Un qubit está en varios estados a la vez, así que un computador cuántico prueba todas las claves en paralelo y se queda con la buena" → **falso**. Al medir obtienes **un** resultado aleatorio. Los algoritmos cuánticos usan **interferencia** para que la respuesta correcta tenga más probabilidad de salir, y eso solo funciona en problemas con cierta estructura. No acelera todo.

## Los dos algoritmos que importan

| | **Shor** (1994) | **Grover** (1996) |
|---|---|---|
| Qué hace | Factoriza y resuelve logaritmos discretos de forma eficiente. No es fuerza bruta: explota la estructura matemática | Búsqueda genérica: fuerza bruta más rápida |
| Aceleración | Exponencial | Cuadrática: 2ⁿ → ~2ⁿ/² |
| Rompe | **RSA, ECC, Diffie-Hellman**: toda la asimétrica actual (intercambio de claves y firmas) | Debilita la simétrica: AES-128 queda en ~2⁶⁴ |
| Solución | Cambiar de algoritmo (post-cuántica) | **Doblar el tamaño de la clave**: AES-256 queda en ~2¹²⁸, sigue siendo seguro |

**Clave:** la amenaza es casi toda para la **asimétrica**. En el [cifrado híbrido](03_symmetric-vs-asymmetric.md) de TLS, la parte simétrica de la sesión sobrevive. Lo que cae es el intercambio de claves y los certificados, y sin ellos no sirve de nada.

## Harvest now, decrypt later

Un adversario puede **grabar hoy** el tráfico TLS y descifrarlo cuando tenga un computador cuántico. Por eso los datos que deben seguir siendo confidenciales durante 10 o 20 años (salud, datos personales, secretos de estado) **ya están en riesgo hoy**, aunque ese computador todavía no exista.

## Estado (a 2025-2026)

- No existe todavía un computador cuántico capaz de romper RSA-2048. Las estimaciones han bajado: en 2025 Gidney calculó menos de 1 millón de qubits físicos con ruido. Las fechas siguen siendo inciertas: años o décadas.
- **Criptografía post-cuántica (PQC)**: NIST estandarizó en agosto de 2024 **ML-KEM** (Kyber, intercambio de claves, FIPS 203), **ML-DSA** (Dilithium, firmas, FIPS 204) y **SLH-DSA** (firmas basadas en hashes, FIPS 205). Se basan en problemas matemáticos (retículos, hashes) que Shor no resuelve.
- Ya se usa en modo **híbrido** (clásico + post-cuántico, por si uno de los dos falla): navegadores con X25519+ML-KEM, AWS con TLS híbrido post-cuántico en endpoints de servicios como KMS.

## Connection to my knowledge

- **Crypto-agility**: poder cambiar de algoritmo sin rediseñar el sistema. Es [Kerckhoffs](06_cipher-security-principles.md) llevado más lejos: la clave se rota en minutos, y el algoritmo también debería poder cambiarse.
- Como data engineer: ¿qué datos del lake viajan o se archivan cifrados con asimétrica y deben seguir siendo confidenciales dentro de 15 años?
