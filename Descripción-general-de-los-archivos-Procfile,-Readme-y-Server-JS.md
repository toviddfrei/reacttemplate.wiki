### Descripción general de los archivos Procfile, Readme y Server JS

La forma en que se estructura una aplicación React.

En esta guía, tenemos tres archivos que revisar y los tres son bastante cortos, por lo que podremos revisarlos rápidamente. Si hace clic en **Procfile**, podrá verlo solo como una única línea de código.

Entonces, **lo que hace un archivo procfile es que es una herramienta que vamos a usar cuando implementamos en la web. Declarará el tipo de servidor que queremos ejecutar.**

Queremos ejecutar, como puede ver aquí, un servidor de nodos, y de hecho, incluso está llamando a un archivo server.js, y ese será el tercero que revisaremos. Entonces, es simplemente algo para la implementación, no tendrá que cambiar nada allí.

Ahora bien, el **README.md** archivo es un tipo especial de archivo en cualquier tipo de aplicación, un archivo read me, especialmente cuando termina en .md, que es la abreviatura de markdown. Por lo tanto, si nunca antes ha utilizado Markdown, es un tipo de lenguaje de marcado que le permite escribir código como este.

El último archivo que hemos terminado es este **server.js**. No tendrás que realizar ningún cambio en este archivo. Lo creé específicamente para que funcione en una aplicación React. Esto es lo que se necesitará cuando lo implementemos en producción.**

Entonces, incorpora el servidor Express. Si recuerdas cuando analizamos nuestro package.json y nuestros módulos de nodo, Express era el servidor, era el paquete NPM que usábamos. Entonces, aquí, incorpora ese servidor, declara el puerto en el que se ejecutará en el servidor en vivo, luego inicia una instancia de Express y, desde allí, agregué algunas opciones de configuración.

Entonces dije: "Quería esta aplicación, puedes ver que creé una variable aquí en la que estoy almacenando Express". Dije: "Está bien, quiero que esta aplicación use Express estático", y luego le paso este tipo de nombre largo donde dice dirname, que es la abreviatura de un nombre de directorio y luego dist.

Así que, cada vez que realices una compilación, recuerda lo que dijimos sobre el comando npm run build. Eso es lo que sucederá en producción y, de hecho, tomará todo nuestro código y lo colocará dentro de un directorio dist, y eso es lo que el servidor analizará.

**El servidor no va a mirar directamente el código que vamos a escribir, sino el código que se ha compilado. La razón es que el proceso de compilación, que es donde entra en juego Babble, convierte el código para que funcione correctamente en cualquier navegador.**

Luego, también realiza un proceso llamado minimización, que consiste en revisar nuestro código. Elimina todo el espacio vacío, cualquier código que no se esté utilizando, cualquier cosa similar, para que la aplicación pueda ser lo más rápida y eficaz posible.

Así que no tienes que preocuparte por esto, ya lo tenemos todo bajo control. Pero quiero que tengas una idea de por qué existe el código. Como desarrollador, es un hábito muy importante que debemos adoptar: pensar detenidamente en el código. No te limites a ver un código y darlo por sentado solo porque funciona, quiero que comprendas realmente lo que hace.


