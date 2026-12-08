# Documento de Arquitectura y Diseño
DOC-003 · A360 · v1.1 · 06-12-2026 · Aprobado · Responsable: Javier Molina

## Estilo y despliegue
Aplicación web modular con frontend separado del backend. Los módulos de dominio se empaquetan en una aplicación Spring Boot; no son servicios autónomos. PostgreSQL es persistencia transaccional. Docker Compose define desarrollo/preproducción; producción usa contenedores UL. Angular consume API REST HTTPS versionada (`/api/v1`).

## Componentes
| Componente | Módulos | Responsabilidad/interfaz |
|---|---|---|
| Web Angular | vistas por módulo | UX, validación de entrada, REST con JWT |
| API/aplicación | MOD-001…007 | casos de uso, autorización, coordinación; OpenAPI |
| Perfiles/Unidades | MOD-001/002 | egresados, campos y configuración por ámbito |
| Eventos | MOD-003 | evento, aforo, inscripción; consulta identidad/unidad |
| Empleo | MOD-004 | oferta, filtro, candidatura; catálogo/permisos |
| Notificaciones | MOD-005 | preferencias y cola de envío; SMTP externo |
| Identidad | MOD-006 | JWT, roles y ámbito |
| Informes | MOD-007 | agregación autorizada |
| PostgreSQL | persistencia | transacciones; separación lógica por unit_id y claves foráneas |

## Relaciones, seguridad y decisiones
Angular → API REST → módulos → repositorios PostgreSQL. Eventos y Empleo consultan Identidad y Unidades; Notificaciones recibe eventos de dominio confirmados mediante cola interna. SMTP e identidad UL son dependencias externas.

JWT identifica sujeto/roles; backend comprueba permisos y ámbito en cada operación (REQ-010/012). No se confía en filtros del navegador. API y BD en red privada, secretos fuera de Git. Contratos documentados con OpenAPI.

- DEC-001: monolito modular para mantener despliegue/transacciones sencillos.
- DEC-002: aislamiento lógico por unit_id y visibilidad explícita, sin replicar datos.
- DEC-003: notificación asíncrona tras confirmar operación.
- DEC-004: catálogo institucional de especialidades compartido.

Cambios a MOD-002/005/006 pueden afectar a todas las unidades. Contratos API requieren revisar consumidor Angular, OpenAPI y regresión. Cambio de visibilidad de ofertas debe revisar MOD-004, autorización MOD-006, configuración MOD-002, posiblemente MOD-005, datos y pruebas. Inventario de suscriptores históricos no es completo; INC-004.

## Diagramas
### Componentes
```mermaid
flowchart LR
 E[Usuario]-->W[Angular / TypeScript]
 W-->|HTTPS REST /api/v1 + JWT|A[Spring Boot API]
 A-->P[MOD-001 Perfiles]
 A-->U[MOD-002 Unidades]
 A-->V[MOD-003 Eventos]
 A-->J[MOD-004 Empleo]
 A-->N[MOD-005 Notificaciones]
 A-->I[MOD-006 Identidad/permisos]
 A-->R[MOD-007 Informes]
 P-->DB[(PostgreSQL 17)]
 U-->DB
 V-->DB
 J-->DB
 N-->DB
 I-->DB
 R-->DB
 N-->SMTP[SMTP UL]
 I-->IDP[Identidad UL]
```
### Arquitectura de despliegue
```mermaid
flowchart TB
 subgraph Cliente
  Angular[Angular]
 end
 subgraph Plataforma A360
  API[Spring Boot modular]
  MODS[MOD-001…MOD-007]
  DB[(PostgreSQL)]
  API-->MODS-->DB
 end
 Angular-->|REST + JWT|API
 API-->|validación|IDP[Proveedor de identidad UL]
 MODS-->|correo asíncrono|SMTP[SMTP UL]
```
### Relaciones entre módulos
```mermaid
flowchart LR
 U[MOD-002 Unidades/configuración]-->P[MOD-001 Perfiles]
 U-->E[MOD-003 Eventos]
 U-->O[MOD-004 Empleo]
 I[MOD-006 Identidad]-->E
 I-->O
 I-->P
 E-->N[MOD-005 Notificaciones]
 O-->N
 P-->R[MOD-007 Informes]
 E-->R
 O-->R
```
Referencias: requisitos DOC-002, modelo DOC-004, incidencias DOC-008, trazabilidad DOC-011.
