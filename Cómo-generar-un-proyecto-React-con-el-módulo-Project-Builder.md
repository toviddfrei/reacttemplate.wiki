#### Cómo generar un proyecto React con el módulo Project Builder

Cuando instalaste NPM y Node, obtuviste todas las herramientas que necesitabas. Sin embargo, para crear una aplicación React completa, hay varias dependencias diferentes y, si recién te estás iniciando en el desarrollo de React, configurar tu propio sistema puede ser un poco complicado porque debes saber exactamente la lista completa de dependencias que necesitas, qué versiones tienen y, luego, cuando se trata de configurar tu sistema para realizar tareas como implementarlo, comienza a complicarse aún más.

**Hay dos comandos diferentes que puedes ejecutar**

```text
npm install devcamp-js-builder -g
```

```text
sudo npm install devcamp-js-builder -g
```

Excepcionalmente, puede ser necesario añadir una -f bandera al final para que funcionara.

```text
sudo npm install devcamp-js-builder -g -f
```
Así que aquí todo lo que tienes que hacer es escribir **js-generate** y luego esto te dará la lista completa de opciones.

Entonces, seleccione el primero, **react-bootstrap**, y luego le pedirá el nombre de su proyecto. **Solo faltan un par de pasos, sudo npm install** y si todas sus dependencias se instalan correctamente, nos aparecera un **nuevo directorio en nuestra aplicación llamado node modules.**

**Y lo que hay dentro de ahí es la lista completa de dependencias. Siempre que lo ejecute npm install, buscará todas las dependencias en el registro de npm y las colocará dentro de este directorio para poder llamarlas cuando lo necesite.**

Y por último tenemos que poner en marcha nuestro servidor con nuestro nuevo proyecto React con el comando **npm start**.




