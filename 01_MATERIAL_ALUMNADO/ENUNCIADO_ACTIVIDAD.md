# Alumni 360: Mantenimiento software asistido por inteligencia artificial
## ¿Podemos confiar en un LLM para comprender y mantener un sistema software?

**Evolución del Software · Ingeniería Informática · 30–40 minutos · Trabajo individual**

## Contexto y objetivos
Eres una persona recién incorporada al equipo de mantenimiento de Alumni 360, plataforma de la Universidad del Litoral. El equipo original no está disponible. Debes comprender el sistema a partir de sus documentos y analizar una petición de cambio. Puedes usar Google NotebookLM como apoyo; la documentación puede contener información de distintas fechas y nivel de detalle. Investiga y justifica tus conclusiones.

Cada estudiante trabaja de forma autónoma, crea y utiliza su propio cuaderno NotebookLM, consulta personalmente las fuentes y elabora sus propias respuestas/documentos. No hay trabajo en grupo ni reparto de tareas. No se programa ni modifica código.

Objetivos: comprender la documentación y trazabilidad; localizar requisitos, módulos, responsables y baselines; formular consultas; comprobar respuestas originales; elaborar Solicitud de Modificación y análisis preliminar; identificar límites de automatización.

## Preparación
Carga los doce documentos funcionales del proyecto de `DOCUMENTACION_ALUMNI360`. DOC-013 es un registro de auditoría que puede omitirse. Puedes añadir este enunciado. Pide referencias, pero comprueba cada cita en el archivo correspondiente. Anota falta de evidencia. No cargues documentos docentes.

## Fase 1 — Conocer el proyecto (5 min)
Responde con evidencia: (1) objetivo, (2) módulos principales, (3) particularidad de configuración por facultad, (4) tecnologías de arquitectura.

## Fase 2 — Investigar (10 min)
**2.1 Eventos.** ESI pregunta si sus egresados pueden inscribirse a eventos de otras facultades. Identifica requisitos, módulos, baseline inicial de eventos, restricciones actuales y fuentes. Distingue valor predeterminado de opciones para evento concreto.

**2.2 Responsables.** Ciencias quiere añadir un campo al perfil profesional. Identifica responsable técnico MOD-001, responsable de requisitos, autoridad para aprobar y personas del análisis. Justifica.

**2.3 Verificación.** Investiga si existe una propuesta de recomendaciones automáticas de ofertas según especialidad y determina disponibilidad actual. Contrasta historial, requisitos y baseline; aporta fuentes.

## Fase 3 — Solicitud de Modificación (10–15 min)
Petición informal de ESI:

> “Desde la Escuela Superior de Ingeniería queremos mejorar el sistema de ofertas de empleo. Actualmente nuestros antiguos alumnos reciben ofertas que no siempre están relacionadas con sus estudios. Nos gustaría que el sistema pudiera enviarles ofertas más relevantes según su especialidad y que también pudieran consultar otras oportunidades publicadas por diferentes facultades. Creemos que sería una mejora importante para nuestros egresados”.

Investiga requisitos de empleo, módulos afectados, restricciones de configuración, responsables, baseline actual e información faltante. Redacta SM preliminar individual con la plantilla. No supongas que “más relevantes” u “otras oportunidades” tengan un único significado. No inventes ID asignado, aprobación, estimación ni decisión. Separa hechos, hipótesis y preguntas.

Incluye análisis preliminar: unidades/perfiles, MOD-004/002/006, posibles dependencias de notificación, pruebas, privacidad y regresión. Indica qué impacto no puede cerrarse documentalmente.

## Fase 4 — Reflexión crítica (5–10 min)
1. ¿Qué tarea aceleró NotebookLM y qué evidencia?
2. ¿Qué dificultad encontraste?
3. ¿Qué respuesta fue incompleta/ambigua o verificaste?
4. ¿Fue sencillo encontrar y comprobar fuentes?
5. ¿Qué riesgo habría al decidir solo con IA?
6. ¿Qué tarea no delegarías por completo y por qué?

## Entregables individuales
1. Ficha de investigación: respuestas, documentos/secciones/IDs, evidencias contrastadas e incertidumbres.
2. Solicitud de Modificación con impacto preliminar y preguntas abiertas.
3. Reflexión crítica: ventajas, límites y ejemplo concreto de verificación.

No se requiere conversación completa de NotebookLM. La calidad del razonamiento y verificación importa más que la longitud. Sigue las instrucciones de entrega del profesorado.


