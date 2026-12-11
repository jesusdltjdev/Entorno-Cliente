# Tarea 9 · Laboratorio de eventos

**Autor:** Jesús Enrique de la Torre Jiménez · Desarrollo Web en Entorno Cliente (DWEC) · 2.º DAW · Curso 2026-27

En este repositorio tenemos el archivo index.html con la página principal y app.js con los scripts. Abrir la carpeta en VS Code, pulsar **Go Live** y probarla con la consola abierta (F12).

## Capturas

### a) La página recién cargada

<img src="capturas/a-pagina.png" alt="La página recién cargada con mi nombre en la navbar" width="600">

Se ve el nombre, las seis cards y el ejercicio 6 sin preferencias guardadas.

### b) Ejercicios 1 y 2: formas de enganchar un evento y teclado

<img src="capturas/b-ej1-ej2.png" alt="El registro de los cuatro botones y las teclas pulsadas" width="600">

Ambos tienen dos manejadores por boton, la diferencia reside en que el último manejador de ".onclick" reescribe los demás. Mientras que "addEventListener", permite que múltiples manejadores escuchen un solo objeto.

e.key produce la tecla con el layout del sistema operativo con los modificadores activos. e.code, indica la posición física de la tecla según el layout US QWERTY. Por ejemplo al introducir una Ñ, e.key muestra Ñ y e.code la tecla en la misma posición en el layout US QWERTY "semicolon". 

e.preventDefault() impide que el carácter no numérico se escriba en el campo de texto. 

### c) Ejercicios 3 y 4: captura, burbujeo y delegación

<img src="capturas/c-ej3-ej4.png" alt="El orden de los manejadores al pulsar en interior y la lista de ideas" width="600">

1. captura en exterior: el evento entra por la caja más externa.
2. captura en medio: sigue bajando.
3. captura en interior: llega a la caja donde se hizo clic.
4. burbujeo en interior: empieza a subir.
5. burbujeo en medio: stopPropagation() corta la subida, así que exterior no recibe el burbujeo y no sale una sexta línea.

Target es el elemento donde se hizo clic. Es fijo durante todo el recorrido y aquí siempre es interior.
currentTarget es el elemento cuyo manejador se está ejecutando en ese momento. Cambia en cada paso: exterior, medio, interior.

Las ideas nuevas no tienen manejador propio. El único manejador está en #ideas (la lista). Cuando pulsas una idea, el clic sube hasta esa lista y allí se ejecuta el manejador, que usa e.target para saber qué idea se pulsó. Como el manejador está en el padre y no en cada <li>, las ideas añadidas después también funcionan.

### d) Ejercicio 5: expresiones regulares

<img src="capturas/d-ej5-regex.png" alt="Los cinco campos comprobados y el texto con los teléfonos ocultos" width="600">

Correctos (verde): DNI 12345678Z, teléfono 612888888 y correo nombre@dominio.es.
Incorrectos (rojo):
Código postal 1234567Z: tiene 7 caracteres y una letra. La regla pide exactamente 5 cifras.
Matrícula 1234 ÑÑ: la Ñ no está en la lista de consonantes permitidas, así que falla.
Texto: se ocultan 3 teléfonos (612345678, 958123456 y 711222333), y el aviso dice «Teléfonos ocultados: 3».

### e) Ejercicio 6: preferencias en cookies

<img src="capturas/e-ej6-cookies.png" alt="La página en tema oscuro con el saludo leído de las cookies" width="600">

Se guarda document.cookie: nombre=Jesus%20de%20la%20Torre; tema=oscuro

max-age: duración en segundos. path=/: válida en todo el sitio. SameSite=Lax: no se envía desde otros sitios. Se borra con max-age=0.

## Reflexión

El burbujeo hace que el clic suba hasta un padre, y con la delegación un solo manejador atiende a todos los hijos, también a los nuevos. La regex solo mira el formato, no si el dato existe, y el usuario puede saltarse el JavaScript. En una cookie guardaría preferencias como el nombre o el tema. Nunca guardaría contraseñas, DNI ni datos bancarios.

## Uso de IA

Se ha usado claude Haiku 5.5 para revisar el código y la redacción del archivo README.md