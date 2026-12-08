# Modelo de datos
DOC-004 · A360 · v1.0 · 06-12-2026 · Vigente · Responsable: Javier Molina · Referencias DOC-002/003

## Entidades
| Entidad | Atributos relevantes | Restricciones |
|---|---|---|
| Unidad | unit_id, nombre, tipo, activa | identificador único; contiene departamentos |
| Departamento | dept_id, unit_id, nombre | pertenece a Unidad |
| Egresado | alumnus_id, unit_id, nombre, email, consentimiento, estado | unidad de referencia |
| PerfilProfesional | profile_id, alumnus_id, specialty_id, situación, ubicación | relación 1:1 vigente |
| CampoUnidad/ValorCampo | field_id, unit_id, clave, tipo; alumnus_id, valor | clave por unidad; tipo dentro de catálogo |
| Evento | event_id, unit_id, título, fecha, aforo, política, estado | política UNIT_ONLY u OPEN_UL |
| InscripcionEvento | event_id, alumnus_id, fecha, estado | clave única evento-egresado; control transaccional de aforo |
| OfertaEmpleo | offer_id, unit_id, specialty_id, visibilidad, fechas, estado | UNIT_ONLY o ALL_UNITS; ALL_UNITS requiere autorización central |
| Candidatura | offer_id, alumnus_id, fecha, estado | única por oferta-egresado |
| Especialidad | specialty_id, nombre, activa | catálogo institucional compartido |
| PreferenciaComunicacion | alumnus_id, canal, tipo, habilitada | baja prevalece sobre envío |
| Notificacion | notification_id, alumnus_id, referencia, tipo, estado, fecha | audita entrega, evita duplicar perfil |
| Usuario/Rol | user_id, subject, role, unit_id | rol y ámbito validados por MOD-006 |
| ConfiguracionFacultad | unit_id, parametros_evento, parametros_oferta, campos | una por unidad, esquema permitido |

## Relaciones
```mermaid
erDiagram
 UNIDAD ||--o{ EGRESADO : agrupa
 UNIDAD ||--o{ EVENTO : organiza
 UNIDAD ||--o{ OFERTA_EMPLEO : publica
 UNIDAD ||--|| CONFIGURACION_FACULTAD : configura
 EGRESADO ||--|| PERFIL_PROFESIONAL : tiene
 ESPECIALIDAD ||--o{ PERFIL_PROFESIONAL : clasifica
 ESPECIALIDAD ||--o{ OFERTA_EMPLEO : etiqueta
 EVENTO ||--o{ INSCRIPCION_EVENTO : recibe
 EGRESADO ||--o{ INSCRIPCION_EVENTO : realiza
 OFERTA_EMPLEO ||--o{ CANDIDATURA : recibe
 EGRESADO ||--o{ CANDIDATURA : presenta
 UNIDAD ||--o{ DEPARTAMENTO : contiene
```

La unidad es propietaria del contenido. Una oferta ALL_UNITS es consultable transversalmente; UNIT_ONLY solo en su unidad. Inscripción de eventos sigue política. La configuración no altera propiedad del registro.

## Límites
`unit_id` se almacena en recursos para autorización y estadísticas; informes agregados omiten identificadores personales. El mecanismo detallado de versionado de parámetros de configuración no está descrito por completo; INC-004 solicita completar inventario antes de cambios de propagación.
