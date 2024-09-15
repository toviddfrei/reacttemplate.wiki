#### Cómo anular los puertos del servidor en React

Tenemos estos dos archivos aquí, ambos son archivos JavaScript, llamados env.example.js y luego env.js. Y si tienes curiosidad sobre por qué tenemos dos, es porque puede haber ocasiones en las que este archivo env.js tenga información segura, como claves API o algo así, y no quieras compartirla con nadie más.

En ese caso, más adelante, en unas cuantas guías, te mostraré cómo podemos ocultar esto a los demás por razones de seguridad. Y el motivo por el que tienes una versión de ejemplo es porque, digamos que tienes un equipo completo de desarrolladores y quieres darles la posibilidad de saber cómo debería verse su archivo env.js.

Un enfoque muy común es crear uno de muestra, que no contenga todos los elementos seguros, de modo que cuando compartas el archivo con ellos no vean todas tus claves API ni contraseñas ni nada por el estilo, pero sí que sepan exactamente cuál debería ser el nombre y luego puedan reemplazarlo con su propia variable, por eso tenemos dos.

**Ahora veamos exactamente qué son. Ambos son idénticos aquí y no los cambiaremos a medida que avancemos en la guía, así que solo quiero mostrarles lo que representan.**

Tenemos una regla de servidor de desarrollo aquí y decimos que queremos usar un host específico y luego un puerto. Entonces, esto simplemente será algo que usaremos en nuestra máquina local y es un valor de configuración. **Entonces, si quisieras echar un vistazo a lo que hace esto, si abres, dev.config.js verás que tenemos esta variable de entorno.**

Una herramienta útil en Visual Studio code, es Ctrl + F, te muestra todas las coincidencias en los distintos archivos, podemos utilizarla para ver donde están ubicados los distintos elementos.

Aparte de la anotación anterior, y terminando este tema, vemos que los elementos que están reflejados en env.js son procesados por los ficheros de configuración en este caso el dev.config.js, y nos permite modificar el puerto por defecto, modificando el file env.js modificamos el puerto local donde nuestro servidor de desarrollo se ejecutara. 