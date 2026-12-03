# Mi estrategia de aprendizaje: diagnóstico y evolución

Observaciones del tutor sobre **cómo** aprendo, no sobre qué aprendo. Se actualiza cuando aparece un patrón nuevo, cuando uno mejora o cuando uno empeora.

*Última actualización: 2026-12-03 (registro 10-01 → 10-16 resumido). Periodo observado: 2026-10-01 → 2026-10-19 (inicio del curso de ciberseguridad defensiva).*

---

## Problemas a mejorar (por prioridad)

### 1. Práctica: de 0 a 3 en un día (en mejora, vigilar que se mantenga)
Hasta el 2026-10-15 había **0 de 4** prácticas hechas. El 2026-10-16 hice 3: jwt.io, la revisión de CloudTrail en el trabajo (con un análisis de riesgo completo) y la explicación al familiar. La explicación al familiar también la había hecho antes **con una persona real**: usé solo el argumento de la mamá, el más persuasivo para esa persona (buena adaptación a la audiencia). No consta que la persona terminara con una acción concreta. Pendiente: el lab de Object Lock.
**Riesgo actual**: que sea un pico puntual y no un hábito. 

### 2. Respondo solo parte de la pregunta
Ejemplos: ignoré la mitad "sin salt" del hash filtrado; no dije el "momento exacto" en el ransomware; no respondí "cómo debería haberse diseñado"; no dije "qué no se cae" en la de computación cuántica. A veces respondo sin haber leído la pregunta completa ("no la leí, respondo rápido").
**Riesgo**: en una entrevista o un diseño real, la parte que omito suele ser la importante.

### 3. No uso mi propia Knowledge Base
Varias respuestas incorrectas tenían la respuesta **ya escrita en mis notas**: que KMS no protege contra una identidad con `kms:Decrypt` (nota 07); la equivalencia SigV4 = HMAC y Access Key ID = `client_id`, que se me dio un mensaje antes; que "cualquiera puede calcular un SHA-256".
**Riesgo**: la KB se convierte en archivo muerto en vez de en herramienta.

### 4. Las correcciones de vocabulario tardan en fijarse
- "Cifrar" en lugar de "hashear": 4 veces.
- Clave privada/pública invertidas, "llave primaria".
- "El front" en lugar de "el navegador".
- "Algoritmo de descifrado" para *verificar* un JWT (2026-10-16), aunque sé que un JWT no está cifrado.
- "Difícil de recordar" queriendo decir "difícil de adivinar" (2026-10-16, práctica del familiar).

El concepto lo entiendo antes de que la palabra se corrija.
**Riesgo**: en un contexto profesional, el término equivocado comunica un concepto equivocado.

### 5. Repito argumentos que ya se refutaron cuando chocan con mi intuición del trabajo
"Es interno, no sale a internet, así que es seguro" apareció dos veces después de corregirlo. "En el diseño deberíamos confiar en el proveedor" es otro supuesto de confianza sin examinar.
**Riesgo**: los sesgos del entorno laboral se cuelan en las decisiones de seguridad.

### 6. Sobreestimo lo que "ya conocía"
"Los conceptos ya los conocía, solo no el nombre" (CIA, NIST, autenticación/autorización). Cuando se puso a prueba, la aplicación fue débil: elegí KMS y CloudTrail como controles que no frenaban al atacante del escenario.
Reconocer un concepto no es lo mismo que saber aplicarlo.

### 7. Fuerzo el encaje con la última lista aprendida
En la pregunta de seguridad por oscuridad intenté aplicar las 3 asunciones de la clase en lugar de preguntarme primero *qué control falta*.

### 8. Conozco los servicios de AWS, pero no su semántica de seguridad
Ejemplos: STS, los data events de CloudTrail, KMS frente a IAM, los roles frente a las access keys. Es la **mayor oportunidad**, porque mi experiencia en AWS es mi ventaja diferencial para cloud security.

### 9. Acumulo preguntas pendientes
Avanzo a clases nuevas con 3 a 5 preguntas sin responder. Ha mejorado desde que hay un recordatorio en [pending.md](pending.md).

---

## Lo que funciona bien (mantener)

- **Explico en voz alta sin miedo a equivocarme.** Es la base de todo el sistema.
- **Me autocorrijo cada vez más rápido** en mitad de la frase ("cif… al hashear", "lento… rápido", "primaria… privada"). Señal de que las correcciones están entrando.
- **Traigo casos reales del trabajo** (OAuth con Capa). Es el aprendizaje de mayor calidad que he tenido hasta ahora.
- **Preguntas de curiosidad que conectan** (computación cuántica a partir de la fuerza bruta, factorización y Shor). Abren puertas sin dispersarme.
- **Razono con trade-offs**: en la decisión con Capa usé criterios reales (número de partes, simplicidad).
- **Las explicaciones orales son más lineales**: la respuesta sobre computación cuántica fue clara y sin titubeos, comparada con las primeras sesiones.
- **Deduzco antes de que me expliquen**: la transposición sin que la explicaran, el cifrado híbrido por mi cuenta, romper César.

---

## Reglas concretas que me propongo

1. **Una práctica por semana como mínimo**, aunque sea de 15 minutos. La próxima: el JWT en jwt.io (5 min) o el lab de Object Lock.
2. **Antes de enviar una respuesta**, releer la pregunta y marcar cada subpregunta respondida.
3. **Responder primero de memoria** (eso es lo que entrena el recuerdo) y **después contrastar** con la sección *Common misunderstandings* de la nota relacionada.
4. **No empezar una clase nueva con más de 2 preguntas pendientes.**
5. **Para cada concepto nuevo, preguntarme**: ¿qué servicio de AWS lo implementa y qué **no** protege?
6. **Cuando una corrección choque con "así se hace en el trabajo"**, detenerme y preguntar en lugar de repetir el argumento.

---

## Registro de evolución

### Resumen 2026-10-01 → 2026-10-16

- **Punto de partida**: modelo mental correcto a nivel de reconocimiento; confundía cifrado y hash; no sabía que el certificado autentica al servidor.
- **Avances**: autocorrecciones cada vez más rápidas; deduje el cifrado híbrido solo; buen razonamiento de causa y consecuencia con Kerckhoffs; explicación oral de computación cuántica lineal y completa (10-13).
- **Prácticas (10-16)**: de 0 de 4 a 3 de 4 en un día. jwt.io, usado luego como evidencia al responder. CloudTrail: **hallazgo real en el trabajo** (buckets de dev sin data events), método bien verificado y análisis de riesgo completo con una conclusión razonada de *riesgo aceptado* (aplicación real de la nota 01). El caso real de OAuth fue el aprendizaje de mayor calidad.
- **Práctica del familiar (3 rondas, 10-16)**: fuerte el escenario de la estafa a los contactos (activo concreto y emocional). Débil: respondí "adivinar contraseñas" cuando WhatsApp no tiene contraseña, y minutos después repetí "cambiar contraseñas"; acciones no ejecutables; tono de regaño; no seguí el formato pedido. La ronda 3 mejoró claramente (~45 s, sin regaño, validar por otro canal), pero otra vez 2 de 3 acciones.
- **Patrones que surgieron en este periodo** (detalle arriba): responder la mitad (2), "ya lo conocía" en CIA/NIST (6), mapeo débil de controles AWS como KMS, CloudTrail y STS (8), repetir "es interno, así que es seguro" después de refutarlo (5), hasta 5 preguntas pendientes acumuladas (9).

### Entradas recientes

| Fecha | Observación |
|---|---|
| 2026-10-17 | Codificación, hash y cifrado: Base64 bien. **Dije "SHA-256, por ejemplo para contraseñas"**, lo contrario de la regla escrita en mi nota 08 (patrón 3: no consulto la KB; patrón 4: vocabulario). AES-GCM como "función de descifrado" y sin mencionar que es *autenticado*. Respondí 1 de las 2 preguntas (patrón 2). Los patrones 2, 3 y 4 siguen activos aunque ya están documentados: leerlos no basta, hace falta la regla de revisar antes de enviar. |
| 2026-10-17 | Base64 "protegido": la primera respuesta exageró ("grave falla") y omitió la segunda subpregunta. Tras la pista, la respuesta fue **completa y bien estructurada**: TLS en tránsito → dónde termina TLS → logs. Con una pista llego a la respuesta completa; sin ella, me quedo en la primera mitad. |
| 2026-10-19 | Esteganografía: buena intuición de "capa adicional, no reemplazo". **La pregunta 2 pedía explícitamente "lo que sale y lo que entra" y respondí solo lo que entra** (patrón 2, otra vez con la pista escrita en la pregunta). Vocabulario: "superficie de ataque" por "probabilidad de ser detectado"; "se pierde la integridad" al interceptar. El patrón 2 no depende de la dificultad: aparece incluso cuando la pregunta enumera las partes. La regla de releer la pregunta antes de enviar sigue sin aplicarse. |
