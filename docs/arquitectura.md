# Arquitectura — KUSQIA

## Vista de capas

```mermaid
flowchart TB
  subgraph Cliente
    A[Angular SPA] --> B[Admin de negocio]
    A --> C[POS / mozo]
    A --> D[KDS / cocina]
  end
  subgraph API
    E[chi router] --> F[Middlewares: CORS, auth, seguridad]
    F --> G[Handlers]
    G --> H[Servicios]
    H --> I[Repositorios pgx]
  end
  subgraph Datos
    I --> J[(PostgreSQL)]
    J --> K[RLS por negocio]
  end
  C -->|SSE| L[Hub de eventos]
  D -->|SSE| L
```

## Modelo de datos (simplificado)

```mermaid
erDiagram
  NEGOCIOS ||--o{ SUCURSALES : tiene
  NEGOCIOS ||--o{ USUARIOS_NEGOCIO : tiene
  SUCURSALES ||--o{ AREAS : contiene
  AREAS ||--o{ MESAS : contiene
  NEGOCIOS ||--o{ CATEGORIAS : define
  CATEGORIAS ||--o{ PRODUCTOS : agrupa
  PRODUCTOS ||--o{ VARIANTES : presenta
  SUCURSALES ||--o{ PEDIDOS : registra
  PEDIDOS ||--o{ PEDIDO_ITEMS : contiene
  SUCURSALES ||--o{ CAJAS : abre
  NEGOCIOS ||--o{ AUDITORIA : registra
```

## Autenticación y tenencia

1. El login valida usuario/contraseña con bcrypt y emite un JWT firmado.
2. El token viaja en una cookie `httpOnly`, `SameSite` y `Secure` en producción.
3. El middleware valida la sesión, el estado del negocio y la vigencia del
   acceso, y resuelve el rol y los permisos.
4. Cada handler de negocio recibe el `negocio_id` desde la sesión, nunca desde
   el cuerpo del request.
5. Las consultas filtran por negocio; las políticas RLS del esquema agregan una
   segunda barrera a nivel de base de datos.

## Tiempo real

- El KDS y el salón se suscriben a `/events` con `topics` por sucursal.
- El backend publica eventos cuando cambia un pedido, un ítem o una mesa.
- Si el cliente pierde la conexión, reconecta y recarga el estado actual.

## Despliegue

- nginx sirve el build de Angular y hace proxy de `/api` y `/events`.
- La API escucha en `127.0.0.1` y se ejecuta con systemd.
- PostgreSQL escucha solo en localhost.
- `APP_ENV=production` exige CORS explícito y cookies `Secure`.

## Deuda técnica conocida

- Cobertura de tests baja en comparación con el tamaño del dominio.
- RLS está definido en el esquema, pero falta cerrar la asignación del contexto
  de negocio en todas las transacciones antes de considerarlo la barrera
  principal.
- Sin CI/CD ni migraciones versionadas: el esquema se aplica al arrancar.
