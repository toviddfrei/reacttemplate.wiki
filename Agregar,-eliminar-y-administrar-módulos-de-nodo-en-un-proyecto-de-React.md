#### Agregar, eliminar y administrar módulos de nodo en un proyecto de React

Comprender cómo funciona, cómo agregarle elementos y cómo eliminarlos.

Abramos nuestro archivo package.json, si nos damos cuenta es **buena práctica colocar los módulos primera letra alfabéticamente.**

Agregemos por orden alfabético el modulo moment : "2.30.1".

**comando NPM install**

**NPM va a hacer ahora es volver atrás y mirar el archivo json del paquete. Comparará la lista de dependencias con la lista en el directorio node_modules y, si encuentra alguna que sea diferente, como la que encontró con moment, la instalará y la agregará al sistema.**

Igualmente, eliminemos los módulos sobrantes del fichero json.

**ejecutar npm install y luego seguirá exactamente el mismo proceso. Irá al archivo json del paquete. Verá toda la lista de dependencias, luego irá a la biblioteca npm y luego instalará todas esas o elminara las sobrantes.**

**Forma adicional de instalar dependencias en una aplicación React**

Escribes **"npm i" y luego "moment", presionas Enter. Lo que esto hará es ir al registro npm y descargará la biblioteca moment y también la instalará directamente en la aplicación y la agregará a nuestro archivo json del paquete.

**Y esta es realmente la forma preferida de agregar dependencias al sistema, por lo que durante el resto de este curso y en el desarrollo diario, esta será la forma estándar de hacerlo.**

**En primer lugar, se debe a que automáticamente incorporará la versión más reciente y actualizada. Como puede ver, incorporó automáticamente esta versión 2.22.2. ¿Se dio cuenta de que también la colocó en la parte derecha de la lista de dependencias de aplicaciones? Observe cómo la ordenó automáticamente y la colocó en orden alfabético. Esto es otra cosa que resulta bastante útil.**
