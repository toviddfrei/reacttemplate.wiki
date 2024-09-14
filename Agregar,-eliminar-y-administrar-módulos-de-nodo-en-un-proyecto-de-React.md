#### Agregar, eliminar y administrar módulos de nodo en un proyecto de React

Comprender cómo funciona, cómo agregarle elementos y cómo eliminarlos.

Abramos nuestro archivo package.json, si nos damos cuenta es **buena práctica colocar los módulos primera letra alfabéticamente.**

Agregemos por orden alfabético el modulo moment : "2.30.1".

**comando NPM install**

**NPM va a hacer ahora es volver atrás y mirar el archivo json del paquete. Comparará la lista de dependencias con la lista en el directorio node_modules y, si encuentra alguna que sea diferente, como la que encontró con moment, la instalará y la agregará al sistema.**

Igualmente, eliminemos los módulos sobrantes del fichero json.

**ejecutar npm install y luego seguirá exactamente el mismo proceso. Irá al archivo json del paquete. Verá toda la lista de dependencias, luego irá a la biblioteca npm y luego instalará todas esas o elminara las sobrantes.**
