# Descripción general del proyecto
DOC-001 · A360 · v1.0 · 06-12-2026 · Vigente · Oficina de Sistemas UL

## Contexto y propósito
La Universidad del Litoral (UL), universidad pública ficticia, agrupa la Facultad de Ciencias (FC), la Facultad de Ciencias Económicas y Empresariales (FCEE), la Facultad de Ciencias Sociales y Jurídicas (FCSJ), la Escuela Superior de Ingeniería (ESI) y la Facultad de Ciencias de la Educación (FCEd). Los datos de antiguos alumnos se mantenían en sistemas y hojas separados, dificultando actualizar contactos, coordinar actividades y conocer la evolución laboral.

Alumni 360 (A360) es una plataforma web institucional para mantener una comunidad de egresados, publicar oportunidades, organizar eventos y obtener estadísticas. Ofrece servicios comunes con configuración y permisos acotados por unidad académica.

## Alcance y actores
Incluye gestión de egresados/perfiles, unidades y campos configurables, eventos/inscripciones, ofertas/candidaturas, comunicaciones, identidad/permisos e informes agregados. No incluye matrícula, nóminas ni selección de personal UL. Consume identidad institucional y SMTP mediante interfaces externas.

- Egresado: mantiene perfil, preferencias, consulta oportunidades e interactúa con eventos.
- Administrador general: configura unidades y gobierna el servicio transversal.
- Administrador de unidad: gestiona contenidos de su ámbito.
- Responsable de módulo: mantiene técnicamente; no aprueba por sí solo cambios de alcance.
- Oficina de Egresados: representa necesidad institucional y valida procesos.
- Personal autorizado: consulta informes según permisos.

## Módulos
| Módulo | Código | Propósito |
|---|---|---|
| Perfiles y egresados | MOD-001 | Identidad, trayectoria y campos de perfil |
| Unidades y configuración | MOD-002 | Facultades, departamentos, parámetros y ámbito |
| Eventos | MOD-003 | Publicación, aforo e inscripciones |
| Empleo | MOD-004 | Ofertas, especialidades y candidaturas |
| Notificaciones | MOD-005 | Preferencias y comunicaciones |
| Identidad y permisos | MOD-006 | JWT, roles y autorización por unidad |
| Informes | MOD-007 | Métricas agregadas y exportaciones autorizadas |

MOD-002, MOD-005 y MOD-006 son servicios compartidos: una modificación transversal puede afectar a todas las unidades. Configuración por unidad aísla datos/opciones donde el diseño lo permite; no equivale a despliegues separados.

## Arquitectura y restricciones
Frontend Angular/TypeScript separado de backend Java 21 con Spring Boot. API REST documentada con OpenAPI; PostgreSQL 17; JWT; Docker Compose; Git, Maven y npm. Aplicación web modular, no microservicios desplegados independientemente. Disponibilidad objetivo: 99,5 % mensual, excluido mantenimiento anunciado. Datos personales limitados a fines institucionales con control de acceso, minimización y retención UL.

## Referencias
Requisitos DOC-002; arquitectura DOC-003; datos DOC-004; roles DOC-005; mantenimiento DOC-006; baselines DOC-007. Línea vigente: BL-005 / 1.4.0.
