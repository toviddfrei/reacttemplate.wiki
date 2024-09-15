#### Diferencia entre los archivos package.json y package-lock.json en una aplicación React

**En esta guía, ampliaremos nuestro conocimiento, veremos el package-lock.json archivo y veremos cómo se conectan ambos y cómo se usa uno frente al otro.**

**Entonces, puedes ver que nuestro archivo de bloqueo de paquete es mucho más extenso que el normal,**

**¿Qué tiene de diferente el package-lock en comparación con un archivo package.json normal? Bueno, están estructurados exactamente de la misma manera. La diferencia es que package-lock es una lista mucho más completa de todas las dependencias y todos los metadatos asociados con la aplicación.**

**Tenemos la versión exacta que se está utilizando, observa que no tiene el pequeño elemento con tilde delante, porque package-lock es muy explícito.**

Te dice exactamente qué se está usando en tu aplicación. El motivo por el que tenemos la pequeña tilde delante del número de versión en package.json, como puedes ver aquí,

La razón es que en el archivo package.json le estamos informando a la aplicación de que está bien si trabajamos con una versión ligeramente diferente a, digamos, la 4.16.3, y que está perfectamente bien si usamos, digamos, la 4.16.4. Si hay un pequeño parche de seguridad o algo similar, está perfectamente bien, así que lo usaremos.

**Sin embargo, en el archivo de bloqueo de paquete es muy diferente, y por eso hay una correlación uno a uno entre lo que vemos y lo que está listado en el archivo de bloqueo de paquete y lo que está en nuestro NPM o en nuestra lista de módulos de nodo, y por eso esta es una versión que se está usando.**

**Tiene esto accepts library, tiene array-flatten, tiene body-parser. Cada uno de estos es una biblioteca que incorpora y que puede usar, y esa es realmente una de las cosas más importantes que hay que entender sobre cómo funciona el archivo package-lock, es que le dará una visión muy explícita de su conjunto de dependencias y de los metadatos de su aplicación.**

**Ahora, quiero advertirte algo: nunca, nunca, debes cambiar el archivo package-lock. Se genera automáticamente, por lo que cada vez que ejecutamos NPM install o cada vez que decimos NPM install y luego traemos un paquete específico, se actualizará automáticamente.**

**No desea realizar ningún cambio en el archivo package-lock, ya que podría surgir un conflicto cuando intente instalar una nueva biblioteca. Por lo tanto, utilice este archivo únicamente como punto de referencia.**

