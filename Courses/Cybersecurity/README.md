# Cybersecurity Knowledge Base

Mi conocimiento de ciberseguridad: lo que entiendo, cómo se conecta con lo que ya sé y qué puedo hacer con ello.

## Knowledge (en orden de repaso)

### Bloque 1: Cómo pensar en seguridad
- [01 · Riesgo, amenaza, vulnerabilidad](knowledge/01_risk-threat-vulnerability.md): cómo se relacionan; el riesgo es lo que se gestiona
- [02 · CIA y NIST CSF](knowledge/02_cia-and-nist-csf.md): qué se rompió y en qué fase defiendo; KMS y CloudTrail no son lo que parecen

### Bloque 2: Criptografía, las piezas
- [03 · Simétrica vs asimétrica](knowledge/03_symmetric-vs-asymmetric.md): cifrar vs firmar, cifrado híbrido, envelope encryption, ¿de quién es esta clave?
- [04 · Qué mecanismo da cada propiedad](knowledge/04_security-properties-mechanisms.md): cifrado, hash, MAC, firma y AEAD; cifrar ≠ integridad. **El mapa central**
- [05 · Non-repudiation](knowledge/05_non-repudiation.md): por qué TLS no lo da y la firma digital sí
- [06 · Qué hace seguro a un cifrado](knowledge/06_cipher-security-principles.md): Kerckhoffs, oscuridad, E2E, modelos de ataque, cuándo está "roto"

### Bloque 3: Aplicación
- [07 · HTTPS / TLS](knowledge/07_https-tls.md): qué garantiza y qué no
- [08 · Password storage](knowledge/08_password-storage.md): hashing ≠ cifrado, salt, slow hashing, ataques online y offline
- [09 · OAuth 2 y autenticación entre servicios](knowledge/09_oauth-client-authentication.md): Client Credentials, `client_secret` vs par de claves, cuándo usar cada uno
- [10 · Ransomware](knowledge/10_ransomware.md): caso integrador (CIA + CSF + cifrado híbrido + AWS)

### Bloque 4: Exploración
- [11 · Computación cuántica](knowledge/11_quantum-threat.md): Shor, Grover, harvest now/decrypt later, PQC

## Reference

- [Cifrados clásicos](reference/01_classical-ciphers.md): César y su historia, sustitución vs transposición, mono vs polialfabético

## Ver también

- [pending.md](pending.md): preguntas, prácticas y dudas pendientes
- [learning-strategy.md](learning-strategy.md): cómo estoy aprendiendo y qué mejorar
