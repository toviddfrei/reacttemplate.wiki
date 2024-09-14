#### Descripción general del papel de Webpack en React

**Vamos a revisar se llama webpack carpeta.**

**Webpack es una tecnología que se utiliza para empaquetar y utilizar varias bibliotecas dentro de aplicaciones JavaScript.**

**Webpack no es específico de React, es muy común usarlo con React, sin embargo, si usas, por ejemplo, Vue, Angular o algún otro tipo de framework, no es algo que puedas usar solo con React. Puedes usarlo con todos ellos también y es uno de los conjuntos de herramientas de JavaScript más populares que existen.**

No vamos a trabajar con cada elemento de webpack porque sería muy extenso.

Por ahora, quiero simplemente darles una explicación general de lo que hace WebPack por nosotros y, a partir de ahí, podremos seguir avanzando. Entonces, aquí **dentro, creé cuatro archivos separados** y esto es algo que venía con la plantilla que creé.

**El primero es este common.config.js** y no tenemos que analizar los cuatro. **La única razón por la que son diferentes es que son independientes y tienen funciones distintas según el entorno en el que se encuentren. Esto significa que el conjunto de reglas que la aplicación seguirá para cada entorno es común.**

**El dev solo será la forma en que la aplicación funcione cuando esté funcionando en tu máquina local.**

**El prod, que es la abreviatura de production, serán las reglas que seguirá la aplicación cuando esté en un servidor.**

**El postcss es solo una forma en que puede funcionar con archivos CSS.**

Echemos un vistazo al archivo común y, si lo desea, definitivamente revise los demás, pero **realmente no tiene que comprender cada parte de cómo funcionan porque no tiene nada que ver con React, es solo un conjunto de archivos de configuración y no tendrá que cambiarlos mucho, especialmente en esta aplicación.**

Voy a ver este archivo **common.config.js**. Como puedes ver que termina en .js, puedes saber que es solo un archivo JavaScript normal, eso es todo. **Aquí se incluye una única biblioteca llamada SplitChunksPlugin** y luego tiene un conjunto de exportaciones.

Lo que estamos haciendo aquí es básicamente armar una lista de reglas que queremos que nuestra aplicación siga, porque por muy bueno que sea React, quiere que puedas personalizar muchas de las herramientas.

**Cuando dice module.exports, lo que hace webpack es armar esta lista. Primero dice en el punto de entrada, esto dice que quiero que la lógica de la aplicación comience aquí.**

**La aplicación en sí se iniciará en /src/bootstrap.js. Ese es el mismo archivo de arranque que ya vimos, es el que está dentro de SRC y donde dice bootstrap. Simplemente estamos diciendo con webpack que quiero que la aplicación mire este archivo primero porque será el punto de entrada para toda la lógica de nuestra aplicación.**

**Ahora bien, si recuerdas la última guía donde dije que el punto de entrada a nuestra aplicación estaba en el archivo index.html estático, esas dos cosas en realidad no están en conflicto entre sí. Aquí es donde entra el usuario, el usuario entra en el archivo index.html, pero desde una perspectiva de programación, la aplicación en sí, la lógica se almacena y comienza dentro de ese archivo bootstrap.js. Luego, también hacemos referencia en este caso a un proveedor para incorporar estos polyfills que mencionamos.**

Luego, **la siguiente regla es esta resolución.** Necesitamos dar una lista blanca para los tipos de archivos que queremos que estén dentro de nuestra aplicación. Queremos permitir archivos JavaScript, por lo que decimos que permitiremos archivos .js y luego queremos permitir archivos Sass, que terminan en esta extensión .scss. Así es como vamos a usar nuestros estilos, así que cuando lleguemos a la sección de estilos, así es como los implementaremos. Esto simplemente nos permite usarlos.

Luego, para los módulos, **proporcionamos una lista o indicamos dónde se encuentra el directorio de módulos de nodo o nuestra lista de dependencias** y está en ese directorio de módulos de nodo. Todos estos son bastante estándar para la mayoría de las aplicaciones, por lo que no tendrá que realizar ningún cambio allí.

**Luego, más abajo, tenemos otro conjunto de reglas y estas en realidad se llaman reglas para módulos. Lo que están diciendo es que están haciendo pruebas contra un valor determinado.**

Lo que están haciendo aquí es probar cualquier tipo de archivo que termine en .js y **luego no incluirán sus módulos de nodo y traerán el cargador Babel.**

**Lo que esto significa es que permitirá el uso de JavaScript moderno. Hemos hablado un poco sobre Babel. Hablaremos más sobre ello más adelante, pero todo lo que hace es decir que cuando trabajas con un archivo JavaScript y lo revisas, si encuentras algún tipo de JavaScript de aspecto extraño, JavaScript moderno, entonces queremos que uses Babel, para que se pueda convertir y pueda funcionar como cualquier otro tipo de JavaScript.**

Ahora bien, sé que esto puede resultar muy confuso y no quiero que se atasque en esto; ni siquiera vamos a tocar estos archivos durante el curso. Solo quiero señalarle, más que nada, que cada parte de nuestra aplicación y cómo funciona lo hace por una razón y usted tiene la capacidad de controlarla.

Es posible que no lo necesites, por lo que es posible que nunca necesites, por ejemplo, cambiar la ubicación de tu lista de dependencias porque el directorio de módulos del nodo ya está allí. No tendrás que modificarlo en absoluto, por lo que está perfectamente bien. Pero al menos quiero mostrarte dónde residen toda esta lógica y todos estos elementos de configuración.

Por ejemplo, el siguiente te permite trabajar con imágenes, por lo que tienes... puede decir tipo de JavaScript y automático, pero luego si miras la prueba, puedes ver jpg, png, gif y todos estos tipos de imágenes, entonces, usará un cargador de archivos diferente.

Cuando ves Babel Loader y luego File Loader, lo que está haciendo es una biblioteca real. Puedes ir y comprobarlo, está en el directorio de módulos de node. Esto simplemente le da a nuestra aplicación la capacidad de leer y trabajar con diferentes tipos de archivos, como imágenes o archivos JavaScript y luego tenemos uno para trabajar con MP4 o películas web si necesitas incluir algún medio de video o algo similar.

Luego, si nos desplazamos hacia abajo, hasta el final, tenemos esta clave de complementos aquí y aquí es donde simplemente se fragmentará la aplicación y se usará ese complemento. **Todo lo que eso significa es que webpack, debido a su forma de funcionar, intenta hacer que su aplicación sea muy buena desde una perspectiva de rendimiento.**

**Lo que intenta hacer es dividir la aplicación en fragmentos o piezas y luego cargarlas cuando sea necesario. En lugar de cargar cada parte de la aplicación completa cuando un usuario accede a la página de inicio, solo carga lo que es absolutamente necesario y es muy inteligente al hacerlo.**

**En resumen, el elemento clave que se debe extraer de esta guía y de webpack en general es que webpack le brinda la posibilidad de trabajar con dependencias, establecer reglas sobre cómo se ejecutará su aplicación y es realmente un conjunto de opciones de configuración que puede usar.**




