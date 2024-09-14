#### Analizando el directorio src en una aplicación React

**recorrer el directorio SRC.**

**Lo que esto realmente representa es que toda la lógica de nuestra aplicación se colocará dentro de este directorio.**

**Puedes pensar en todos los demás archivos en la raíz del proyecto, esos son todas las dependencias y elementos de configuración, mientras que la fuente es en realidad nuestro código puro de React y JavaScript que vamos a escribir.**

Los elementos, como las acciones y los reductores, en realidad vamos a tener una sección completa del curso dedicada a ellos.

Comenzando por la **parte superior con las acciones**, si hacen clic en este directorio, verán que **hay un archivo de índice y que está vacío en este momento.**

**Lo que esto hará es brindarnos la capacidad de interactuar con nuestra tienda Redux**. Como dije, tenemos una sección completa dedicada a Redux. Por ahora, solo sepa que **Redux nos brinda la capacidad de almacenar todos nuestros datos en un solo lugar y luego consultarlos y acceder a ellos.**

**Esto proporciona una interfaz muy útil para poder acceder a esos datos. Eso es también lo que son los reductores; las acciones y los reductores están diseñados específicamente para trabajar con Redux, así que los abordaremos más adelante.**

Esto significa que tenemos **la capacidad de crear una aplicación pieza por pieza.**

**Con sistemas como React o View, son sistemas basados ​​en componentes**, lo que significa que juntamos y componemos todos estos componentes y luego eso es lo que nos da la aplicación completa.

Verá que **hacemos cosas como crear un componente solo para una pequeña alerta en una página o un componente que es solo un botón**. Todos tendrán sus propias funciones. **La razón por la que hacemos eso es porque hace que sea mucho más fácil crear un componente, un elemento en la página o una pieza de funcionalidad y luego compartirlo en toda la aplicación.**

Verá que seguiremos ese enfoque con bastante frecuencia y colocaremos esa lógica dentro de este directorio de componentes. Ahora, la plantilla que tiene aquí solo tiene un único componente llamado componente de aplicación. **Este es muy importante para nuestra aplicación porque todos los demás componentes estarán anidados dentro de este componente de aplicación**.

![folder components & app.js](https://github.com/toviddfrei/reacttemplate/blob/main/src/components/react-folder-componets-file-app.png)

El término técnico para esto en React es que este será el **componente principal** de todos los demás componentes que tengamos. El resto serán los **componentes secundarios** de este componente de la aplicación.

Veremos a qué nos referimos cuando decimos **"Aplicación" y "Componente de extensión", qué nos permite hacer y qué es una función de renderizado.**

Por ahora, solo debes saber que estos **son elementos que están integrados en React y que nos permiten representar elementos en la página.**

**Luego tenemos nuestro directorio de estilos.**

El directorio de estilos es donde podremos colocar nuestro Scss y nuestro estilo CSS. Por lo tanto, la apariencia de nuestra aplicación se almacenará dentro de este directorio. Ahora bien, React es increíblemente flexible en lo que respecta a los estilos. Tienes la capacidad de implementar estilos de la manera que lo haremos colocándolos dentro de los archivos CSS.

**archivo bootstrap.js**

**El ecosistema de React y la forma en que se pueden crear aplicaciones React son muy flexibles.**

Técnicamente React ni siquiera se considera un marco de trabajo. **Es más bien una biblioteca de JavaScript que permite implementar la capacidad de crear aplicaciones, representar elementos en la página y administrar el estado de React.**

**Lo que utilizamos con Bootstrap es que este es el punto de partida de la aplicación. Es como el punto de entrada para todo lo que vamos a desarrollar.**

Puedes ver que **importamos React, aquí es donde tenemos nuestras otras importaciones de Redux**, que veremos más adelante. Tenemos nuestra importación de enrutador y también puedes notar que estamos importando nuestro componente de aplicación. **Es el mismo que acabamos de ver y veremos cómo puedes importar archivos directos más adelante un poco más, pero por ahora puedes ver que importamos la aplicación y luego pasamos la ruta a ese archivo de aplicación.**

![file bootstrap.js](https://github.com/toviddfrei/reacttemplate/blob/main/src/components/react-file-bootstrap.png)

Luego, una vez más, otro elemento relacionado con Redux con esos reductores y createStoreWithMiddleware, también algo más relacionado con Redux.

**Hablaremos de lo que representa cada uno de ellos. Pasaremos mucho tiempo con Redux.**

**Aquí podemos importar un archivo y luego crearemos el archivo main.scss, que será el punto de entrada para todos nuestros estilos. En realidad, no alojará ninguno de sus propios estilos, simplemente importará otros archivos de estilo para que podamos administrarlo de esa manera y haga que el código sea mucho más fácil de leer.**

**Ahora, avanzando en la línea, tenemos una función principal. Aquí es donde iniciamos la aplicación React. Decimos que queremos tener React DOM, lo que significa que lo usaremos en el navegador.**

**El motivo por el que usamos la palabra DOM aquí es que, si quisieras crear una aplicación móvil nativa de React, no usarías ReactDOM, sino una biblioteca nativa de React. Por lo tanto, cuando ves la palabra ReactDOM, significa que estamos usando una aplicación o que vamos a crear una aplicación que se mostrará en el navegador, no en un teléfono inteligente.**

**Esa es la razón por la que tienen ese nombre diferente. Eso es todo lo que significa que nos da la capacidad de crear aplicaciones web. Luego, dentro de aquí, estos elementos son los que cubriremos más adelante. Un proveedor relacionado con Redux, BrowserRouter, nos dará la capacidad de crear rutas personalizadas para nuestra aplicación, luego, importamos la aplicación.**

**Ahora bien, la sintaxis,** si nunca la has visto antes, puede parecer un poco extraña. Por eso, **la repasaremos cuando hablemos de JSX**. Nos da la capacidad de escribir código que parece HTML, pero React puede tomarlo, encapsularlo, tratarlo como JavaScript y luego mostrar el contenido en la página.

Una cosa que quiero señalar es que tenemos dos búsquedas de documentos: un selector de consulta de documentos y un addEventListener de documentos.

**En realidad, son solo JavaScript puro, no están relacionados con React en absoluto. Pero lo que hacen es brindarnos un punto donde podemos señalar el archivo HTML que es nuestro punto de entrada y así es como lo deslizamos en toda nuestra aplicación React.**

Entonces, **¿ves dónde dice .app-wrapper?** Todo lo que estamos haciendo aquí es usar un selector JavaScript normal y corriente y te decimos que quieres que busques una clase en la página llamada app wrapper. **Luego, quiero que deslices todo este código React, este código JavaScript, dentro de ese div.**

Entonces, **¿dónde está exactamente este archivo?** Bueno, hay algunas formas de encontrarlo. Podrías simplemente realizar una búsqueda, pero **si vas a static y luego a index.html, podrás ver que tenemos nuestro punto de entrada aquí.**

**Técnicamente, y sé que puede parecer extraño, todas las aplicaciones React que verás tendrán un único punto de entrada, es solo un archivo HTML simple.**

**Puedes ver que tenemos una clase aquí llamada app wrapper. Entonces, la forma en que funciona React es que carga este archivo bootstrap.js, llama a ReactDOM, carga todas esas bibliotecas y luego busca una clase llamada app wrapper, luego adjunta nuestros archivos, adjunta todos nuestros componentes directamente a este archivo HTML.**

**Técnicamente, toda la aplicación está en una sola página.** Sé que puede sonar raro, especialmente porque hay algunas aplicaciones React que son gigantescas. Por ejemplo, Facebook es una aplicación React y tiene un millón de líneas de código. Sin embargo, técnicamente sigue siendo un solo archivo.

**Entonces, siempre que tenga estas llamadas aplicaciones de página única, así es como funcionan, donde dan un punto de entrada y luego deslizan dinámicamente dentro y fuera del código JavaScript tal como lo está haciendo allí, así que eso es lo que hace la selección de consulta.**

**archivo de proveedor**. Es bastante pequeño y no vamos a realizar ningún cambio en él durante el curso. **Proporciona lo que se denomina polyfills y proveedores.**

**Hablaremos bastante sobre Babel, veremos qué hace Babel y el papel que desempeña en las aplicaciones JavaScript. Lo que hace todo el proveedor es cargar un polyfill y eso significa que completa todo lo que falta en el navegador.**

