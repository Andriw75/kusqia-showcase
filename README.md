# KUSQIA — SaaS de operación para restaurantes

**POS, mesas y KDS en tiempo real, multi-sucursal y multi-negocio.**

> Caso de estudio. El código de producción es privado; este repositorio reúne la
> arquitectura, las decisiones técnicas y el alcance del producto.

## El problema

Un restaurante suele operar con herramientas separadas: un POS para cobrar, una
planilla para las mesas, un monitor para cocina y una hoja de cálculo para caja.
Cuando el negocio tiene varias sucursales, el aislamiento de datos y la
consistencia entre dispositivos se vuelven el problema principal.

KUSQIA propone una sola plataforma: el mozo toma el pedido en una tablet, la
cocina lo ve al instante en el KDS, la caja cobra y cierra el turno, y el dueño
consulta el reporte del día. Todo con un modelo multi-negocio y multi-sucursal.

## Alcance funcional

- Autenticación de plataforma y de negocio en dos dominios separados.
- Negocios, sucursales, usuarios, roles y permisos.
- Carta con categorías, productos, presentaciones, precios e imágenes.
- Salón, áreas y mesas con estado en vivo.
- POS: pedidos, envío a cocina, cobro y medios de pago.
- KDS en tiempo real con SSE.
- Caja: apertura, arqueo y cierre.
- Reporte del día e impresión de tickets.
- Historial de auditoría.

## Arquitectura

```mermaid
flowchart LR
  U[ Mozo / cajero / cocina ] --> SPA[ Angular 21 SPA ]
  SPA -->|REST / API| API[ Go + chi ]
  SPA -->|SSE / eventos| API
  API -->|pgx| DB[(PostgreSQL 16+)]
  API -->|impresión| P[ Ticket / comanda ]
  ADMIN[ Super-admin ] --> SPA
```

- **Backend:** Go, `chi`, `pgx`, JWT en cookie httpOnly, bcrypt.
- **Frontend:** Angular 21 standalone, signals, CDK.
- **Datos:** PostgreSQL con un esquema por negocio lógico y políticas RLS
  definidas para las tablas de negocio.
- **Tiempo real:** Server-Sent Events para el KDS y el estado de mesas.
- **Despliegue:** nginx delante de la API; el backend escucha en loopback.

## Decisiones técnicas

### Dos dominios de usuario

`super_admins` administra la plataforma (negocios, suscripciones, accesos) y
`usuarios_negocio` opera un restaurante. Los permisos se resuelven por rol y por
sucursal, y el `negocio_id` viaja en la sesión, no en el body.

### Modo producción que falla rápido

Con `APP_ENV=production`, el backend no arranca si falta `CORS_ORIGIN` o si
`COOKIE_SECURE` no está en `true`. La idea es que un deploy incompleto falle en
el arranque y no en producción.

### KDS con SSE

El KDS no hace polling: mantiene una conexión SSE y recibe eventos de pedidos y
cambios de estado. Es más simple que WebSockets para un flujo unidireccional y
atraviesa nginx sin configuración especial.

### Multi-tenancy

El aislamiento se trabaja en dos capas: cada consulta filtra por negocio y el
esquema incluye políticas RLS como defensa en profundidad. La asignación de
roles de base de datos (`kusqia_app` vs `kusqia_admin`) está documentada en
[`docs/arquitectura.md`](docs/arquitectura.md).

## Estado

MVP local funcional: autenticación, tenencia, negocios, usuarios, sucursales,
carta, salón/mesas, POS, KDS, caja, reporte del día e impresión. No hay una demo
pública; el producto se muestra en vivo a pedido.

## Stack

| Capa | Tecnología |
| --- | --- |
| Backend | Go 1.27, chi v5, pgx v5 |
| Frontend | Angular 21, TypeScript, signals |
| Base de datos | PostgreSQL 16+ |
| Tiempo real | Server-Sent Events |
| Infra | nginx, systemd |

## Sobre este repositorio

Este repositorio **no contiene el código del producto**. Publica únicamente
documentación técnica y de producto, sin credenciales, datos de clientes ni
lógica propietaria. Todos los derechos reservados.
