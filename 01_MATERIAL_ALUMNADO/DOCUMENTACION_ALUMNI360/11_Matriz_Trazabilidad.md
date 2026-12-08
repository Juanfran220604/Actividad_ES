# Matriz de trazabilidad
DOC-011 · A360 · v1.0 · 06-12-2026 · Vigente · Responsable: Lucía Romero

| Requisito | Módulo/componente | Caso prueba | Incidencia | Solicitud/cambio | Baseline |
|---|---|---|---|---|---|
| REQ-001 | MOD-001, PostgreSQL | TC-001 alta/edición | — | SM-002/CHG-002 | BL-002…005 |
| REQ-002/004 | MOD-001/002 | TC-002 campos por unidad | — | SM-002/CHG-002 | BL-002…005 |
| REQ-005 | MOD-003 | TC-003 publicación/cancelación | — | SM-003/CHG-003 | BL-003…005 |
| REQ-006 | MOD-003/006 | TC-004 UNIT_ONLY; TC-005 OPEN_UL; TC-006 aforo | INC-001/005 | SM-003/007, CHG-003/005/007 | BL-003/005 |
| REQ-007 | MOD-004/002/006 | TC-007 UNIT_ONLY; TC-008 ALL_UNITS | INC-004 | SM-004/007, CHG-004/005/007 | BL-004/005 |
| REQ-008 | MOD-004/001 | TC-009 filtro/candidatura | — | SM-004/CHG-004 | BL-004/005 |
| REQ-009 | MOD-005 | TC-010 preferencias/reintento | INC-003 | SM-004/CHG-004 | BL-004/005 |
| REQ-010/012 | MOD-006, API | TC-011 acceso cruzado denegado; TC-012 rol general | INC-002 | SM-005/CHG-005 | BL-001…005 |
| REQ-011 | MOD-007 | TC-013 agregado por unidad | — | SM-005/CHG-005 | BL-005 |
| NREQ-001/005 | Operación | TC-014 continuidad/restauración | — | SM-005/CHG-005 | BL-005 |

## Notas
Relación a SM indica origen/cambio, no aprobación automática de nuevas modificaciones. TC-008 prueba que oferta habilitada por admin general se ve transversalmente; no implica que todas lo sean. Detalle de suscriptores MOD-005 y migración de configuraciones históricas no está completo (INC-004); registrar esa limitación.

