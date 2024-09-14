![folder react static](https://github.com/toviddfrei/reacttemplate/blob/main/src/components/react-folder-static.png)

**Estamos en el directorio estático.**

Ya hemos visto un poco de esto, porque vimos lo que había dentro del archivo HTML de índice, pero lo repasaremos nuevamente y veremos cada elemento. Entonces, lo primero que verá es este directorio de activos, y tiene un archivo "README" útil aquí. Y el archivo "README" en realidad dice para qué usaría la carpeta de activos. **Aquí es donde puede colocar sus imágenes estáticas u otros tipos de bibliotecas de código.**

grande

Ahora diré que muy rara vez, o nunca, coloco algún tipo de bibliotecas aquí. Coloco algunas imágenes estáticas aquí y luego las invoco desde la aplicación. Entonces, digamos que tienes una foto de perfil o algo que no necesita cambiar, por lo que **este no es el lugar donde harías que un usuario cargue sus archivos. En cambio, este es solo un lugar donde puedes colocar el logotipo de tu empresa o algo así. Esa es la función del directorio de activos.**

El favicon es el pequeño icono que se encuentra en la parte superior de los navegadores web. Ahora, permítanme cambiar a un navegador web y mostrarles uno.

**archivo index.html. Ya hemos hablado un poco sobre esto, pero es una parte fundamental para comprender React. Quiero echarle un vistazo más de cerca. Si has hecho el curso de HTML, ya sabes cómo crear un sitio HTML estático. Podemos crear un documento HTML normal y, en ese documento, tienes cosas como un tipo de documento.**

**Y eso es realmente todo lo que es una aplicación React**. O, debería decir, ese es el punto de entrada para ello, por lo que, **siempre que alguien acceda a tu aplicación, comenzará por ir a este archivo HTML de índice.**

**Ahora no se darán cuenta de eso porque React es tan bueno en poder capturar al usuario que ingresa. Entonces, cuando ingresan, todo lo que técnicamente se les dará es este pequeño div vacío. Y luego, lo que hace React es interceptarlo y luego comienza a deslizar dinámicamente los datos aquí mismo. Y así es como los usuarios pueden ver todo el contenido, así es como pueden acceder a formularios, páginas, cualquier cosa por el estilo.**

![file index.html](https://github.com/toviddfrei/reacttemplate/blob/main/src/components/react-file-index.png)

**Ahora bien, con React**, la forma en que funciona es que técnicamente solo tienes una sola página o un solo documento y luego React hace el trabajo. Y esto también se aplica a otras aplicaciones de JavaScript como Vue o Angular o cualquier otro framework. **Y entonces toman el documento único y luego simplemente aprovechan JavaScript para introducir y extraer cualquiera de los estilos de datos, componentes, cualquier cosa similar. Y eso lo hace bastante bueno porque solo tienes que lidiar con este único archivo html.**

**Este contenido proviene del componente, en realidad está en el archivo HTML de índice.** Lo cambiaré porque es lo que me gustaría tener. También puedes cambiarlo dinámicamente en la aplicación, pero **es bueno tener una etiqueta de título inicial para tu documento, porque es lo primero que verán los usuarios y también es lo que se pasa a lugares como Facebook o Twitter.**

**En resumen**, lo que cubrimos en esta guía es que repasamos los diferentes elementos asociados con la carpeta estática dentro de una aplicación React. **Te permite tener activos, tus faviconos y, lo más importante, todo el punto de entrada para tu aplicación, que es tu archivo index.html.**
