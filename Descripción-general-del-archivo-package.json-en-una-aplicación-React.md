#### Descripción general del archivo package.json en una aplicación React

Primero, analizaré el **package.json** archivo y luego lo analizaremos **package-lock.json** porque son muy similares, pero es más fácil entender el archivo package-lock después de haber revisado el archivo package.json.

![file package.json](https://github.com/toviddfrei/reacttemplate/blob/main/src/components/react-file-package-json.png)

**Ahora bien, una cosa clave que hay que entender aquí es el uso del tipo de archivo json. Para escribir json correctamente, hay algunas reglas básicas que hay que seguir. No hay muchas, pero las que hay son muy estrictas, así que asegúrate de escribir tu json correctamente.**

**Json significa JavaScript Object Notation**, por lo que se parece mucho a un objeto de JavaScript y tiene pares clave-valor. También puedes tener anidación, como tenemos nuestros scripts aquí.

**Ahora, quiero mostrarte un par de reglas. Una es que debes asegurarte de que tus claves y valores tengan comillas dobles. En la mayoría de los lenguajes de programación, la diferencia entre comillas simples o dobles no importa tanto, pero en JSON sí. Así que asegúrate de usarlas.**

**Luego, asegúrate también de que, si llegas al final de la lista de elementos, como tenemos aquí, no incluyas una coma al final, de lo contrario recibirás un error. Eso es todo lo básico de JSON, así que voy a eliminarlo porque queremos volver a tener un archivo JSON con el formato correcto.**


