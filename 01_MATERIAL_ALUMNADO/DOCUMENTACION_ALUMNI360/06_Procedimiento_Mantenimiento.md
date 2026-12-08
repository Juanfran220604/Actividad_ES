# Procedimiento de mantenimiento
DOC-006 · A360 · v1.0 · 06-12-2026 · Aprobado · Responsable: Diego Navarro

Proceso basado conceptualmente en prácticas de mantenimiento de software (incluida ISO/IEC/IEEE 14764 como referencia), sin atribuir requisitos textuales concretos a la norma.

## Flujo y participación
1. **Recepción/registro:** RM asigna SM, fecha, solicitante y estado `Recibida`.
2. **Clasificación:** RM propone correctiva, adaptativa, perfectiva o preventiva, prioridad y urgencia; incidencia también se registra en DOC-008.
3. **Análisis inicial:** AR comprueba alcance, necesidad y criterios; solicita aclaraciones. Petición informal no es compromiso.
4. **Impacto:** ARQ y responsables técnicos identifican módulos, datos, APIs, unidades, seguridad, operaciones, documentación, pruebas y dependencias; QA/SP consultados si aplica. Registrar desconocidos y supuestos.
5. **Viabilidad:** RM consolida estimación, riesgos, dependencias y alternativas.
6. **Decisión:** DS/Comité o RM según DOC-005. Resultado Aprobada/Rechazada/Aplazada/Requiere información, con justificación.
7. **Planificación/implementación:** responsable de módulo trabaja en rama controlada; cambios enlazan SM y requisito/incidencia. Este escenario no solicita programar.
8. **Verificación:** QA revisa criterios, regresión y autorización; SP controles si corresponde. Solicitante valida resultado.
9. **Actualización documental:** AR actualiza DRS/trazabilidad; ARQ diagramas; GC verifica artefactos.
10. **Liberación:** RM autoriza ventana; GC etiqueta/publica baseline con notas, versión API, migraciones y reversión.
11. **Cierre:** RM verifica incidencias, aceptación, documentos y comunicación; conserva evidencia.

## Información obligatoria de una Solicitud de Modificación
Identificador/fecha; solicitante/unidad; problema/objetivo; descripción; justificación/beneficio; alcance/exclusiones; usuarios afectados; requisitos vinculados; módulos/artefactos; prioridad propuesta/motivo; riesgos/impacto; criterios de aceptación; dependencias; supuestos; preguntas abiertas; decisión/responsable/fechas cuando se asignen. No inventar estimaciones ni aprobaciones.

## Estados y decisión
`Recibida` → `En análisis` → (`Requiere información` ↔ `En análisis`) → `Aprobada`/`Rechazada`/`Aplazada` → `Planificada` → `En curso` → `En verificación` → `Liberada` → `Cerrada`. Una SM puede cerrarse sin implementación; la decisión queda trazada.

Aceptar análisis si hay solicitante autorizado, necesidad entendible y alcance investigable. Antes de aprobar, resolver ambigüedades que cambien elegibilidad, datos, privacidad, seguridad, alcance transversal o criterios. Rechazar si contradice política sin alternativa o carece de valor; aplazar ante dependencia/recursos. Una mención histórica no implica aprobación.

## Control
GC mantiene Git, etiquetas de baseline, configuración y artefactos. Liberación conserva DRS, DAS, OpenAPI, pruebas y manual afectados. Cambios compartidos requieren análisis por unidad y regresión de autorizaciones. Consultar DOC-007/009/011.
