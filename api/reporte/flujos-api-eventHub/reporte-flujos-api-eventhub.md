# Reporte de ejecución – Flujos API Event Hub
Fecha: 8-dic-2026, 04:25 p. m. (hora de Lima)
API: EventHub · versión del contrato: 1.0.0
Ejecución: Postman Collection Runner · entorno EventHub · 1 iteración · 30,6 s · respuesta promedio 464 ms
Resultado: 54 pruebas, 48 pasaron, 6 fallaron

> La colección no tiene scripts de prueba ("No tests found"). Cada prueba de este reporte compara el código esperado (indicado al final del nombre del caso) con el código real que mostró el Runner. No se verificó el contenido de las respuestas.

## Detalle
```
PASÓ: AUL-P01 | POST auth – login con la cuenta de pruebas | esperado 200, llegó 200
PASÓ: AUM-P01 | GET auth – me con token válido | esperado 200, llegó 200
FALLÓ: AUR-P01 | POST auth – registro válido | esperado 201, llegó 400
PASÓ: AUR-P02 | POST auth – contraseña de 6 caracteres | esperado 201, llegó 201
PASÓ: AUR-P03 | POST auth – contraseña larga | esperado 201, llegó 201
FALLÓ: AUR-N01 | POST auth – email ya registrado | esperado 400, llegó 201
PASÓ: AUR-N02 | POST auth – contraseña de 5 caracteres | esperado 400, llegó 400
PASÓ: AUR-N03 | POST auth – email inválido | esperado 400, llegó 400
PASÓ: AUR-N04 | POST auth – sin password | esperado 400, llegó 400
PASÓ: AUR-N05 | POST auth – cuerpo vacío | esperado 400, llegó 400
PASÓ: HLT-P01 | GET health – sin token | esperado 200, llegó 200
PASÓ: HLT-P02 | GET health – timestamp actual | esperado 200, llegó 200
PASÓ: HLT-N01 | POST health – método no permitido | esperado rechazo 404 o 405, llegó 404
PASÓ: HLT-N02 | GET health – ruta mal escrita | esperado 404, llegó 404
PASÓ: CFG-P01 | GET config – sin token | esperado 200, llegó 200
PASÓ: CFG-P02 | GET config – con token de usuario | esperado 200, llegó 200
PASÓ: CFG-N01 | POST config – método no permitido | esperado rechazo 404 o 405, llegó 404
PASÓ: CFG-N02 | PUT config – intento de cambiar el flag | esperado rechazo 404 o 405, llegó 404
PASÓ: EVL-P01 | GET events – sin filtros | esperado 200, llegó 200
PASÓ: EVL-P02 | GET events – filtro por categoría Conference | esperado 200, llegó 200
PASÓ: EVL-P03 | GET events – filtro por ciudad | esperado 200, llegó 200
PASÓ: EVL-P04 | GET events – página 2 con 5 por página | esperado 200, llegó 200
PASÓ: EVL-P05 | GET events – limit en el máximo 100 | esperado 200, llegó 200
FALLÓ: EVL-N01 | GET events – limit 101 | esperado rechazo, llegó 200
FALLÓ: EVL-N02 | GET events – page 0 | esperado rechazo, llegó 200
FALLÓ: EVL-N03 | GET events – categoría fuera de la lista | esperado rechazo, llegó 200
PASÓ: EVC-P01 | POST events – evento válido | esperado 201, llegó 201
PASÓ: EVG-P01 | GET events – id existente | esperado 200, llegó 200
PASÓ: EVG-P02 | GET events – id coincide con el listado | esperado 200, llegó 200
PASÓ: EVG-N01 | GET events – id inexistente | esperado 404, llegó 404
PASÓ: EVG-N02 | GET events – id 0 | esperado 404, llegó 404
FALLÓ: EVG-N03 | GET events – id con letras | esperado rechazo 400 o 404, llegó 500
PASÓ: EVG-N04 | GET events – id negativo | esperado rechazo 400 o 404, llegó 404
PASÓ: EVG-N05 | GET events – id decimal | esperado rechazo 400 o 404, llegó 404
PASÓ: EVU-P01 | PUT events – actualización completa | esperado 200, llegó 200
PASÓ: EVU-P02 | PUT events – sin campos opcionales | esperado 200, llegó 200
PASÓ: EVU-P03 | PUT events – precio con decimales | esperado 200, llegó 200
PASÓ: EVU-P04 | GET events – GET posterior refleja los cambios | esperado 200, llegó 200
PASÓ: EVU-N01 | PUT events – id inexistente | esperado 404, llegó 404
PASÓ: EVU-N02 | PUT events – sin title | esperado 400, llegó 400
PASÓ: EVU-N03 | PUT events – precio de texto | esperado 400, llegó 400
PASÓ: EVU-N04 | PUT events – fecha con formato inválido | esperado 400, llegó 400
PASÓ: BKC-P01 | POST bookings – reserva válida de 1 entrada | esperado 201, llegó 201
PASÓ: EVG-P03 | GET events – asientos bajan tras una reserva | esperado 200, llegó 200
PASÓ: BKC-P02 | POST bookings – 10 entradas (máximo) | esperado 201, llegó 201
PASÓ: BKC-P03 | POST bookings – nombre de 2 caracteres | esperado 201, llegó 201
PASÓ: BKC-P04 | POST bookings – teléfono de 10 caracteres | esperado 201, llegó 201
PASÓ: BKC-N01 | POST bookings – 11 entradas | esperado 400, llegó 400
PASÓ: BKC-N02 | POST bookings – nombre de 1 carácter | esperado 400, llegó 400
PASÓ: BKC-N03 | POST bookings – email inválido | esperado 400, llegó 400
PASÓ: BKC-N04 | POST bookings – evento inexistente | esperado 404, llegó 404
PASÓ: BKG-P01 | GET bookings – id de reserva creada | esperado 200, llegó 200
PASÓ: BKG-P02 | GET bookings – datos iguales a los enviados | esperado 200, llegó 200
PASÓ: BKG-P03 | GET bookings – reserva de 10 entradas | esperado 200, llegó 200
```

## Resumen (IA)

| Petición (carpeta) | Pruebas que pasaron | Pruebas que fallaron | Observación |
|---|---|---|---|
| Auth (10) | 8 | 2 | Falló el registro válido (AUR-P01), y por eso el email "duplicado" de AUR-N01 se registró como nuevo |
| Health (4) | 4 | 0 | Responde sin token; los métodos no soportados devuelven 404 |
| Config (4) | 4 | 0 | POST y PUT rechazados con 404 |
| Events (24) | 20 | 4 | Los filtros no validan valores fuera de rango ni fuera de la lista; un id con letras provoca error 500 |
| Bookings (12) | 12 | 0 | Todos los códigos coinciden con lo esperado |

Se ejecutaron 54 pruebas: 48 pasaron y 6 fallaron.
Fallaron AUR-P01 y AUR-N01 (registro), EVL-N01, EVL-N02 y EVL-N03 (validación de filtros) y EVG-N03 (id con letras).
El fallo más relevante es EVG-N03: un 500 indica que el servidor no controla la entrada, a diferencia de los otros ids inválidos, que responden 404.

**AUR-P01 | POST auth – registro válido**
- Qué pedimos: registrar un usuario con un email nuevo (`{{nuevoEmail}}`) y la contraseña del entorno.
- Qué esperábamos: 201.
- Qué llegó: 400.
- Posible causa: no se puede saber con lo disponible; hace falta revisar el cuerpo de la respuesta. Llama la atención que AUR-N01 envió el mismo cuerpo poco después y recibió 201.

**AUR-N01 | POST auth – email ya registrado**
- Qué pedimos: registrar otra vez el email de AUR-P01.
- Qué esperábamos: 400 (email duplicado).
- Qué llegó: 201.
- Posible causa: consecuencia de AUR-P01. Como ese registro falló, el email no existía y este registro fue el primero. No indica un defecto por sí solo; hay que repetirlo cuando AUR-P01 responda 201.

**EVL-N01 | GET events – limit 101**
- Qué pedimos: listar eventos con `limit=101`.
- Qué esperábamos: rechazo (el contrato fija el máximo de `limit` en 100, aunque no documenta el código de error).
- Qué llegó: 200, con una respuesta del mismo tamaño que `limit=100` (2,83 KB).
- Posible causa: la API ignora el valor o lo ajusta al máximo sin avisar. Se confirma revisando `pagination.limit` en la respuesta.

**EVL-N02 | GET events – page 0**
- Qué pedimos: listar eventos con `page=0`.
- Qué esperábamos: rechazo (el contrato fija el mínimo de `page` en 1).
- Qué llegó: 200 (2,83 KB, igual que sin filtros).
- Posible causa: la API trata `page=0` como página 1. Se confirma revisando `pagination.page`.

**EVL-N03 | GET events – categoría fuera de la lista**
- Qué pedimos: filtrar por `category=Cooking`, que no está entre las 5 categorías del contrato.
- Qué esperábamos: rechazo.
- Qué llegó: 200 con una respuesta pequeña (485 B).
- Posible causa: el filtro no valida la lista y devuelve una lista vacía. Es una observación de validación, no un error de datos.

**EVG-N03 | GET events – id con letras**
- Qué pedimos: consultar `/events/abc`.
- Qué esperábamos: rechazo controlado (400 o 404), igual que con los ids -1 y 1.5, que respondieron 404.
- Qué llegó: 500 (error interno del servidor).
- Posible causa: el servidor no valida que el id sea numérico antes de consultarlo. Es un defecto: un dato inválido del cliente no debería producir un error del servidor.

## Observaciones de la ejecución
- **El flujo no usó el evento recién creado.** EVC-P01 creó un evento nuevo (201), pero EVG, EVU y BKC consultaron y modificaron el evento **78160**. Lo más probable es que exista una variable `eventId = 78160` en el entorno: en Postman, el entorno tiene prioridad sobre las variables de la colección. Los resultados son válidos para el evento 78160; para la próxima ejecución hay que borrar `eventId` del entorno.
- **Las reservas sí se encadenaron:** BKG-P01 y BKG-P02 consultaron la reserva 96642, y BKG-P03 la 96643, creadas en esta misma ejecución.
- **Hay validaciones que no cubre el Runner:** HLT-P02 (timestamp actual), CFG-N02 (que el flag no cambie), EVG-P03 (que bajen los asientos) y BKG-P02 (datos iguales a los enviados) piden revisar el cuerpo de la respuesta. El Runner solo confirmó el código.

## Evidencia

