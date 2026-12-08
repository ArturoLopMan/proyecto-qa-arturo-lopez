# Reporte de ejecución – Roles (matriz de accesos)
Fecha: 8-dic-2026, 05:16 p. m. (hora de Lima)
API: Toolshop · versión del contrato: 5.0.0
Ejecución: Postman Collection Runner · entorno roles tool · 1 iteración · 5,8 s · respuesta promedio 242 ms
Resultado: 32 pruebas, 25 pasaron, 7 fallaron

> 17 peticiones: 5 endpoints probados con 3 roles (sin token, usuario común y admin) más 2 logins. Cada petición de la matriz tiene 2 pruebas: una línea informativa `MATRIZ` (siempre pasa, registra el código real) y la prueba del código esperado. Todas usan un id inexistente (`idasda`), así que ninguna modificó datos.

## Matriz de roles

Código real recibido (entre paréntesis, el esperado cuando no coincide).

| Petición | Sin token | Usuario común | Admin |
|---|---|---|---|
| GET /invoices/search?q=INV | 401 ✔ | 200 ✔ | 200 ✔ |
| PUT /categories/{id} | **404** (401) ✘ | **404** (403) ✘ | 404 ✔ |
| PUT /invoices/{id}/status | 401 ✔ | **404** (403) ✘ | 404 ✔ |
| PUT /brands/{id} | **404** (401) ✘ | **404** (403) ✘ | 404 ✔ |
| DELETE /favorites/{id} | 401 ✔ | **204** (404) ✘ | **204** (403) ✘ |

## Detalle
```
PASÓ: GET invoices search q=INV – sin token | Código esperado 401 (real: 401)
FALLÓ: PUT categories id inexistente – sin token | Código esperado 401 → expected response to have status code 401 but got 404
PASÓ: PUT invoices id inexistente status – sin token | Código esperado 401 (real: 401)
FALLÓ: PUT brands id inexistente – sin token | Código esperado 401 → expected response to have status code 401 but got 404
PASÓ: DELETE favorites id inexistente – sin token | Código esperado 401 (real: 401)
PASÓ: GET invoices search q=INV – usuario común | Código esperado 200 (real: 200)
FALLÓ: PUT categories id inexistente – usuario común | Código esperado 403 → expected response to have status code 403 but got 404
FALLÓ: PUT invoices id inexistente status – usuario común | Código esperado 403 → expected response to have status code 403 but got 404
FALLÓ: PUT brands id inexistente – usuario común | Código esperado 403 → expected response to have status code 403 but got 404
FALLÓ: DELETE favorites id inexistente – usuario común | Código esperado 404 → expected response to have status code 404 but got 204
PASÓ: GET invoices search q=INV – admin | Código esperado 200 (real: 200)
PASÓ: PUT categories id inexistente – admin | Código esperado 404 (real: 404)
PASÓ: PUT invoices id inexistente status – admin | Código esperado 404 (real: 404)
PASÓ: PUT brands id inexistente – admin | Código esperado 404 (real: 404)
FALLÓ: DELETE favorites id inexistente – admin | Código esperado 403 → expected response to have status code 403 but got 204
PASÓ: POST users login – admin | Login admin → 200
PASÓ: POST users login – usuario común | Login usuario común → 200
PASÓ: (15 líneas MATRIZ, informativas: una por petición de la matriz)
```

## Resumen (IA)

| Petición | Pruebas que pasaron | Pruebas que fallaron | Observación |
|---|---|---|---|
| GET /invoices/search | 6 | 0 | Control correcto: exige sesión y permite buscar a ambos roles |
| PUT /categories/{id} | 4 | 2 | No exige sesión ni rol admin |
| PUT /invoices/{id}/status | 5 | 1 | Exige sesión, pero no rol admin |
| PUT /brands/{id} | 4 | 2 | No exige sesión ni rol admin |
| DELETE /favorites/{id} | 4 | 2 | Responde 204 con un id inexistente y no bloquea al admin |
| Logins (2) | 2 | 0 | Usuario común y admin obtienen token |

Se ejecutaron 32 pruebas: 25 pasaron y 7 fallaron.
Fallaron 2 accesos sin token (PUT categories y PUT brands), 3 accesos de usuario común a operaciones de administración (categories, invoices status y brands) y 2 casos de DELETE favorites (usuario y admin).
Solo GET /invoices/search coincide en los tres roles; los demás endpoints muestran controles de acceso incompletos.

**PUT /categories/{id} y PUT /brands/{id} – sin token**
- Qué pedimos: modificar una categoría y una marca sin enviar token.
- Qué esperábamos: 401 (no autenticado).
- Qué llegó: 404.
- Posible causa: estos endpoints no exigen sesión. El servidor buscó el recurso en lugar de rechazar la petición. El contrato tampoco les declara seguridad. Riesgo: con un id real, cualquiera podría modificar el catálogo sin iniciar sesión.

**PUT /categories/{id}, PUT /invoices/{id}/status y PUT /brands/{id} – usuario común**
- Qué pedimos: que un usuario común modificara una categoría, el estado de una factura y una marca.
- Qué esperábamos: 403 (sin permiso), por ser tareas de administración.
- Qué llegó: 404.
- Posible causa: no se revisa el rol antes de buscar el recurso. En invoices status la sesión sí se exige (sin token dio 401), pero no el rol. Riesgo: con un id real, un usuario común podría hacer cambios de administrador.

**DELETE /favorites/{id} – usuario común**
- Qué pedimos: eliminar un favorito que no existe.
- Qué esperábamos: 404, documentado en el contrato.
- Qué llegó: 204 (eliminado con éxito).
- Posible causa: el servidor no valida que el favorito exista antes de responder. El cliente recibe una confirmación de borrado que no ocurrió.

**DELETE /favorites/{id} – admin**
- Qué pedimos: que el admin eliminara un favorito.
- Qué esperábamos: 403, porque el contrato indica que se requiere el rol de usuario.
- Qué llegó: 204.
- Posible causa: el endpoint solo exige sesión, no el rol de usuario. Puede ser una diferencia entre el contrato y la implementación, más que un riesgo: conviene confirmarlo con el equipo.

## Observaciones de la ejecución
- **Los logins se ejecutaron al final** (peticiones "POST users login – … – 200 Copy"). Las 15 peticiones de la matriz usaron los tokens de una ejecución anterior, que seguían vigentes. Como en Toolshop el token dura 5 minutos, en otra ejecución podrían aparecer 401 falsos. Hay que mover los logins al inicio de la colección y quitar "Copy" del nombre.
- **Un 404 con un id inexistente no prueba que la modificación funcione con un id real.** Prueba que el servidor llega a buscar el recurso sin rechazar antes por sesión o rol. Para confirmar el impacto haría falta un id real en un entorno controlado, no en el entorno público compartido.

## Evidencia

