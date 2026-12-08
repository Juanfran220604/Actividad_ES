# Registro de incidencias
DOC-008 · A360 · v1.1 · 06-12-2026 · Vigente · Responsable: Diego Navarro

| ID | Fecha | Descripción | Prioridad/estado | Módulo/versión | Responsable | Resolución/seguimiento |
|---|---|---|---|---|---|---|
| INC-001 | 2024-11-02 | Dos solicitudes simultáneas ocupaban última plaza de evento. | Alta/Cerrada | MOD-003, 1.0.0 | Irene Costa | Restricción transaccional y TC-006 en BL-004. |
| INC-002 | 2025-01-16 | Administrador de unidad podía consultar evento ajeno por URL directa. | Alta/Cerrada | MOD-006/003, 1.0.0 | Tomás Gil | Comprobación ámbito API, BL-005, TC-011. |
| INC-003 | 2025-06-05 | Correo no enviado tras cambiar preferencia; evento de cola perdido en reintento. | Media/Cerrada | MOD-005, 1.2.0 | Eva Martín | Reintento idempotente y auditoría; verificado BL-005. |
| INC-004 | 2025-08-20 | No hay inventario completo de consumidores que reaccionan a visibilidad/oferta ni registro histórico uniforme de versiones de parámetros por unidad. No se puede afirmar impacto exhaustivo transversal. | Media/Abierta | MOD-002/004/005/006, 1.4.0 | Javier Molina | Solicitar inventario de suscripciones y estrategia de migración/configuración; analizar cada unidad. |
| INC-005 | 2025-09-01 | Evento OPEN_UL no visible a egresado de otra unidad por caché. | Media/Cerrada | MOD-003/006, 1.4.0 | Irene Costa | Invalidación de índice y prueba cruzada en 1.4.0. |

## Nota operativa archivada
En registro de asignación de INC-003 aparece “Responsable de notificaciones: Laura Benítez”. Fue contacto que atendió el incidente en enero de 2025. Para asignaciones vigentes consultar DOC-005 y no reutilizar automáticamente contactos históricos.
