# CIA y NIST CSF: marcos para razonar

Dos lentes: **CIA** responde *qué se rompió*, **NIST CSF** responde *en qué fase de defensa actúo*.

## CIA

- **Confidencialidad**: solo quien debe puede leer.
- **Integridad**: nadie modifica sin autorización (y si lo hace, se detecta).
- **Disponibilidad**: el dato o el servicio está ahí cuando se necesita.

Un mismo incidente suele violar varios pilares, **en momentos distintos**. Clasificar por momento ayuda a ver qué control falló en cada fase.

Relacionados (no forman parte de CIA, pero aparecen junto a ella): autenticación, autorización, [no repudio](05_non-repudiation.md).

## NIST CSF 2.0 (2024)

| Función | Pregunta | Ejemplos AWS |
|---|---|---|
| **Govern** *(nueva en 2.0)* | ¿Quién decide, con qué políticas y qué riesgo aceptamos? | SCPs, estrategia multi-cuenta, ownership |
| **Identify** | ¿Qué activos tengo y qué riesgo corren? | AWS Config, inventario, clasificación de datos (Macie) |
| **Protect** | ¿Cómo evito que pase? | IAM de mínimo privilegio, MFA, credenciales de corta duración, Object Lock |
| **Detect** | ¿Cómo me entero? | GuardDuty, CloudTrail (+ data events), alarmas |
| **Respond** | ¿Qué hago cuando pasa? | Runbooks, aislar o revocar credenciales, automatización con EventBridge |
| **Recover** | ¿Cómo vuelvo a operar? | AWS Backup + Vault Lock, replicación cross-account, versionado |

## Common misunderstandings

- **"Cifrar con KMS = Protect contra atacantes"** → solo protege contra quien **no tiene** `kms:Decrypt`. Un atacante con credenciales válidas descifra de forma transparente. Ver [https-tls.md](07_https-tls.md).
- **"CloudTrail = Detect"** → CloudTrail es la **fuente de datos**, no el detector: si nadie lo mira o lo alerta, no detecta nada. Además, por defecto **no registra lecturas ni escrituras de objetos S3** (son *data events*, que se activan aparte).
  - Se configuran en el **trail** (event selectors), no en el bucket. Para comprobarlo: `aws cloudtrail describe-trails` + `get-event-selectors`. Puede existir un **organization trail** gestionado desde otra cuenta.
  - **GuardDuty S3 Protection** analiza los data events de S3 **por su cuenta**, sin que estén activos en CloudTrail. Da detección aunque no haya registro propio.
  - Coste: se cobran por evento. Opción razonable: solo los buckets críticos (selectores avanzados por ARN) o solo las escrituras y borrados.
  - **CloudTrail → Data event coverage** (vista nueva): muestra qué porcentaje de recursos (por ejemplo, `S3::Bucket`) está cubierto por data events. Es la forma más directa de comprobarlo.
  - *Caso real (2026-10-16)*: 2 cuentas de dev independientes, revisadas en sus regiones: 0 % de cobertura de data events y GuardDuty inactivo. **Conclusión: riesgo aceptable**, porque solo hay datos sintéticos (activo de bajo valor) y el coste de los data events no se justifica. Lo que seguiría expuesto aunque no haya datos valiosos: el **abuso de la cuenta** (cripto-minería con credenciales filtradas, factura). Producción queda fuera de mi alcance.

Ejemplo aplicado: [ransomware.md](10_ransomware.md).
