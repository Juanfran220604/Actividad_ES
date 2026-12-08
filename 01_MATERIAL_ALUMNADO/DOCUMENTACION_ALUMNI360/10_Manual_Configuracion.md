# Manual de configuración por unidad
DOC-010 · A360 · v1.1 · 06-12-2026 · Vigente · Responsable: Pablo Serra

## Principios
Cada facultad/departamento usa el mismo servicio y esquema. `unit_id` delimita propiedad y administración. La configuración individual no crea una instancia aislada. Solo administradores autorizados cambian parámetros; acciones quedan auditadas. Para roles y seguridad véase DOC-002/003.

## Parámetros configurables
| Área | Configurable por unidad | Alcance compartido/límite |
|---|---|---|
| Perfil | Activar campos opcionales, etiqueta y orden desde catálogo de tipos | Catálogo de tipos/especialidades institucional; sin tipos libres (REQ-004) |
| Eventos | plazo, aforo máximo local, texto, política de inscripción | UNIT_ONLY por defecto. En BL-005 puede marcarse OPEN_UL para egresados autenticados de cualquier unidad. |
| Ofertas | especialidad asociada, contacto, fechas y contenido | UNIT_ONLY por defecto. ALL_UNITS requiere aprobación de administrador general por oferta; la facultad no puede ampliar por sí sola. |
| Notificaciones | preferencia usuario por canal/tipo e idioma de plantilla | SMTP, plantilla institucional y registro comunes; baja prevalece. |
| Permisos | asignación local de administradores de contenido | roles base y verificación de ámbito por MOD-006. |

## Procedimiento
Administrador general crea unidad y administradores. Administrador local modifica parámetros permitidos desde consola. Antes de publicar se valida ámbito, fecha, especialidad y política. Editar una unidad no altera contenido de otras. La visibilidad transversal es un atributo de cada evento/oferta, no permiso implícito para leer todos los datos.

## Restricciones
- Inscripciones normalmente limitadas a unidad organizadora. Solo evento OPEN_UL admite egresados de toda UL (REQ-006/RB-002).
- En ofertas, la configuración ordinaria de facultad no permite cambiar el público a toda UL; el administrador general debe habilitar ALL_UNITS para cada oferta (REQ-007/RB-003).
- Elegibilidad consulta usuario autenticado y ámbito; especialidad coincidente no implica acceso transversal.
- Cambios al catálogo institucional de especialidades pueden afectar MOD-001, MOD-004 e informes.
- Preferencias personales prevalecen sobre configuración de contenido.

## Registro y límites documentales
La versión vigente se consulta en baseline de unidad y queda asociada al registro de auditoría. El inventario no enumera todas las versiones históricas ni todos los consumidores de cambios en ofertas; INC-004 sigue abierto. Para un cambio transversal, solicitar a GC y responsables inventario de configuraciones afectadas y revisar cada unidad.

## Referencias
REQ-002/004/006/007/009/010/012 en DOC-002; modelo DOC-004; roles DOC-005; procedimiento DOC-006; estado DOC-007; incertidumbre INC-004.
