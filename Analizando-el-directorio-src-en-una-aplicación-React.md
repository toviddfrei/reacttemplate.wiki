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