# Suite de pruebas automatizadas de EventHub con Playwright

## Qué es

Suite de pruebas end-to-end con **Playwright y JavaScript** para [EventHub](https://eventhub.rahulshettyacademy.com/), una plataforma de práctica para crear eventos y reservar tickets.

La suite cubre estos flujos:

| Flujo | Casos | Qué verifica |
|---|---|---|
| Inicio de sesión | CP-AUTH-01 a CP-AUTH-04 | Login correcto, credenciales inválidas, contraseña incorrecta y campos vacíos |
| Reservas | CP-BOOK-01 a CP-BOOK-04 | Reserva y confirmación, detalle en «Mis reservas» y total según la cantidad de tickets |
| Gestión de eventos | CP-EVENT-01 a CP-EVENT-03 | Crear y eliminar, cancelar la eliminación y mensajes del formulario vacío |
| Flujo transaccional | CP-FLOW-01 | Crear un evento, reservarlo, verificar la reserva y el descuento de asientos |

Prácticas aplicadas:

- **Page Object Model:** un archivo por pantalla, con una clase base (`BasePage`) para el comportamiento común.
- **Fixtures:** las precondiciones (sesión, evento propio, reserva creada) se resuelven en `tests/fixture.js`.
- **Sesión guardada:** se inicia sesión una vez por worker y el token (localStorage) se reutiliza en cada test.
- **Datos de prueba en JSON**, en la carpeta `test-data/`. Las credenciales viven en `.env`.
- **Datos aislados:** cada test de reserva crea su propio evento y lo elimina al terminar, pase o falle.
- **Esperas por condición:** aserciones con reintento de Playwright, sin esperas fijas.
- **Evidencia solo cuando hace falta:** captura en los fallos y trace en los reintentos.

## Requisitos

- Node.js (versión LTS) y npm.
- Una cuenta de prueba en EventHub.
- Conexión a internet: las pruebas corren contra el sitio público.

## Instalación

Todos los comandos se ejecutan desde la carpeta `playwright/`, donde está `playwright.config.js`.

Instala las dependencias:

```bash
npm install
```

Descarga los navegadores de Playwright:

```bash
npx playwright install
```

## Variables de entorno (.env)

Copia el archivo `.env.example` con el nombre `.env`, en la misma carpeta, y completa tus datos:

| Variable | Descripción |
|---|---|
| `BASE_URL` | `https://eventhub.rahulshettyacademy.com` |
| `LOGIN_USER` | Email de tu cuenta de prueba |
| `LOGIN_PASSWORD` | Contraseña de tu cuenta de prueba |

- Si falta `LOGIN_USER` o `LOGIN_PASSWORD`, los tests que necesitan sesión fallan al inicio con un mensaje que indica qué variable falta.


## Cómo ejecutar

Ejecutar toda la suite:

```bash
npm test
```

Ejecutar en Chromium:

```bash
npm run test:chromium
```

Abrir el reporte HTML de la última corrida:

```bash
npm run report
```

En el reporte puedes filtrar por Passed, Failed, Flaky y Skipped, y ver los pasos, las capturas y el trace de cada test.

Configuración de la ejecución, en `playwright.config.js`:

- **Workers:** como máximo 3 tests a la vez, porque EventHub solo admite 6 eventos por usuario.
- **Reintentos:** 1 en local y 2 en CI.
- **Reportes:** salida en la terminal (`list`), reporte HTML en `playwright-report/` y resultados en `results.json`. Los dos últimos se generan en cada corrida y no se versionan.

## Estructura

```
playwright/
├── pages/                       Page Objects
│   ├── BasePage.js              Comportamiento común (getFieldValue)
│   ├── LoginPage.js             Inicio de sesión
│   ├── EventsPage.js            Lista pública de eventos
│   ├── BookingPage.js           Formulario de reserva y confirmación
│   ├── MyBookingsPage.js        Mis reservas
│   ├── BookingDetailPage.js     Detalle de una reserva
│   └── ManageEventsPage.js      Crear y eliminar eventos (admin)
├── tests/
│   ├── fixture.js               Fixtures: sesión, páginas, datos y limpieza
│   ├── auth/
│   │   └── login.spec.js
│   ├── booking/
│   │   ├── booking.spec.js
│   │   ├── my-bookings.spec.js
│   │   └── ticket-quantities.spec.js
│   ├── events/
│   │   └── manage-events.spec.js
│   ├── flows/
│   │   └── event-booking.spec.js
│   └── utils/
│       ├── date-helpers.js      Fecha futura para los eventos
│       └── price-helpers.js     Formato de montos ($2,500)
├── test-data/                   Datos de prueba (JSON)
│   ├── data-login.json
│   ├── booking-data.json
│   ├── ticket-quantities.json
│   ├── new-event.json
│   └── required-field-messages.json
├── .env.example                 Plantilla de variables de entorno
├── playwright.config.js
└── package.json
```

La carpeta `tests/ejercicios/` contiene prácticas del curso sobre otro sitio y está excluida de la suite (`testIgnore`).

## Métricas

Corrida completa del 19/11/2026 en Chromium, con 3 workers:

| Métrica | Valor |
|---|---|
| Tests ejecutados | 12 |
| Aprobados | 12 (100 %) |
| Fallidos | 0 |
| Flaky | 0 |
| Duración total | 55.9 s |

Por archivo:

| Archivo | Tests | Aprobados | Tiempo acumulado |
|---|---|---|---|
| auth/login.spec.js | 4 | 4 | 39.5 s |
| booking/booking.spec.js | 1 | 1 | 11.7 s |
| booking/my-bookings.spec.js | 1 | 1 | 14.0 s |
| booking/ticket-quantities.spec.js | 2 | 2 | 22.6 s |
| events/manage-events.spec.js | 3 | 3 | 22.9 s |
| flows/event-booking.spec.js | 1 | 1 | 14.6 s |

El tiempo acumulado suma la duración de cada test. Como corren en paralelo, la duración total de la corrida es menor que esa suma.

Estabilidad: en una corrida del 17/11/2026 con cada test repetido 3 veces y sin reintentos, los 30 tests pasaron (10 casos × 3). En esa fecha la suite aún no incluía CP-EVENT-02 ni CP-EVENT-03.