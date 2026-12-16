# Tarea 10 · Cafetería con patrones

**Autor:** Jesús de la Torre Jiménez · Desarrollo Web en Entorno Cliente (DWEC) · 2.º DAW · Curso 2026-27

En esta carpeta está la aplicación de una cafetería hecha con módulos ES y los patrones Factoría, Decorador, Singleton y Observador organizados como MVC (`index.html` y cuatro módulos en `js/`). Para probarla hay que abrir `index.html` con Live Server (con `file://` el navegador no carga los módulos) y tener abierta la consola del navegador (F12).

## Capturas

### a) Ejercicio 1: los módulos

<img src="capturas/a-modulos.png" alt="La cafetería con mi nombre y la consola con el error de crearBebida" width="600">

Al ejecutar `crearBebida("cafe")` en la consola aparece `Uncaught ReferenceError: crearBebida is not defined`. Aunque la función existe en `bebidas.js` y se importa en `app.js`, los módulos ES tienen su propio ámbito y nada de lo que declaran o importan es global ni se añade a `window`, por lo que la consola no puede acceder a ella.

### b) Ejercicio 2: mi bebida y mi extra

<img src="capturas/b-especial.png" alt="La carta con mi bebida especial y mi extra, y un pedido con ellas" width="600">

La carta muestra la bebida `Especial Jesús` con un precio de 1,50 € (1 € más 0,10 € por cada una de las 5 letras de `Jesús`) y el extra `Canela` (+0,30 €). Al pedir `Especial Jesús con canela`, el precio sumado es de 1,80 €.

### c) Ejercicio 3: el pedido avisa

<img src="capturas/c-firma.png" alt="El pedido después de quitar una bebida, con mi firma y el registro" width="600">

Al quitar `Especial Jesús` con su botón `×`, el pedido llama a `notificar()` y avisa a los cuatro observadores suscritos: `pintarPedido` vuelve a pintar la lista `#lineas` con las 2 bebidas restantes y actualiza `#total` a 3,60 €; `pintarContador` cambia `#contador` a `2 bebidas`; `anotar` añade una nueva línea arriba en `#registro` con la hora y el nuevo estado (`2 bebidas, 3,60 €`); y `firmar` actualiza `#firma` a `Te atiende Jesús · 2 bebidas`.

## Uso de IA

Se ha usado el modelo Gemini Neon para la revisión de unos errores en el código y mejorar el estilo del README.
