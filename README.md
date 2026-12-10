# Laboratorio TDD: carrito de compras

**Estudiante:** Juan Jose Montano Abonce
**Ficha:** 3292107

Requisitos: Node.js 20 o superior. No se instala ninguna dependencia.

```bash
npm test            # ejecuta las pruebas una vez
npm run test:watch  # vuelve a ejecutarlas cada vez que guardas
```

Sigue la guía del taller: primero la prueba (rojo), luego el código mínimo (verde) y por último la mejora (refactor).

## Resultado de `npm test`

Al terminar las 7 iteraciones (con el refactor de `baseGravable()`):

```
✔ Carrito de compras
ℹ tests 17
ℹ suites 8
ℹ pass 17
ℹ fail 0
```

Resultado final, incluyendo la prueba del reto adicional A:

```
✔ Carrito de compras
ℹ tests 18
ℹ suites 9
ℹ pass 18
ℹ fail 0
```

Cada iteración tiene su commit en rojo y su commit en verde (`git log --oneline`), y en cada paso los números `tests / pass / fail` coincidieron con los de la guía.

## Reto resuelto: A. Resumen de la compra

Se agregó `resumen()`, que devuelve un objeto con `subtotal`, `descuento`, `iva` y `total`. Se hizo con el mismo ciclo:

- **Rojo:** se agregó la prueba de la guía → `tests 18, pass 17, fail 1` (`TypeError: carrito.resumen is not a function`).
- **Verde:** se implementó `resumen()` reutilizando los métodos existentes → `tests 18, pass 18, fail 0`.

## Reflexión

1. **¿En qué momento las pruebas te avisaron de que rompiste algo?**
   No se rompió nada, y las pruebas fueron las que lo confirmaron: en la iteración 2 se reemplazaron los valores fijos por la lógica real, en la 3 se cambió `agregar()` y en el refactor de `baseGravable()` se reorganizaron `iva()` y `total()`. En cada caso las pruebas anteriores siguieron en verde (5/5, 6/6 y 17/17).

2. **¿Cómo cambió tu forma de pensar el problema al escribir la prueba primero?**
   Obligó a decidir primero cómo se usa el carrito (nombres de métodos, valores esperados, texto de los errores) antes de pensar en cómo implementarlo. Ver cada prueba fallar con el motivo esperado (`is not a function`, `Missing expected exception`, `2 !== 1`) confirmó que la prueba sí medía algo.

3. **Si mañana el IVA cambia al 16 %, ¿cuántas líneas tocarías?**
   En el código, una sola: `const IVA = 0.19;`. Al correr `npm test` fallarían las pruebas que tienen los valores del 19 % fijos (las dos de IVA de la iteración 7 y la del resumen); habría que actualizar esos valores esperados y, cuando todo vuelva a verde, sabría que el resto sigue bien.

4. **¿Qué parte te costaría más probar sin TDD?**
   El cálculo encadenado subtotal → descuento → base gravable → IVA → total, con redondeos. Sin pruebas pequeñas por paso, un error (por ejemplo, calcular el IVA antes del descuento) solo se vería en el total final y sería difícil saber en qué paso está.
