# Organización y responsabilidades
DOC-005 · A360 · v1.1 · 06-12-2026 · Vigente · Dirección de Sistemas UL

## Roles y personas
| Persona | Cargo | Autoridad/responsabilidad |
|---|---|---|
| Marta Soler | Directora de Sistemas (DS) | Patrocina; aprueba cambios institucionales de riesgo medio/alto tras comité |
| Diego Navarro | Responsable mantenimiento (RM) | Registra y coordina análisis, priorización y liberación |
| Lucía Romero | Analista requisitos (AR) | Especificación, aclaraciones y trazabilidad |
| Javier Molina | Arquitecto (ARQ) | Diseño, dependencias y decisiones arquitectónicas |
| Nuria Vidal | Responsable técnico MOD-001 Perfiles | Mantiene perfiles |
| Pablo Serra | Responsable técnico MOD-002 Unidades | Configuración y datos de unidad |
| Irene Costa | Responsable técnico MOD-003 Eventos | Eventos e inscripciones |
| Samuel Ríos | Responsable técnico MOD-004 Empleo | Ofertas y candidaturas |
| Eva Martín | Responsable técnico MOD-005 Notificaciones | Canales y preferencias |
| Tomás Gil | Responsable MOD-006 Identidad | JWT, permisos y seguridad de ámbito |
| Alba León | Calidad (QA) | Pruebas y aceptación de calidad |
| Carmen Pardo | Seguridad/privacidad (SP) | Privacidad, amenazas y controles |
| Óscar Méndez | Gestor de configuración (GC) | Versiones, baselines, etiquetas Git y artefactos |
| Beatriz Lázaro | Oficina de Egresados (OE) | Representación funcional institucional |
| Representantes de unidad | Administración académica | Aclaran necesidades locales; no aprueban plataforma |

## Autoridad
Responsable técnico propone y estima; no aprueba individualmente el alcance. DS decide tras recomendación del Comité de Cambios (RM, AR, ARQ, QA, SP y representante funcional). Cambios de bajo impacto y dentro de alcance pueden aprobarse por RM con conformidad ARQ y QA; SP obligatorio si hay datos personales/permisos. GC controla baseline, no decide contenido.

## Matriz RACI
R=realiza; A=responsable último; C=consultado; I=informado. En la columna OE/unidad, R/C indica que el representante funcional participa en aclarar y validar necesidades, no que apruebe cambios de plataforma.
| Actividad | DS | RM | AR | ARQ | Resp. módulo | QA | SP | GC | OE/unidad |
|---|---|---|---|---|---|---|---|---|---|
| Registrar/clasificar SM | I | A/R | C | I | I | I | I | I | C |
| Aclarar necesidad/requisitos | I | C | A/R | C | C | I | C | I | R/C |
| Análisis impacto | I | A | R | R | R | C | C | C | C |
| Aprobar cambio de alcance alto | A | R | C | C | C | C | C | I | C |
| Aprobar cambio menor | I | A | C | C | C | C | C* | I | I |
| Diseñar/implementar | I | A | C | C | R | C | C | I | I |
| Validar calidad/aceptación | I | C | C | C | R | A/R | C | I | R/C |
| Actualizar baseline/liberar | I | A | C | C | C | C | C | R | I |

*SP obligatorio si datos personales, permisos o privacidad. DOC-006 prevalece para aprobaciones.

## Referencias
DOC-006 establece el flujo. DOC-008 puede conservar asignaciones históricas que ya no están vigentes.

