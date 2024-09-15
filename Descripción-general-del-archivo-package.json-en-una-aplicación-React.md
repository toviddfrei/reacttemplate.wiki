#### Descripción general del archivo package.json en una aplicación React

Primero, analizaré el **package.json** archivo y luego lo analizaremos **package-lock.json** porque son muy similares, pero es más fácil entender el archivo package-lock después de haber revisado el archivo package.json.

![file package.json](https://github.com/toviddfrei/reacttemplate/blob/main/src/components/react-file-package-json.png)

**Ahora bien, una cosa clave que hay que entender aquí es el uso del tipo de archivo json. Para escribir json correctamente, hay algunas reglas básicas que hay que seguir. No hay muchas, pero las que hay son muy estrictas, así que asegúrate de escribir tu json correctamente.**

**Json significa JavaScript Object Notation**, por lo que se parece mucho a un objeto de JavaScript y tiene pares clave-valor. También puedes tener anidación, como tenemos nuestros scripts aquí.

**Ahora, quiero mostrarte un par de reglas. Una es que debes asegurarte de que tus claves y valores tengan comillas dobles. En la mayoría de los lenguajes de programación, la diferencia entre comillas simples o dobles no importa tanto, pero en JSON sí. Así que asegúrate de usarlas.**

**Luego, asegúrate también de que, si llegas al final de la lista de elementos, como tenemos aquí, no incluyas una coma al final, de lo contrario recibirás un error. Eso es todo lo básico de JSON, así que voy a eliminarlo porque queremos volver a tener un archivo JSON con el formato correcto.**

**Ahora veamos los scripts**. Esto es bastante interesante, es algo que tenemos disponible a través de Node. Entonces, lo que puedes hacer es configurar algunos procesos automatizados. Aquí, estos son los que agregué a la plantilla para que no tuvieras que hacerlo, pero son cosas posteriores a la instalación.

Entonces, puedes ejecutar un comando, y esto es lo que hago, tengo el cp comando, que es un comando especial que copia, es la abreviatura de copiar. Así es como logramos copiar el archivo js de ejemplo en un archivo env.js, y eso se ejecutó justo después de que se produjo el proceso de instalación, por lo que ese archivo en realidad se creó de manera dinámica.

Siempre que ejecutamos npm run start, este es en realidad el comando que estamos dando. Como puede ver, dice "npm run start", que inicia el servidor web. Tenemos el servidor configurado llamado Webpack dev server y luego tiene algunas opciones.

Entonces, pasamos las opciones de configuración de config, webpack/dev, que se encuentra en el archivo webpack que revisamos, luego configuramos watch. De esa manera, cada vez que realizamos un cambio en uno de los archivos de nuestra aplicación, se actualiza automáticamente; esa es una opción para el servidor de desarrollo de webpack. Entonces, si lo desea, puede crear sus propios comandos personalizados, lo cual es bastante bueno.**

Entonces, si llego al final y le doy a "prod", no se preocupen, seguiremos con el resto, pero para que puedan ver cómo funciona esto, si llego aquí y podemos crear lo que queramos, podría crear un comando que diga "Hey", y luego haré que se ejecute echo, que es el comando de terminal para si quieren que la terminal simplemente repita algo.

**Esto es bastante interesante. Nos da la posibilidad de tener un gran control para incorporar la automatización a nuestro programa. Por lo tanto, no hay una gran necesidad de hacer eso para esta aplicación que vamos a crear, pero a medida que avancemos hacia aplicaciones más avanzadas, es posible que haya procesos que deseemos ejecutar y que podamos hacerlo directamente en ese archivo.**

Una de las más comunes que utilizo y que veo que utilizan otros es una forma de solucionar problemas de estilo. Por ejemplo, si no estás seguro de haber utilizado la sangría correcta o quieres asegurarte de que estás siguiendo ciertas reglas de estilo, puedes ejecutar un comando que recorra todos tus archivos y solucione cualquier problema de estilo.Una de las más comunes que utilizo y que veo que utilizan otros es una forma de solucionar problemas de estilo. Por ejemplo, si no estás seguro de haber utilizado la sangría correcta o quieres asegurarte de que estás siguiendo ciertas reglas de estilo, puedes ejecutar un comando que recorra todos tus archivos y solucione cualquier problema de estilo.

La creación de ese tipo de comandos personalizados es muy popular, por lo que es un caso de uso común. Voy a deshacerme de esta línea aquí y ahora veamos estos otros comandos. Hablamos de start, ahora lo que hace build si escribiera npm run build, esto tomaría nuestra aplicación y la compilaría para producción. Entonces, lo que eso significa es que tenemos nuestra versión local de nuestra aplicación y tiene ciertas reglas que sigue.

Pero en producción, quieres que siga reglas diferentes. Por lo tanto, quieres que tu aplicación de producción funcione tan rápido como sea humanamente posible, lo que significa que vas a implementar el almacenamiento en caché, vas a tener un conjunto diferente de correcciones de errores. Vas a tener todo tipo de cosas diferentes que quieres que sucedan cuando los usuarios usen tu aplicación en comparación con si solo la usas en tu máquina local.

Entonces, lo que hace Build es ejecutar un conjunto completo de procesos. Puedes ver aquí mismo que lo llama, lo cross-env que simplemente dice: "Quiero que configures el entorno en producción, luego llamaré a webpack y luego buscaré todos nuestros elementos de configuración de producción y luego crearé una aplicación de nivel de producción".

**Ahora bien, esto es algo que no haremos hasta un poco más adelante en el curso. Pero el proceso de implementación que vamos a utilizar para poner esta aplicación en línea en la web, en realidad ejecutará este comando por nosotros. Por lo tanto, debe estar allí, pero nunca tendremos que ejecutarlo localmente en nuestra propia máquina.**

De hecho, es una introducción perfecta al siguiente comando. **Heroku-postbuild. Lo que hace esto es que Heroku será el motor de aplicaciones que usaremos para implementar en la web. Por lo tanto, si estuvieras en el navegador y te interesa saber qué es Heroku, si fueras a Heroku.com, se abriría la aplicación y me mostraría todas mis aplicaciones.**

**Las palabras clave** son cosas de las que no tienes que preocuparte en absoluto. Son más bien para dar una idea a los demás de qué está compuesta esta aplicación. Es6, es7, son solo versiones de JavaScript y Webpack y ese tipo de cosas. Podría deshacerme de todo esto aquí mismo y seguiría funcionando.

**Lo mantendré ahí porque es bueno para la optimización de motores de búsqueda y si alguna vez quieres buscar en tu propia lista de proyectos, es bueno tener esas palabras clave allí.**

**Autor, cambiemos esto por el nombre que tenga. En cuanto a la licencia, la mantendré como MIT y le recomendaría que probablemente haga lo mismo para este proyecto también.** 

**Página de inicio,** no tienes que preocuparte por esto. Esto es simplemente algo que puedes hacer si quieres dirigir a las personas a tu propia página de inicio personal o algo similar. Luego tenemos nuestras dependencias, de las que ya hemos hablado. Por lo tanto, esto está directamente relacionado con lo que comentamos cuando hablamos de nuestros módulos de nodos.

**Las dependencias son lo que tu aplicación necesita para ejecutarse en cualquier entorno. Las dependencias de desarrollo son las bibliotecas y el código que necesitas para que tu sistema funcione localmente. Como puedes ver, la mayoría de nuestras dependencias se encuentran en nuestra lista de dependencias habitual.**

**La única razón por la que puede ser bueno separarlos es porque si enumeras todas tus dependencias dentro de la lista principal, eso significa que tendrás código en tu servidor de producción que no es necesario. Por lo tanto, es una buena práctica incluir solo los elementos que el servidor va a necesitar.**
