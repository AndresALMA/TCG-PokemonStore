# TCG Pokémon Store

Storefront de Pokémon TCG Pocket con cliente **React** y API REST en **Express**. El catálogo vive en MongoDB, el carrito en Redis, la autenticación es JWT y el sobre scratch sortea cartas ponderadas por rareza.

> Proyecto grupal de Programación III (UTN FRC). Repositorio original del grupo: [421457-LeonardoMoscovich/TCG-PokemonStore](https://github.com/421457-LeonardoMoscovich/TCG-PokemonStore).

## Stack

| Capa | Tecnología |
|------|-----------|
| Backend | Node.js · Express 4 |
| Base de datos | MongoDB (driver oficial v6) |
| Carrito y caché | Redis 4 (TTL de 24 h) |
| Autenticación | JWT (24 h) · bcryptjs · roles `user` / `admin` |
| Seguridad | helmet · CORS con allowlist · rate limit de 20 req/15 min en login y registro |
| Frontend | React 19 · Vite 8 · Tailwind CSS 4 · React Router 7 |
| UI | Framer Motion · Recharts · lucide-react |
| Datos | `cards.json` con 2.916 cartas |

## Arquitectura

```mermaid
graph TD
    FE["React SPA\nVite :5173"] -->|/api| BE["Express :3005"]
    BE -->|driver| DB[(MongoDB\npokemon_db)]
    BE -->|ioredis| R[(Redis\ncarrito 24h)]
    TCG["TCG externo"] -->|webhooks /api/tcg| BE
```

`server.js` monta los routers de `routes/`, que delegan en `controllers/`. En producción el mismo proceso sirve el build estático de `frontend/dist` y hace catch-all al SPA.

## Estructura

```
.
├── config/          # Conexiones a MongoDB y Redis
├── controllers/     # Lógica de cada recurso
├── middleware/      # JWT, roles y helpers de auth
├── routes/          # Definición de endpoints
├── scripts/         # add-prices, make-admin, migración y mapeo de cartas
├── utils/           # Precios de cartas
├── frontend/        # Cliente React + Vite
├── cards.json       # Catálogo semilla (2.916 cartas)
└── server.js        # Entrada de la API
```

## Requisitos

- Node.js 18 o superior
- MongoDB 6 o superior
- Redis 7 (Docker o local)

## Variables de entorno

Creá un `.env` en la raíz:

```dotenv
MONGODB_URI=mongodb://localhost:27017/pokemon_db
REDIS_URL=redis://localhost:6379
PORT=3005
CORS_ORIGIN=http://localhost:5173
JWT_SECRET=cambiame
TCG_BASE_URL=http://localhost:4000
TCG_WEBHOOK_SECRET=cambiame
```

El frontend usa `VITE_TCG_BASE_URL` en su propio `.env` si necesita apuntar a un TCG externo.

## Puesta en marcha

```bash
npm install
```

Con MongoDB y Redis corriendo:

```bash
# Agrega precios a las cartas según rareza (idempotente).
# Sin este paso el carrito muestra totales en 0.
npm run db:add-prices

npm run dev
```

Verificación:

```bash
curl http://localhost:3005/health
# {"status":"ok","services":{"mongodb":true,"redis":true}, ...}
```

Frontend, en otra terminal:

```bash
cd frontend
npm install
npm run dev
# http://localhost:5173 — el proxy de Vite manda /api a :3005
```

## Scripts

| Comando | Qué hace |
|---------|----------|
| `npm start` | Arranca el servidor con Node |
| `npm run dev` | Arranca con nodemon |
| `npm run db:add-prices` | Asigna precios a todas las cartas según rareza |

Frontend:

| Comando | Qué hace |
|---------|----------|
| `npm run dev` | Vite en `:5173` |
| `npm run build` | Build de producción en `dist/` |
| `npm run lint` | ESLint |
| `npm run preview` | Sirve el build |

## API

| Prefijo | Endpoints |
|---------|-----------|
| `/health` | Estado del servidor y de ambos servicios |
| `/api/cartas` | `GET /`, `GET /:id`, `POST /`, `PUT /:id`, `DELETE /:id` |
| `/api/usuarios` | `registro`, `login`, `logout`, `perfil`, `coleccion`, `perfil/sobres`, `wishlist` |
| `/api/compras` | `carrito` (GET/POST/DELETE), `completar`, `historial` |
| `/api/scratch` | `POST /comprar` |
| `/api/recompensas` | `estado`, `diaria`, `trivia`, `trivia/verificar`, `ruleta/girar`, `logros`, `logros/reclamar` |
| `/api/admin` | `dashboard`, CRUD de cartas, `cartas/bulk-delete`, usuarios y roles |
| `/api/tcg` | `match-result`, `users`, `game-ended`, `coins-spent`, `pack-opened`, `balance-sync` |

## Notas de implementación

- **Carrito**: hash de Redis por usuario con `expire` de 86.400 s; si Redis no está disponible el servidor arranca igual y deshabilita carrito y caché.
- **Scratch**: cuesta 50 monedas y sortea con pesos por rareza (`PESO_RAREZA`), con peso 10 por defecto.
- **Webhooks TCG**: idempotentes por `eventId` mediante índice único en `tcg_webhook_events`.
- **Cierre ordenado**: `SIGINT`/`SIGTERM` cierran MongoDB y Redis antes de salir.
- `db:add-prices` asume la base `pokemon_db`.

## Limitaciones conocidas

- No hay tests automatizados en el repositorio original.
- `docs/INTEGRACION_SITIO_EXTERNO_CONTRATO.md`, referenciado en `comprasController.js`, no está incluido.
- No hay `.env.example`.
