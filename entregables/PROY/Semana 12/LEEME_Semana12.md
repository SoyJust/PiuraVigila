# Semana 12 · Planificación posterior al APF3 y línea base corregida v0.9-R1

PiuraVigila · Curso Integrador I: Sistemas - Software · 2026-2 · revisión del 12/11/2026

## Qué pedía la semana

Convertir las observaciones de APF1, APF2 y APF3 en un **plan de corrección priorizado** (observación → causa → impacto → prioridad → acción → cierre con evidencia) y dejar una **línea base estable `v0.9-R1`** como punto de partida de las pruebas de la Semana 13.

## Línea base corregida

| Elemento | Valor |
|---|---|
| Etiqueta | `v0.9-R1` (12/11/2026), commit `b3bf6ed` |
| Contenido | Correcciones de APF1 (PR #5), APF2 (PR #6) y verificación de cierre de APF3 (PR #7) |
| Pruebas | 55 pruebas unitarias en verde (`mvn test`) |
| Repositorio | https://github.com/SoyJust/PiuraVigila (rama `main`) |
| Uso posterior | La Semana 13 prueba exactamente esta línea base (ver `PROY\Semana 13\LEEME_Semana13.md`) |

La línea base **no congela** el sistema: es el punto estable desde el cual se agregan pruebas (S13), seguridad (S14), despliegue (S15), monitoreo (S16) y mantenimiento (S17).

## Plan de corrección priorizado

Prioridad: **Crítica** bloquea ejecución, datos o seguridad · **Alta** afecta arquitectura, trazabilidad o comportamiento importante · **Media** reduce calidad o claridad · **Baja** presentación o documentación.

| # | Observación | Causa | Impacto | Prioridad | Acción (PR) | Cierre / evidencia |
|---|---|---|---|---|---|---|
| C-01 | La regla de duplicados del diseño (hash de foto + zona + 24 h) no coincidía con el código | El diseño de APF2 se hizo antes de implementar | Requisito, BD y BPMN inconsistentes con el sistema; no se podía probar la regla | **Alta** | Regla única: caso abierto de la misma categoría y zona, y confirma el ciudadano (RF-05, RN-01, `reporte_original_id`), aplicada en BPMN, BD, UX/UI y documentación (PR #6) | Documentos APF2 rev1 alineados con `database/01_schema.sql`; prueba `detecta_duplicado_abierto…` en verde |
| C-02 | La tabla del panel mostraba los ID de categoría y zona en lugar de sus nombres (DEF-02, visible en EV-10) | La plantilla imprimía `categoriaId()` y `zonaId()` | El personal municipal no podía leer la tabla de casos | **Alta** | `FilaPanel` lleva los nombres resueltos en `ReporteService.listarPanel()` (PR #5) | Prueba unitaria nueva; captura EV-26 del panel corregido |
| C-03 | El SQL físico de APF2 no estaba sincronizado con el esquema vigente | El esquema cambió durante el desarrollo de APF3 | La BD documentada no se podía reconstruir igual a la real | **Alta** | SQL sincronizado: secuencia del código (RNF-03), `CHECK` del código y del vínculo; probado en PostgreSQL 18 sobre una base temporal (PR #6) | `PiuraVigila_DisenoFisico_v0_5.sql` = `01_schema.sql` + `02_seed.sql` |
| C-04 | En el BPMN, el antispam iba después de buscar el caso y faltaba la rama del reporte vinculado | El diagrama no se actualizó con el código | Proceso documentado distinto al real | **Media** | Antispam antes de la búsqueda, compuerta de confirmación y rama "Reporte vinculado"; PNG exportado (PR #6) | `PiuraVigila_BPMN_v0_4.png` |
| C-05 | Requerimientos desalineados con el código (RF-04 a RF-07, RNF-01) y faltaban RN-01 y RNF-03 | La matriz se escribió en APF1, antes del diseño final | Trazabilidad requisito → código incompleta | **Media** | Matriz v0.5 alineada; se agregan RN-01 y RNF-03 (PR #5) | `PiuraVigila_Requerimientos_v0_3.xlsx` rev1 |
| C-06 | La consulta mostraba "Próxima acción", retirada de los requerimientos | Prototipo y UX anteriores al cambio | Pantalla documentada distinta a la real | **Media** | "Última actualización" y línea de tiempo en prototipo, UX/UI y documentación (PR #5 y #6) | Prototipo rev1 y `PiuraVigila_Documentacion_v0_6.md` |
| C-07 | El Gantt del PMBOK solo cubría S1–S4 y el desarrollo no figuraba donde ocurrió | Planificación inicial sin actualizar | El plan no reflejaba el avance real ni la Unidad 4 | **Media** | Gantt S1–S18, desarrollo en S9–S11 y Unidad 4 por semana; decisiones D10 a D12 (PR #5) | `PiuraVigila_PMBOK_v0_2.xlsx` rev1 |
| C-08 | Valores fuera de las listas de validación de las plantillas ("Entregado", "Corregido", "Tarea"…) | Llenado manual sin respetar las listas | Plantillas con datos no válidos para la rúbrica | **Baja** | Estados y tipos ajustados a cada lista (PR #5 y #6) | Plantillas APF1 y APF2 rev1 |
| C-09 | Lean Canvas con rótulo "Plantilla editable" y campo "Grupo" vacío | Detalle de presentación | Documento incompleto | **Baja** | Rótulo retirado y campo completado (PR #5) | `PiuraVigila_LeanCanvas_v0_1.docx` rev1 |
| C-10 | La verificación FV-07 (Excel) seguía en amarillo | Faltaba evidencia de la descarga real | Requisito sin cierre verificable | **Media** | Descarga real del Excel desde el panel (PR #7) | EV-27: captura y archivo descargado; FV-07 en verde |

**Orden aplicado:** primero lo que impedía probar o mantener coherente el sistema (C-01 a C-03), después lo que afectaba la trazabilidad y los procesos (C-04 a C-07, C-10), y al final la presentación (C-08, C-09).

## Pendientes conscientes (postergados con motivo)

| Pendiente | Motivo | Dónde se resolvió |
|---|---|---|
| Pruebas contra PostgreSQL real | Requerían Failsafe y una base de pruebas | Semana 13 (`ReporteDAOJdbcIT`) |
| Seguridad avanzada (CSP, HSTS, cookies seguras) | Fuera del alcance del 40 % | Semana 14 y 15 |

## Archivos

| Archivo | Contenido |
|---|---|
| `LEEME_Semana12.md` | Este documento: plan de corrección y línea base |
| `Evidencias/S12-E1_etiqueta_v0.9-R1.txt` | Etiqueta `v0.9-R1` y commits que la componen |
