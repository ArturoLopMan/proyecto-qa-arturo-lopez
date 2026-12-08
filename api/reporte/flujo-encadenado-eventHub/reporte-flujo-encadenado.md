# Reporte de ejecución – Flujo encadenado EventHub
Fecha: 8-dic-2026, 05:33 p. m. (hora de Lima)
API: EventHub · versión del contrato: 1.0.0
Ejecución: Postman Collection Runner · entorno EventHub – automatización · 1 iteración · 9,9 s · respuesta promedio 550 ms
Resultado: 58 pruebas, 57 pasaron, 1 falló

> 15 peticiones encadenadas con variables: registro → crear evento (id 89815) → verificar → reservar (reserva 96662) → actualizar → negativos de creación → limpieza. Todas las peticiones incluyen la prueba "Tiempo de respuesta menor a 3000 ms".

## Detalle
```
PASÓ: POST auth register – usuario nuevo – 201 | 4 de 4 (tiempo, código 201, success y token, user.email igual al enviado)
PASÓ: POST events – evento válido – 201 | 7 de 7 (tiempo, código 201, JSON, message, estructura Event, datos guardados = enviados, asientos libres = totales)
PASÓ: GET events – id del evento creado – 200 | 3 de 3 (tiempo, código 200, es el evento creado)
PASÓ: GET events – búsqueda por título – 200 | 4 de 4 (tiempo, código 200, el evento aparece en el listado, pagination presente)
PASÓ: POST bookings – 2 entradas del evento creado – 201 | 5 de 5 (tiempo, código 201, message, reserva confirmada con referencia, totalPrice = price × quantity)
PASÓ: GET events – asientos después de reservar – 200 | 3 de 3 (tiempo, código 200, availableSeats bajó de 5 a 3)
PASÓ: POST bookings – más entradas que asientos libres – 400 | 3 de 3 (tiempo, código 400, rechaza por asientos insuficientes)
FALLÓ: PUT events – cambiar título y precio – 200 | 4 de 5 → La reserva existente se conserva (availableSeats = 3) → expected 5 to deeply equal 3
PASÓ: POST events – sin title – 400 | 4 de 4 (tiempo, código 400, error = "Validation failed", details señala title)
PASÓ: POST events – fecha con formato inválido – 400 | 4 de 4 (tiempo, código 400, error = "Validation failed", details señala eventDate)
PASÓ: POST events – totalSeats de texto – 400 | 4 de 4 (tiempo, código 400, error = "Validation failed", details señala totalSeats)
PASÓ: DELETE bookings – cancelar la reserva – 200 | 3 de 3 (tiempo, código 200, message = "Booking cancelled")
PASÓ: GET events – asientos restaurados – 200 | 3 de 3 (tiempo, código 200, availableSeats vuelve a 5)
PASÓ: DELETE events – eliminar el evento creado – 200 | 3 de 3 (tiempo, código 200, message = "Event deleted successfully")
PASÓ: GET events – evento eliminado – 404 | 3 de 3 (tiempo, código 404, mensaje de evento no encontrado)
```

## Resumen (IA)

| Petición | Pruebas que pasaron | Pruebas que fallaron | Observación |
|---|---|---|---|
| POST auth register | 4 | 0 | Usuario creado y token obtenido |
| POST events (válido) | 7 | 0 | Evento 89815 creado con los datos enviados |
| GET events por id | 3 | 0 | |
| GET events búsqueda | 4 | 0 | El evento aparece al buscar por título |
| POST bookings (2 entradas) | 5 | 0 | Reserva 96662; total calculado bien |
| GET events después de reservar | 3 | 0 | Los asientos libres bajan de 5 a 3 |
| POST bookings (sin asientos) | 3 | 0 | Rechaza 4 entradas cuando quedan 3 |
| **PUT events** | 4 | **1** | **Los asientos libres vuelven a 5 aunque hay 2 reservados** |
| POST events negativos (3) | 12 | 0 | Validan title, eventDate y totalSeats |
| DELETE bookings | 3 | 0 | |
| GET events asientos restaurados | 3 | 0 | |
| DELETE events | 3 | 0 | |
| GET events eliminado | 3 | 0 | Responde 404 con el mensaje esperado |

Se ejecutaron 58 pruebas en 15 peticiones: 57 pasaron y 1 falló.
Falló la prueba "La reserva existente se conserva (availableSeats = 3)" en PUT events – cambiar título y precio.
El flujo completo funcionó de punta a punta (crear, verificar, reservar, actualizar y limpiar), y todas las respuestas tardaron menos de 3 segundos.

**PUT events – cambiar título y precio – 200**
- Qué pedimos: actualizar el título y el precio del evento 89815, enviando de nuevo `totalSeats: 5`, con 2 entradas ya reservadas.
- Qué esperábamos: 200 con `availableSeats = 3`, porque la reserva de 2 entradas sigue vigente.
- Qué llegó: 200 con `availableSeats = 5`. El título y el precio sí se actualizaron.
- Posible causa: al actualizar el evento, la API recalcula `availableSeats` igual a `totalSeats` sin descontar las reservas existentes. Es un defecto de lógica de negocio: después del PUT, el evento ofrece 5 asientos libres más 2 vendidos sobre una capacidad de 5, lo que permitiría vender más entradas que asientos (sobreventa).

## Observaciones de la ejecución
- **La prueba "availableSeats vuelve a 5" pasó, pero no confirma que el cálculo sea correcto.** Después del PUT ya había 5 asientos libres; al cancelar la reserva de 2, el valor correcto sería 5 solo si el PUT hubiera respetado la reserva (3 + 2). Que siga en 5 puede deberse a que la API no suma por encima de la capacidad total. El dato confiable para el defecto es el del PUT.
- **Para confirmar la sobreventa** (opcional, en una ejecución aparte): después del PUT, intentar reservar 5 entradas. Si la API lo acepta, se habrían vendido 7 entradas para 5 asientos.
- **Datos de prueba eliminados:** la limpieza borró la reserva y el evento (el GET final respondió 404), así que la ejecución no dejó datos en la API.

## Evidencia

