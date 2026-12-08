# Documento de Requisitos del Sistema (DRS)
DOC-002 · A360 · v1.2 · 06-12-2026 · Aprobado · Responsable: Lucía Romero, análisis de requisitos

Los requisitos siguientes están implementados en BL-005 salvo indicación contraria. Prioridad: Alta/Media. Véanse DOC-003, DOC-004 y DOC-011.

## Requisitos funcionales
| ID | Nombre y descripción | Prioridad/estado | Módulo | Criterio de aceptación |
|---|---|---|---|---|
| REQ-001 | Alta y actualización de egresados con contacto y unidad académica. | Alta/vigente | MOD-001 | Usuario autorizado crea/actualiza y se registra unidad. |
| REQ-002 | Perfil profesional: formación, situación laboral, especialidad y campos adicionales habilitados para su unidad. | Alta/vigente | MOD-001/002 | Campos comunes y propios de unidad se validan y persisten. |
| REQ-003 | Administración de unidades/departamentos con estado activo y configuración individual. | Alta/vigente | MOD-002 | Administrador general crea unidad; cada registro conserva ámbito. |
| REQ-004 | Administrador de unidad define etiquetas y campos opcionales desde catálogo permitido. | Media/vigente | MOD-001/002 | Afecta solo a unidad propietaria; no permite tipos arbitrarios. |
| REQ-005 | Crear, publicar, cancelar y consultar eventos con fecha, unidad, aforo y política de inscripción. | Alta/vigente | MOD-003/002 | Se muestra según unidad/estado; cancelación impide inscripción nueva. |
| REQ-006 | Egresado consulta e intenta inscribirse a evento publicado; se respetan aforo, plazo y elegibilidad. | Alta/vigente | MOD-003/006 | Se rechazan duplicados, cerrados y no elegibles. Inscripción de unidad organizadora salvo evento “abierto UL”. |
| REQ-007 | Publicar ofertas con unidad, especialidades, fechas, visibilidad y contacto. | Alta/vigente | MOD-004/002 | Oferta activa se muestra según ámbito y visibilidad configurados. |
| REQ-008 | Egresado consulta ofertas visibles y registra candidatura; filtros por especialidad y ubicación. | Alta/vigente | MOD-004/001 | Solo ofertas activas visibles; candidatura asociada. |
| REQ-009 | Notificaciones de eventos/ofertas respetan preferencias y canales habilitados. | Media/vigente | MOD-003/004/005 | MOD-003 y MOD-004 producen los eventos de dominio; MOD-005 aplica preferencias y entrega. Baja se respeta y cada envío queda auditado. |
| REQ-010 | Roles general, unidad, módulo, egresado y personal autorizado. | Alta/vigente | MOD-006 | API deniega operaciones no autorizadas y verifica ámbito. |
| REQ-011 | Informes de inserción laboral y participación por unidad con datos agregados. | Media/vigente | MOD-007 | Exportación aplica rol/filtros; no expone contacto individual. |
| REQ-012 | Toda operación de recurso de unidad comprueba ámbito del usuario. | Alta/vigente | MOD-006 | Pruebas cubren acceso cruzado permitido y denegado. |

## Requisitos no funcionales
| ID | Descripción | Módulo | Verificación |
|---|---|---|---|
| NREQ-001 | Disponibilidad mensual ≥99,5 %, excluido mantenimiento comunicado. | Plataforma | Métrica mensual |
| NREQ-002 | Con 300 sesiones concurrentes, p95 de lecturas ordinarias ≤2 s. | API/BD | Prueba de carga |
| NREQ-003 | TLS en tránsito, copias cifradas, secretos fuera del repositorio. | Plataforma | Revisión de configuración |
| NREQ-004 | Minimización de datos, acceso por rol/unidad, auditoría administrativa. | MOD-001/006 | Revisión de permisos |
| NREQ-005 | Copias diarias; RPO 24 h y RTO 8 h. | Operación | Ejercicio de restauración |
| NREQ-006 | API versionada y OpenAPI en cada liberación. | API | Revisión de artefacto |

## Reglas y restricciones
- RB-001: el registro pertenece a una unidad; administración delimitada por ámbito, salvo visibilidad explícita transversal.
- RB-002: “abierto UL” es política de evento; valor por defecto UNIT_ONLY.
- RB-003: en ofertas, valor por defecto UNIT_ONLY. Administrador general puede habilitar ALL_UNITS en una oferta concreta.
- RB-004: especialidad es catálogo institucional compartido; unidades no lo redefinen.
- RB-005: una propuesta no está implementada hasta incluirse en baseline liberada.

REQ-006 depende de REQ-010/012. REQ-007/008 dependen de REQ-012; REQ-009 depende de REQ-005/007 y de preferencias de comunicación para avisos de eventos/ofertas. MOD-003 y MOD-004 son productores; MOD-005 gestiona preferencias y entrega. REQ-004 depende del catálogo de MOD-002. DOC-011 relaciona pruebas e incidencias.

