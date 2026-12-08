# Reporte de ejecución – Esquemas y mocks EventHub
Fecha: 8-dic-2026 (hora de Lima)
API: EventHub · versión del contrato: 1.0.0
Resultado: 56 pruebas, 50 pasaron, 6 fallaron

| Ejecución | Hora | Entorno | Peticiones | Pruebas | Pasaron | Fallaron | Duración | Resp. promedio |
|---|---|---|---|---|---|---|---|---|
| Validación de esquemas (API real) | 05:44 p. m. | EventHub – automatización | 12 | 22 | 16 | 6 | 6,3 s | 409 ms |
| Mocks de defectos (mock local, puerto 4500) | 05:46 p. m. | EventHub – automatización | 10 | 34 | 34 | 0 | 1,4 s | 20 ms |

> **Esquemas:** cada respuesta de la API real se valida contra un esquema JSON armado con el contrato (tipos y campos obligatorios con `required`). Un fallo indica que la respuesta no cumple el contrato.
> **Mocks:** un mock local devuelve, para los mismos 10 endpoints, respuestas con un defecto fabricado (tipo incorrecto, campo faltante, nulo o valor fuera del enum). Cada prueba confirma que el esquema **detecta** el defecto (`to.throw()`): verde significa que el esquema falló, como se esperaba.

## Detalle

### Validación de esquemas (API real)
```
PASÓ: 01 POST auth login – esquema AuthResponse | Código 200
PASÓ: 01 POST auth login – esquema AuthResponse | Cumple el esquema
PASÓ: 02 GET events – esquema de la lista paginada | Código 200
FALLÓ: 02 GET events – esquema de la lista paginada | Cumple el esquema → data.data[0].price should be number, data.data[1].price should be number, …
PASÓ: Preparación – POST events – crear evento de prueba | Código 201
PASÓ: 03 GET events id – esquema Event | Código 200
FALLÓ: 03 GET events id – esquema Event | Cumple el esquema → data.data.price should be number
PASÓ: 04 PUT events id – esquema Event actualizado | Código 200
FALLÓ: 04 PUT events id – esquema Event actualizado | Cumple el esquema → data.data.price should be number
PASÓ: 05 POST bookings – esquema Booking creado | Código 201
FALLÓ: 05 POST bookings – esquema Booking creado | Cumple el esquema → data.data.totalPrice should be number, data.data.event.price should be number
PASÓ: 06 GET bookings ref – esquema Booking | Código 200
FALLÓ: 06 GET bookings ref – esquema Booking | Cumple el esquema → data.data.totalPrice should be number, data.data.event.price should be number
PASÓ: 08 GET bookings id – esquema Booking | Código 200
FALLÓ: 08 GET bookings id – esquema Booking | Cumple el esquema → data.data.totalPrice should be number, data.data.event.price should be number
PASÓ: 09 GET bookings id inexistente – esquema ErrorResponse | Código 404
PASÓ: 09 GET bookings id inexistente – esquema ErrorResponse | Cumple el esquema
PASÓ: 07 DELETE bookings id – esquema de confirmación | Código 200
PASÓ: 07 DELETE bookings id – esquema de confirmación | Cumple el esquema
PASÓ: 10 GET config – esquema de flags públicos | Código 200
PASÓ: 10 GET config – esquema de flags públicos | Cumple el esquema
PASÓ: Limpieza – DELETE events – borrar evento de prueba | Código 200
```

### Mocks de defectos (mock local)
```
PASÓ: 01 POST /auth/login – falta un campo | 4 de 4 (mock 200 con JSON, sin required la falta pasa, el esquema detecta la falta, el motivo es el defecto)
PASÓ: 02 GET /events – tipo incorrecto | 3 de 3
PASÓ: 03 GET /events/1 – nulo inesperado | 3 de 3
PASÓ: 04 PUT /events/1 – falta un campo | 4 de 4
PASÓ: 05 POST /bookings – valor fuera del enum | 3 de 3
PASÓ: 06 GET /bookings/ref/EVT-MOCK01 – tipo incorrecto (anidado) | 3 de 3
PASÓ: 07 DELETE /bookings/1 – tipo incorrecto | 3 de 3
PASÓ: 08 GET /bookings/1 – falta un campo (anidado) | 4 de 4
PASÓ: 09 GET /bookings/99999 – falta un campo | 4 de 4
PASÓ: 10 GET /config – tipo incorrecto | 3 de 3
```

## Resumen (IA)

| Petición | Pruebas que pasaron | Pruebas que fallaron | Observación |
|---|---|---|---|
| 01 POST auth login | 2 | 0 | Cumple AuthResponse |
| 02 GET events | 1 | 1 | `price` llega como texto en todos los eventos |
| 03 GET events id | 1 | 1 | `price` llega como texto |
| 04 PUT events id | 1 | 1 | `price` llega como texto |
| 05 POST bookings | 1 | 1 | `totalPrice` y `event.price` llegan como texto |
| 06 GET bookings ref | 1 | 1 | `totalPrice` y `event.price` llegan como texto |
| 08 GET bookings id | 1 | 1 | `totalPrice` y `event.price` llegan como texto |
| 09 GET bookings id inexistente | 2 | 0 | El error cumple ErrorResponse |
| 07 DELETE bookings id | 2 | 0 | Cumple el esquema de confirmación |
| 10 GET config | 2 | 0 | Cumple el esquema de flags |
| Preparación y limpieza | 2 | 0 | Evento de prueba creado y eliminado |
| Mocks (10 endpoints) | 34 | 0 | El esquema detectó los 10 defectos fabricados |

Se ejecutaron 56 pruebas (22 contra la API real y 34 contra el mock): 50 pasaron y 6 fallaron.
Los 6 fallos son de la API real y tienen una sola causa: los campos de precio (`price`, `totalPrice` y `event.price`) llegan como texto, y el contrato los define como número.
Las 34 pruebas del mock pasaron, lo que confirma que los esquemas detectan tipos incorrectos, campos faltantes (incluso anidados), nulos y valores fuera del enum. Por eso los fallos contra la API real son confiables.

**Defecto: los campos de precio llegan como texto (afecta 6 respuestas)**
- Qué pedimos: validar con esquema las respuestas de GET /events, GET /events/{id}, PUT /events/{id}, POST /bookings, GET /bookings/ref/{ref} y GET /bookings/{id}.
- Qué esperábamos: `price` y `totalPrice` de tipo número (el contrato los define como `number`, formato `float`).
- Qué llegó: los mismos campos como texto, en todos los eventos de la lista y en las reservas, incluido el evento anidado (`data.event.price`). El resto de cada respuesta cumple el esquema y los códigos son los esperados.
- Posible causa: no se puede confirmar con lo disponible. Es frecuente cuando el precio se guarda como decimal en la base de datos y la API lo envía como texto para no perder precisión. Riesgo: un cliente que sume precios en JavaScript concatenaría texto en lugar de sumar (`"120.00" + 80` da `"120.0080"`).

## Observaciones de la ejecución
- **Es un solo defecto con 6 evidencias**, no 6 defectos. Conviene reportarlo una vez, con la lista de respuestas afectadas.
- **El valor exacto del precio** (por ejemplo, `"150.00"`) no aparece en las capturas. Para el reporte del defecto, conviene registrarlo desde la consola de Postman o desde el cuerpo de una respuesta.
- **El mock confirma que el esquema no da falsos positivos:** el esquema de Event rechaza un `price` de texto fabricado a propósito (mock 02) y acepta las respuestas que sí cumplen (login, error 404, DELETE y config contra la API real).
- **Datos de prueba eliminados:** la ejecución contra la API real creó el evento 89817 y la reserva 96664, y la limpieza los borró.

## Evidencia
