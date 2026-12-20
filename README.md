# LogisticsRoutes — Frontend (Módulo 2)

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-offline-5A0FC8?logo=pwa&logoColor=white)

**LogisticsRoutes** es un sistema de gestión logística para planificar rutas de entrega, administrar la flota y hacer seguimiento a las entregas de última milla.

Este repositorio contiene el frontend del **Módulo 2: Planificación de Rutas y Flota**. Desde aquí el administrador de flota gestiona vehículos y conductores, el despachador revisa las rutas generadas y confirma su despacho, y el conductor ejecuta su ruta desde el celular, incluso sin conexión (PWA).

- **Backend del módulo:** [robertJr18/logistics-routes-backend](https://github.com/robertJr18/logistics-routes-backend) (Spring Boot)
- **Repositorio original del equipo:** [InsoftUnimag/20261LogisticsRoutes](https://github.com/InsoftUnimag/20261LogisticsRoutes)

---

## Descripción

Interfaz web para el sistema de gestión de rutas y entregas. Incluye tres módulos según el rol del usuario: Administrador de Flota, Despachador y Conductor.

## Stack

- **React 18** + **TypeScript** + **Vite**
- **Tailwind CSS** + shadcn/ui (componentes Radix)
- **TanStack Query v5** (estado del servidor)
- **React Router v6** (enrutamiento por rol)
- **vite-plugin-pwa** + **Workbox** (PWA, modo offline)
- **idb** (IndexedDB para caché offline y cola de acciones)
- **Vitest** + **@testing-library/react** (tests)

## Requisitos

- Node 20+
- Backend corriendo en `http://127.0.0.1:8080` (Spring Boot)

## Configuración

Crea un archivo `.env.local` en la raíz si necesitas apuntar a otro host del backend:

```env
VITE_API_PROXY_TARGET=http://127.0.0.1:8080
```

Variables disponibles (ver `.env.example`):

| Variable                | Uso                                                                                          |
|-------------------------|----------------------------------------------------------------------------------------------|
| `VITE_API_PROXY_TARGET` | Destino del proxy de Vite para `/api/*` en `npm run dev`. Por defecto `http://127.0.0.1:8080`. |
| `VITE_API_URL`          | URL base de la API cuando no se usa el proxy de Vite (por ejemplo, en producción). Vacía por defecto. |

## Comandos

```bash
npm install          # Instalar dependencias
npm run dev          # Servidor de desarrollo en http://localhost:5173
npm run build        # Build de producción
npm run preview      # Previsualizar build de producción
npm test             # Ejecutar tests (una vez)
npm run test:watch   # Tests en modo watch
npm run typecheck    # Verificar tipos TypeScript
npm run lint         # Linter ESLint
```

Otros scripts: `npm run format` / `npm run format:check` (Prettier) y `npm run check` (typecheck + lint + formato).

## Roles y rutas

| Rol          | Ruta base       | Descripción                              |
|--------------|-----------------|------------------------------------------|
| FLEET_ADMIN  | `/admin`        | Gestión de flota y conductores           |
| DISPATCHER   | `/despachador`  | Planificación y despacho de rutas        |
| DRIVER       | `/conductor`    | Gestión de paradas y entregas            |

El login redirige automáticamente al home del rol. Las rutas están protegidas con `ProtectedRoute`.

## Funcionalidades por rol

Las rutas públicas son `/` (landing) y `/login`. El token JWT se guarda en `localStorage`; si el backend responde `401`, la sesión se cierra y se vuelve al login.

### Administrador de flota (`/admin`)

| Ruta                              | Qué permite hacer                                                                                       |
|-----------------------------------|---------------------------------------------------------------------------------------------------------|
| `/admin`                          | Pestaña **Flota**: lista de vehículos con contadores (total, disponibles, en tránsito, inactivos). Pestaña **Conductores**: lista de conductores. |
| `/admin/registrar`                | Registrar un vehículo (placa, tipo, modelo, capacidad de peso, volumen y zona de operación).            |
| `/admin/registrar-conductor`      | Registrar un conductor.                                                                                 |
| `/admin/asignaciones`             | Asignar un vehículo disponible y sin conductor a un conductor activo que no tenga vehículo.             |
| `/admin/vehiculo/:placa`          | Ver el detalle del vehículo (capacidades, zona, conductor asignado, ruta activa y rutas asignadas) y darlo de baja. |
| `/admin/vehiculo/:placa/editar`   | Editar un vehículo (la opción se deshabilita mientras el vehículo está en tránsito).                    |

### Despachador (`/despachador`)

| Ruta                          | Qué permite hacer                                                                                           |
|-------------------------------|-------------------------------------------------------------------------------------------------------------|
| `/despachador`                | Tablero de rutas agrupadas por estado: *Creada*, *Lista para Despacho*, *Confirmada* y *En Tránsito* (con avance de paradas exitosas). Permite marcar manualmente una ruta como lista para despacho. Se actualiza cada 30 s. |
| `/despachador/ruta/:id`       | Detalle de la ruta y sus paquetes. Permite **forzar el cierre** de la ruta (estado *Cerrada Forzada*).       |
| `/despachador/despacho/:id`   | Preparar el despacho: excluir paquetes de la ruta, elegir un conductor activo que tenga un vehículo disponible asignado y **confirmar el despacho**. |
| `/despachador/historial`      | Historial de rutas.                                                                                         |
| `/despachador/alertas`        | Alertas calculadas en el cliente a partir de las rutas: rutas creadas con menos de 24 h para su fecha límite, rutas listas para despacho por llegar al 90 % de capacidad, y paradas fallidas o con novedad en rutas en tránsito. |

### Conductor (`/conductor`, PWA)

| Ruta                     | Qué permite hacer                                                                                              |
|--------------------------|----------------------------------------------------------------------------------------------------------------|
| `/conductor`             | Ver la ruta activa y sus paradas, e **iniciar el tránsito**. Se refresca cada 15 s cuando hay conexión.        |
| `/conductor/parada/:id`  | Registrar el resultado de una parada: **entrega exitosa** (la foto de evidencia/POD es obligatoria; nombre del receptor opcional), **parada fallida** (cliente ausente, dirección incorrecta, rechazado por el cliente, zona de difícil acceso) o **novedad grave** (dañado en ruta, extraviado, devolución). |
| `/conductor/cierre`      | Resumen de la ruta (total, exitosas, fallidas, sin gestionar) y **cierre de la ruta**; si hay paradas sin gestionar, el cierre se envía confirmando que quedan pendientes. |

## Módulo conductor (offline-first)

El módulo `/conductor` funciona sin conexión:

- Las acciones (iniciar ruta, registrar parada, cerrar ruta) se encolan en IndexedDB cuando no hay red.
- Al recuperar conexión, el sync engine procesa la cola en orden y sincroniza con el backend.
- Las fotos de evidencia (POD) se almacenan en IndexedDB y se suben al sincronizar.
- La barra de estado (`SyncStatusBar`) indica el estado de sincronización en tiempo real.

### Cómo funciona por dentro

**Almacenamiento (`src/lib/db.ts`).** Base IndexedDB `logistics-conductor` con tres object stores:

| Store             | Contenido                                                                 |
|-------------------|---------------------------------------------------------------------------|
| `rutaActiva`      | Última copia de la ruta activa del conductor (una sola entrada).          |
| `actionQueue`     | Cola de acciones pendientes, indexada por fecha de creación.              |
| `fotosPendientes` | Fotos POD (como `Blob`) tomadas sin conexión, una por parada.             |

**Lectura de la ruta (`useRutaActiva`).** Con conexión, la ruta se pide al backend y se guarda en `rutaActiva`. Sin conexión, o si la petición falla, se muestra la copia guardada.

**Escritura (`useIniciarRuta`, `useRegistrarParada`, `useCerrarRuta`).** Si `navigator.onLine` es verdadero, la acción va directo al backend. Si no:

1. Se agrega a `actionQueue` (`INICIAR_RUTA`, `REGISTRAR_PARADA` o `CERRAR_RUTA`) con un contador de intentos en 0.
2. Si la parada exitosa trae foto, el `Blob` se guarda en `fotosPendientes`.
3. La interfaz se actualiza de forma optimista (estado de la ruta o de la parada) en la caché de React Query y en IndexedDB. Al cerrar la ruta sin conexión, se borra la copia local.

**Sincronización (`src/lib/syncEngine.ts`).**

- **Cuándo:** el motor se inicializa al abrir `/conductor` y escucha el evento `online` del navegador. Cada vez que el dispositivo recupera la conexión, procesa la cola. No hay reintentos periódicos ni con espera: una acción que falla se vuelve a intentar en el siguiente evento `online`.
- **Cómo:** recorre la cola por fecha de creación. Para cada parada exitosa sin URL de foto, primero sube el `Blob` pendiente y luego registra la parada con la URL obtenida. Si una acción tiene éxito, se borra de la cola; si falla, se incrementa su contador de intentos, la acción queda en la cola y el motor sigue con la siguiente.
- **Después:** al terminar emite `sync:queue-processed`, y `useRutaActiva` vuelve a pedir la ruta al backend para reemplazar el estado optimista por el real.

**Estado visible (`SyncStatusBar` + `useSyncStatus`).** Muestra "Sin conexión" con el número de acciones pendientes, "Sincronizando con el servidor…" mientras se procesa la cola, o las acciones que faltan por subir. Se oculta cuando hay conexión y la cola está vacía.

**PWA.** `vite-plugin-pwa` genera el service worker (Workbox, `registerType: "autoUpdate"`). Este precachea los recursos estáticos de la app (JS, CSS, HTML, íconos) y usa `index.html` como fallback de navegación, para que la app abra sin red. El manifest se instala como **"Mis Rutas"** en orientación vertical.

## Estructura del código

```
src/
├── auth/           # Contexto de autenticación, ProtectedRoute, JWT
├── components/     # Componentes compartidos (Navbar, StatusBadge, SyncStatusBar…)
├── hooks/          # React Query hooks por dominio (conductor/, vehiculos/, rutas/…)
├── lib/            # Utilidades puras (formatters, db, syncEngine, syncQueue, zonas)
├── pages/          # Páginas por módulo (admin/, despachador/, conductor/, public/)
├── routes/         # AppRoutes.tsx
├── services/       # Clientes HTTP + mappers DTO → dominio
└── types/          # Tipos de dominio (domain.ts) y DTOs del backend (dto/)
```

### Estructura del proyecto (resumen)

```
frontend-logistics-routes/
├── docs/plans/         # Planes de trabajo por fase (PLAN-00 … PLAN-06)
├── public/             # favicon.svg, robots.txt
├── src/
│   ├── auth/           # AuthContext, ProtectedRoute, useAuth
│   ├── components/     # Navbar, DespachadorSidebar, StatusBadge, SyncStatusBar y ui/ (shadcn)
│   ├── hooks/          # conductor/, conductores/, despacho/, rutas/, vehiculos/
│   ├── lib/            # db.ts, syncQueue.ts, syncEngine.ts, alertas.ts, formatters.ts, queryKeys.ts, zonas.ts
│   ├── pages/          # admin/, auth/, conductor/, despachador/, public/
│   ├── routes/         # AppRoutes.tsx (rutas protegidas por rol)
│   ├── services/       # api.ts, auth.ts, conductor.ts, conductores.ts, despacho.ts, rutas.ts, vehiculos.ts, mappers/
│   ├── test/           # setup.ts de Vitest
│   └── types/          # domain.ts, auth.ts, dto/
├── .env.example        # Variables de entorno de ejemplo
├── vite.config.ts      # Proxy /api y configuración PWA
└── vitest.config.ts
```

## Tests

Los tests están junto al código que prueban (`*.test.ts` / `*.test.tsx`). Cubren:

- Mappers DTO → dominio (`services/mappers/`)
- Formateadores (`lib/formatters.test.ts`)
- Capa HTTP (`services/api.test.ts`, `services/auth.test.ts`)
- Contexto de autenticación y rutas protegidas (`auth/`)
- Lógica de alertas (`lib/alertas.test.ts`)

```bash
npm test
# 86 tests, 12 suites
```

Detalle (verificado con `npm test`: **86 tests en 12 archivos, todos pasan**):

| Archivo                                      | Tests | Qué cubre                                                                 |
|----------------------------------------------|:-----:|---------------------------------------------------------------------------|
| `lib/formatters.test.ts`                     | 14    | Formato de estados de ruta, vehículo, conductor y parada                  |
| `services/mappers/ruta.test.ts`              | 12    | `toRuta`: DTO de ruta → dominio                                           |
| `services/mappers/ruta-conductor.test.ts`    | 12    | `toRutaConductor`: ruta activa del conductor → dominio                    |
| `services/api.test.ts`                       | 8     | Cliente HTTP: header `Authorization`, `skipAuth`, evento en 401 (no en 403), respuesta 204/200 y `ApiError` |
| `services/mappers/conductor.test.ts`         | 7     | `toConductor` y `toRegistrarConductorRequest`                             |
| `services/mappers/parada.test.ts`            | 7     | `toParada`                                                                |
| `services/mappers/vehiculo.test.ts`          | 7     | `toVehiculo`, `toVehiculoRequest` y `toActualizarVehiculoRequest`         |
| `lib/alertas.test.ts`                        | 6     | `derivarAlertas`: vencimiento < 24 h, capacidad 90 %, paradas fallidas/novedad y orden |
| `services/auth.test.ts`                      | 6     | Rol desde los claims del JWT, `parseRole` e `isExpired`                   |
| `auth/ProtectedRoute.test.tsx`               | 4     | Redirección según sesión y rol                                            |
| `auth/AuthContext.test.tsx`                  | 2     | Cierre de sesión ante `auth:unauthorized` y no hidratar sesión con token expirado |
| `test/example.test.ts`                       | 1     | Test de humo                                                              |

La capa offline (`db.ts`, `syncQueue.ts`, `syncEngine.ts`) y las páginas todavía no tienen tests automatizados.

---

## Equipo

- Robert González
- Jose Rodriguez
- Esteban Puello
- Laura Perez

## Contexto académico

Proyecto de la asignatura **Ingeniería de Software**, Universidad del Magdalena, periodo **2026-1**.
