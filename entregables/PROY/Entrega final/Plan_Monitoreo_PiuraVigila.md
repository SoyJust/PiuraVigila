# Plan de Monitoreo · PiuraVigila

Curso Integrador I: Sistemas - Software · 2026-2 · versión desplegada **v1.4.1** · 30/11/2026

**Objetivo:** asegurar la **disponibilidad del sistema**. Que las funciones logradas, ya validadas con 145 pruebas automáticas (125 unitarias y 20 de integración) y con los casos de caja negra de la Semana 13, sigan funcionando en producción, y que todo problema o error quede registrado y se atienda.

**Componentes vigilados:** aplicación Java (`piuravigila.jar`, Spring Boot 3.5, HTTPS 8443), base de datos PostgreSQL 18 (`piuravigila_prod`), disco del servidor (fotos, logs, respaldos) y certificado TLS.

## 1. Funcionalidad: qué se vigila y con qué límites

| Indicador | Cómo se mide | Bien | Alerta |
|---|---|---|---|
| App disponible | `GET /actuator/health` | UP | No responde → reinicio automático |
| BD disponible | `GET /actuator/health/db` | UP | Caída |
| Tiempo de respuesta | Carga de la página de inicio | < 3 s | ≥ 3 s |
| CPU del proceso | Muestra de 2 s | < 80 % | ≥ 80 % |
| Memoria del proceso | Usada / RAM total | < 75 % | ≥ 75 % |
| Disco libre | Unidad de `C:\PiuraVigila-deploy` | > 10 % | ≤ 10 % |
| Errores | Líneas `ERROR` en `errores.log`, últimos 5 min | 0 | ≥ 1 |
| Abuso | `WARN` de login fallido, antispam, límites por IP | Aislados | Ráfagas de una misma IP |

## 2. Logs: todo problema o error queda registrado

| Registro | Qué guarda |
|---|---|
| `piuravigila.log` / `piuravigila.json` | Todo evento de la app (fecha, nivel, clase, mensaje), en texto y en JSON |
| `errores.log` | Solo `WARN` y `ERROR`, con la traza completa (90 días) |
| `monitoreo.csv` / `alertas.log` | Resultado de cada revisión y cada alerta |
| Tabla `historial_estado` | Cada cambio de estado de un caso: quién, cuándo y comentario |

Niveles: `INFO` operación normal, `WARN` rechazo o situación a vigilar, `ERROR` fallo que impidió atender una petición. Los logs nunca guardan contraseñas. Cada incidencia se registra con **fecha, síntoma, causa, corrección y reprueba**.

## 3. Plan de revisión: qué, quién, cómo y cuándo

| ¿Qué? | ¿Quién? | ¿Cómo? | ¿Cuándo? |
|---|---|---|---|
| Indicadores de la sección 1 | Sistema (automático) | `monitorear.ps1` en el Programador de tareas: CSV, alertas y reinicio | Cada 5 min |
| Alertas y errores | Responsable de operaciones | Lee `alertas.log` y `errores.log` | Diario |
| Respaldo de BD y fotos | Responsable de operaciones | Verifica el respaldo de las 02:00 (se conservan 7) | Diario |
| Tendencias y limpieza | Administrador del sistema | Revisa `monitoreo.csv`; confirma `limpiar.ps1` (domingos 03:00) | Semanal |
| Recuperación de respaldo | Administrador del sistema | `restaurar.ps1` en una base aparte | Mensual |
| Certificado y espacio | Administrador del sistema | `keytool -printcert`; tamaño de `fotos` y `backups` | Mensual |
| Corrección de errores | Desarrollador | Rastrea en el log, corrige en una rama, prueba (`mvn verify`), PR y nueva versión | Cuando ocurre |

## 4. Cómo se revisa y cómo se evalúa

| Resultado | Criterio | Acción |
|---|---|---|
| **Bien** | Todos los indicadores dentro del límite | Ninguna; queda la fila en `monitoreo.csv` |
| **Alerta** | Un indicador pasa su límite | Se escribe en `alertas.log`; el responsable lo revisa ese día y aplica la acción (liberar disco, revisar hilos en JConsole, reiniciar PostgreSQL) |
| **Falla** | La app no responde | Reinicio automático en máximo 5 min; se investiga la causa en los logs y se registra la incidencia. Si se apagó a propósito (`detener.ps1`), no se reinicia |

**Evidencia real:** el 24/11/2026 (19:22 y 19:32) el monitoreo registró *"La aplicación no responde… Se reinicia automáticamente"* y la app volvió a UP. El 30/11/2026 (10:38 y 10:43) detectó la app apagada a propósito y respetó la decisión: *"sin reinicio (detenida a propósito)"*.

## 5. Cierre: versionado, trazabilidad y escalabilidad

**Versionado.** Formato `MAYOR.MENOR.CORRECCIÓN`, cada versión con etiqueta en git; solo se despliega una versión etiquetada (`desplegar.ps1 -Version vX.Y.Z`). Historial: v0.9-R1 (línea base S12) → v1.0 → v1.1 → v1.2 → v1.3.0 (despliegue) → v1.4.0 (monitoreo) → **v1.4.1** (mapa en duplicados). Si una versión falla, se redespliega la etiqueta anterior.

**Trazabilidad.** Ante un error: el **log** indica qué falló y cuándo → `/actuator/info` indica la **versión y el commit** desplegados → la **etiqueta** lleva al código exacto → el **Pull Request** muestra qué cambio lo causó. En los datos, `historial_estado` registra quién hizo cada cambio.

**Escalabilidad.** El sistema está dimensionado para lo actual: un servidor y los 10 distritos de Piura. Para crecer: zonas y categorías nuevas se agregan en la BD sin tocar el código; varias instancias del `.jar` detrás de un balanceador, moviendo a la BD lo que hoy vive en memoria (límites por IP y huellas de fotos); las fotos podrían pasar a la nube gracias a la interfaz `FotoStorage`; y el código de seguimiento se ampliaría pasado el 9999.
