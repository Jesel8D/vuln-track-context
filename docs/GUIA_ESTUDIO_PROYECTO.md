# Guía de estudio de VulnTrack

> Actualizada el 1 de diciembre de 2026. Pensada para estudiar el sistema leyendo los repositorios `main`. El producto acordado actualmente es web. Las funciones reales, las de demostración y las que requieren configuración especial se distinguen expresamente.

## 1. ¿Qué hace VulnTrack?

VulnTrack ayuda a llevar un inventario de aplicaciones y dispositivos, identificar qué productos y versiones usan y consultar si NVD publicó vulnerabilidades asociadas a esa identificación.

La idea central se entiende con esta cadena:

```text
Persona registra un activo
        ↓
Registra los productos y versiones observados
        ↓
Busca candidatos CPE y confirma uno
        ↓
Backend consulta CVE por ese CPE
        ↓
Guarda la ejecución y la evidencia recibida
        ↓
Una persona revisa si el hallazgo aplica realmente
```

**Una consulta CVE no es un escaneo técnico del activo.** No prueba una URL, no intenta explotar el producto y no confirma que sea vulnerable. Busca en NVD registros relacionados con un identificador de producto CPE. La aplicabilidad necesita validación humana y contexto adicional.

El proyecto está limitado a la aplicación **web**. La app móvil no forma parte del alcance actual. OWASP ZAP tampoco está operativo en el flujo desplegado/documentado.

## 2. Los cuatro repositorios

| Repositorio | Qué contiene | Dónde empezar |
|---|---|---|
| [Frontend](https://github.com/Jesel8D/vuln-track-frontend) | Interfaz web React, TypeScript y Vite; formularios, navegación y presentación de resultados. | `src/pages/`, `src/features/`, `src/services/api.ts` |
| [Backend](https://github.com/Jesel8D/vuln-track-backend) | API FastAPI, autenticación, permisos, reglas de negocio, persistencia e integraciones NVD. | `app/main.py`, `app/api/`, `app/services/`, `app/integrations/` |
| [Database](https://github.com/Jesel8D/vuln-track-database) | Scripts SQL para PostgreSQL, roles, políticas, datos de ejemplo y pruebas. Es una implementación/propuesta SQL propia; no es una copia de la NVD. | `sql/`, `init/`, `seed/`, `tests/` |
| [Context](https://github.com/Jesel8D/vuln-track-context) | Requisitos, decisiones, arquitectura, límites de seguridad, auditoría y guías compartidas. | `docs/PROJECT_MASTER_CONTEXT.md`, `docs/DECISIONS_AND_OPEN_QUESTIONS.md` |

La separación importante: el navegador nunca debe conectarse directamente a PostgreSQL. La ruta normal es **Frontend → Backend → PostgreSQL**. El Backend también puede consultar NVD cuando su configuración lo autoriza.

### ¿Qué significan V1 y V2?

- **V1** es el flujo heredado de activos con propietario. Sus rutas principales están en `backend/app/api/router.py`, `backend/app/api/analyses.py` y sus tablas/modelos se definen en los SQL de Database y `backend/app/models/database_v1.py`.
- **V2** agrega workspaces, miembros/roles, aplicaciones, tecnologías, dispositivos, confirmaciones CPE y ejecuciones/hallazgos con aislamiento por workspace. El flujo de aplicaciones y CVE está principalmente en `backend/app/api/v2_nvd.py`; el flujo de dispositivos, en `backend/app/api/v2_devices.py`.
- Las migraciones del modelo ORM/API se mantienen en Backend (`alembic/` y `alembic_verification/`). El repositorio Database conserva SQL de inicialización y pruebas propias. No asumas que un script SQL de Database se aplica automáticamente a una instalación existente.

## 3. Cómo entender el stack

- **React** construye componentes de interfaz.
- **TypeScript** verifica los tipos que circulan por la aplicación web.
- **Vite** sirve y compila el frontend.
- **FastAPI** recibe las solicitudes HTTP y define rutas/documentación OpenAPI.
- **Pydantic** valida entradas y respuestas externas.
- **SQLAlchemy** administra sesiones y consultas SQL. En muchos flujos se usa `text()` con parámetros nombrados; evita concatenar valores de usuario dentro del SQL.
- **Alembic** versiona cambios del esquema administrado desde Backend.
- **PostgreSQL** guarda cuentas, inventario, workspaces, identificaciones, ejecuciones, hallazgos y auditoría según el esquema activo.
- **Docker Compose** permite levantar servicios locales aislados cuando Docker Engine está disponible.

## 4. NVD: ¿datos locales o datos reales?

NVD ofrece recursos distintos para **productos CPE** y **vulnerabilidades CVE**. No se debe confundir un catálogo CPE local con una consulta CVE real.

| Dato/operación | Endpoint oficial o almacenamiento | Qué significa |
|---|---|---|
| Buscar productos CPE live | `https://services.nvd.nist.gov/rest/json/cpes/2.0` | El Backend pide candidatos actuales a NVD si se usa modo live. |
| Consultar CVE por CPE | `https://services.nvd.nist.gov/rest/json/cves/2.0` | El Backend pide registros CVE relacionados con el CPE confirmado. |
| Catálogo CPE local | PostgreSQL separado de catálogo, si se sincroniza/importa | Facilita búsquedas locales; su fecha, cobertura y procedencia deben revisarse. No significa que los CVE consultados sean live. |
| Fixture/captura | Datos guardados bajo `backend/tests/fixtures/` o configuración de demostración | Sirve para pruebas o demostraciones repetibles. No es una respuesta actual de NVD. |
| Evidencia de una consulta | Base de la aplicación PostgreSQL | Guarda estado, CPE consultado, cobertura, fechas, hallazgos y metadatos de procedencia; no es una descarga completa de NVD. |

### Respuesta directa: ¿la app usa NVD local o real?

**Puede usar ambas modalidades, según la configuración.** Una instalación de demostración o de desarrollo puede usar fixtures y un catálogo local. El Backend contiene la integración real con los servicios oficiales de NVD; sin embargo, en la configuración predeterminada el CVE live está **deshabilitado**. Para llamarlo realmente, el Backend debe estar en modo `live` y con `CVE_LIVE_ENABLED=true`; el Frontend debe compilarse con `VITE_NVD_MODE=live`. La variable del frontend solo cambia su comportamiento visual/flujo: **no activa ni puede activar el servidor**.

El estado documentado registra una petición GET de solo lectura real a NVD con un CPE de prueba. Sigue faltando la verificación completa del botón en una instancia local conectada con ambas partes configuradas en live y la persistencia del resultado. Por eso no se debe afirmar que cualquier instalación o botón ya esté consultando NVD: hay que comprobar el modo y la fuente que muestra la propia ejecución.

### Código que hace la integración

1. `backend/app/integrations/nvd.py`: cliente del catálogo de productos CPE (`/cpes/2.0`), cuotas y validación de productos.
2. `backend/app/api/cpe_catalog.py` y `backend/app/services/cpe_catalog.py`: buscan candidatos, indican modo/procedencia y acceden al catálogo configurado. Los modos documentados incluyen `fixture` y `live`; el catálogo puede ser local o una fuente de solo lectura según la instalación.
3. `backend/app/integrations/nvd_cve.py`: cliente y contrato de respuestas CVE 2.0.
4. `backend/app/integrations/cve_transport.py`: políticas comunes de transporte, tiempo, solicitudes, páginas y bytes.
5. `backend/app/integrations/nvd_pinned_transport.py`: transporte live hacia el host oficial fijado; resuelve y valida direcciones IP, exige HTTPS/TLS, bloquea redirecciones, proxies ambientales y destinos no permitidos.
6. `backend/app/api/v2_nvd.py`: endpoints de búsqueda/confirmación CPE, solicitud de análisis, historial y hallazgos de aplicaciones/workspaces.
7. `backend/app/services/v2_cve_cache.py`, `v2_cve_reliability.py`, `cve_worker.py` y `nvd_findings.py`: presupuestos, caché/evidencia, reintentos controlados, confiabilidad y normalización de hallazgos.
8. `frontend/src/features/v2/V2CveAnalysis.tsx`, `frontend/src/features/devices/CpeCatalogFields.tsx` y `frontend/src/pages/V2DevicesPage.tsx`: interfaz de CPE, botón CVE y estados de la consulta.

### Secuencia de una consulta CVE live

1. Se registra una aplicación y sus tecnologías, o un dispositivo y su producto/versión.
2. La persona busca candidatos CPE. Cada candidato debe representar el proveedor, producto y versión observados; la aplicación no debe seleccionar automáticamente un candidato ambiguo.
3. Una persona confirma el CPE, dejando fuente, motivo y evidencia. En live, backend verifica que el CPE provenga de una confirmación de NVD, y que corresponda a la versión observada.
4. La persona con rol de escritura solicita el análisis. Backend valida permiso de workspace, estado del activo, identificación, versión, clave idempotente, cuotas y que no exista ya una ejecución activa.
5. Backend crea el registro de ejecución y la auditoría. Después solicita `GET /rest/json/cves/2.0` con `cpeName`, `startIndex` y `resultsPerPage`.
6. La respuesta se valida contra el contrato esperado y límites; Backend guarda registros y cobertura en PostgreSQL. No conserva una copia completa de la base NVD.
7. Frontend muestra el estado, resultados y avisos de cobertura. Los resultados son **potenciales**; alguien debe revisarlos.

Si NVD responde con una cuota agotada o error, la ejecución puede quedar limitada, parcial o fallida. **Fallida no significa cero vulnerabilidades.** Una consulta sin resultados tampoco demuestra que el producto sea seguro.

### Endpoints importantes del flujo CVE (Backend)

El prefijo de las rutas de aplicaciones es:

```text
/api/v2/workspaces/{workspace_id}/applications/{application_id}
```

| Método/ruta | Para qué sirve |
|---|---|
| `GET .../cpe-candidates` | Busca productos CPE candidatos para la aplicación/tecnología. |
| `PUT .../technologies/{technology_id}/cpe` | Confirma un candidato; requiere datos actuales esperados y registra motivo/evidencia. |
| `GET .../technologies/{technology_id}/cpe-confirmations` | Muestra el historial de confirmaciones CPE. |
| `POST .../technologies/{technology_id}/analyses` | Inicia consulta CVE con header `Idempotency-Key`; necesita rol editor/owner, CPE confirmado y backend live para una llamada real. |
| `GET .../analyses` o `GET .../analyses/{run_id}` | Consulta historial/estado de una ejecución. |
| `GET .../analyses/{run_id}/findings` | Recupera hallazgos guardados. |
| `PATCH .../findings/{finding_id}` | Registra revisión humana de aplicabilidad. |

Las rutas de dispositivos están en `backend/app/api/v2_devices.py`. Para conocer parámetros exactos y autenticación, arranca una instancia local y consulta `/docs` o `/openapi.json` del backend.

## 5. Cómo se aplica la seguridad

La seguridad se implementa por capas. Ningún control aislado hace seguro al sistema por sí solo.

### Identidad y sesión

- `backend/app/core/security.py`: hash de contraseña con Argon2id; firma y validación de JWT con algoritmo, audiencia, emisor, tiempos e identificadores requeridos. Evita devolver detalles distintos que faciliten enumerar cuentas y aplica límite local de intentos.
- El JWT es de duración limitada (máximo configurable en Settings, hasta 15 minutos). El frontend lo guarda en memoria; recargar puede pedir iniciar sesión. El logout borra la sesión del navegador, pero no revoca individualmente una copia robada del token.
- `backend/app/core/registration.py` y `backend/app/services/registration.py`: reglas y límites del registro. Los límites actuales son por proceso, no un contador distribuido entre réplicas.

### Autorización y aislamiento de datos

- En V1, los servicios filtran activos por dueño en backend.
- En V2, `workspace_session()` de `backend/app/db/workspace_context.py` instala contexto firmado HMAC de corta duración en una transacción; PostgreSQL aplica RLS (Row-Level Security) y roles del workspace.
- `backend/app/api/v2_nvd.py` y los routers de recursos vuelven a validar el workspace, el rol y la pertenencia de aplicación/tecnología. El cliente no decide el propietario de una fila.
- PostgreSQL usa credenciales con privilegios limitados para la API; el navegador no recibe URL, password SQL ni secreto HMAC.

### Entradas, SQL y límites

- Pydantic valida tipos, tamaños, enums y campos no permitidos en payloads sensibles.
- SQLAlchemy y `text()` parametrizado separan valores de la estructura SQL. Esto ayuda a prevenir SQL injection cuando los valores se pasan como parámetros. **No** protege consultas hechas concatenando strings, ni reemplaza permisos o validaciones; todo SQL nuevo debe revisarse.
- Hay límites en tamaño del cuerpo HTTP, paginación, tiempos de consulta, conexiones de base, páginas/resultados CVE y tamaño de respuestas externas.
- Claves de idempotencia y comprobaciones de estado esperado reducen duplicados y sobrescrituras ante reintentos/concurrencia.

### NVD y red

- El código CVE no acepta URLs de destino del usuario: el host y ruta son constantes.
- El transporte live verifica TLS, bloquea redirecciones y proxy heredado, revisa DNS/IP y fija el destino resuelto para esa petición.
- El cuerpo debe ser JSON esperado y cabe dentro de presupuestos de bytes y tiempo. Se valida el esquema antes de guardarlo.
- La API key NVD es opcional y, si se usa, pertenece al Backend como secreto; nunca se pone en `VITE_*`, pues las variables del frontend compilado quedan públicas.
- Aun con estos controles en la aplicación, el filtro de egress del host/gateway y su prueba fail-closed siguen pendientes para considerar el entorno listo para producción.

### Interfaz y despliegue

- El frontend controla rutas protegidas, muestra estados y errores sanitizados, y mantiene el JWT en memoria. **La interfaz no es una frontera de autorización**; el backend siempre debe repetir el control.
- El Compose candidato añade separación de redes, servicios sin root, capacidades y filesystem limitados, puertos privados y proxy TLS. La configuración concreta vive en `backend/deploy/production/`.
- Persisten riesgos operativos: auditoría actual de imágenes finales, firewall/host, monitorización, backup cifrado y restauración, revocación individual de sesiones y límites compartidos para múltiples réplicas.

## 6. Cómo ver la interfaz web local

La guía de Backend usa Docker y un perfil local persistente. Docker Engine debe estar disponible; **no uses `down -v` ni borres volúmenes** para resolver problemas.

En PowerShell, desde el directorio que contiene los cuatro repositorios, abre Backend y sigue el inicio documentado:

```powershell
cd .\vuln-track-backend
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ".[dev]"
.\.venv\Scripts\python.exe -m scripts.v2_development status --profile rc3-catalog31
.\.venv\Scripts\python.exe -m scripts.v2_development up --profile rc3-catalog31 --frontend ..\vuln-track-frontend --nvd-mode fixture
```

El launcher imprime las direcciones/puertos de esa instalación. La configuración documentada de ese perfil usa frontend `http://127.0.0.1:5191` y API `http://127.0.0.1:8018`. Abre la dirección del frontend y entra/crea una cuenta local según el registro configurado. Este modo sirve para estudiar la UI con fixtures: **no** realiza consulta CVE live a NVD.

Para revisar el contrato API, abre la URL de la API y agrega `/docs`. Para ejecutar CVE live se requiere preparar conscientemente backend live, salida de red autorizada, catálogo/CPE confirmado procedente de NVD y frontend compilado en live. No se recomienda activarlo en producción mientras el filtro de egress no esté cerrado y validado. Revisa primero `backend/docs/GUIA_USO_CONSULTA_CVE_NVD_REAL.md` y no compartas `.local/`, `.env`, tokens ni claves.

## 7. Cómo estudiar el código sin perderse

Sigue un solo flujo de extremo a extremo:

1. **Pantalla:** identifica la página React en `frontend/src/pages/`.
2. **Servicio HTTP:** localiza la función invocada en `frontend/src/services/api.ts`.
3. **Ruta FastAPI:** encuentra el decorador `@router.get/post/put/patch` en `backend/app/api/`.
4. **Permiso y transacción:** encuentra `Identity`, `_authorize()` o `workspace_session()`.
5. **Regla/servicio:** revisa `backend/app/services/` para comportamiento y límites.
6. **Integración externa:** si participa NVD, sigue hacia `backend/app/integrations/`.
7. **Persistencia:** observa el SQL parametrizado, modelo en `backend/app/models/`, migración en `backend/alembic/` y pruebas SQL relacionadas.
8. **Respuesta/UI:** sigue cómo el contrato y el estado vuelven al frontend.
9. **Pruebas:** busca el nombre de la ruta/servicio en `backend/tests/` y `frontend/tests/`.

Comienza por `backend/app/main.py` para ver cómo se ensamblan app, routers, middleware y clientes externos; `frontend/src/main.tsx` y `frontend/src/App.tsx` para el arranque web; `database/README.md` para el alcance SQL. Luego lee los READMEs particulares antes de ejecutar comandos.

## 8. Conceptos para recordar

- **CPE:** nombre estructurado de una plataforma/producto; describe qué software/hardware se observó.
- **CVE:** identificador público de un registro de vulnerabilidad, por ejemplo `CVE-AAAA-NNNN`.
- **NVD:** catálogo de NIST que publica/enriquece información de CVE y CPE; la integración usa API 2.0.
- **Hallazgo potencial:** CVE relacionado por el CPE consultado. No es confirmación de exploitabilidad en el activo.
- **Fixture:** respuesta guardada para prueba/demostración sin consulta en vivo.
- **RLS:** regla de PostgreSQL que limita qué filas puede ver/usar una transacción según identidad/contexto.
- **HMAC:** firma con secreto compartido que permite verificar que el contexto de workspace lo emitió el backend.
- **JWT:** token firmado con identidad y expiración; quien lo posea puede usarlo hasta expiración/rotación, salvo revocación implementada.
- **Idempotencia:** repetir una solicitud con la misma clave no crea una operación duplicada.
- **Cobertura parcial:** la respuesta no representa todos los resultados que NVD reporta; no se presenta como completa.

## 9. Preguntas de repaso

1. ¿Por qué no se conecta el navegador directamente a PostgreSQL?
2. ¿Qué diferencia hay entre buscar un CPE y consultar CVE por ese CPE?
3. ¿Qué dos configuraciones hacen falta para que el botón esté en modo live? ¿Cuál activa realmente la conexión externa?
4. ¿Por qué un CPE candidato no se selecciona automáticamente?
5. ¿Por qué un resultado CVE se etiqueta potencial y requiere revisión?
6. ¿Qué previene una consulta SQL parametrizada y qué controles adicionales siguen siendo necesarios?
7. ¿Qué aplica el contexto HMAC y qué refuerza RLS?
8. ¿Qué significa una ejecución parcial o fallida?
9. ¿Cuáles límites operativos siguen abiertos antes de producción?

### Respuestas breves

1. Para mantener secretos y credenciales en el servidor y centralizar autorización; 2. CPE busca/identifica producto, CVE recupera vulnerabilidades asociadas; 3. Backend live y frontend compilado live, pero la llamada la realiza backend; 4. Puede haber ambigüedad entre producto, versión o edición; 5. NVD no conoce toda la configuración/exposición real del activo; 6. reduce inyección por valores, pero se necesitan autorización, validación, mínimo privilegio y revisión del SQL; 7. limita contexto autenticado por transacción y PostgreSQL restringe filas; 8. la información está incompleta o no pudo consultarse, no es “cero CVE”; 9. egress de host, escaneo de imágenes finales, pruebas DB/migraciones, sesiones revocables, abuso distribuido, host/backup/monitorización y E2E live.

## 10. Documentos útiles

- [Contexto maestro vigente](PROJECT_MASTER_CONTEXT.md)
- [Revisión de controles de seguridad](SECURITY_CONTROLS_REVIEW_2026-11-27.md)
- [Pendientes por repositorio](REMAINING_WORK_2026-11-27.md)
- [Decisiones y preguntas abiertas](DECISIONS_AND_OPEN_QUESTIONS.md)
- [Guía Backend para consulta CVE real](https://github.com/Jesel8D/vuln-track-backend/blob/main/docs/GUIA_USO_CONSULTA_CVE_NVD_REAL.md)
- [README Backend](https://github.com/Jesel8D/vuln-track-backend/blob/main/README.md)
- [README Frontend](https://github.com/Jesel8D/vuln-track-frontend/blob/main/README.md)
- [README Database](https://github.com/Jesel8D/vuln-track-database/blob/main/README.md)

## Límite de esta guía

La guía explica el código y estado documentado en `main`; no certifica el despliegue, no demuestra que una instalación determinada esté en live y no es un pentest. Para afirmar que una consulta fue real en un entorno específico, revisa el modo efectivo, la procedencia de la confirmación CPE y el registro de la ejecución, además de confirmar una respuesta exitosa desde el backend.
