#### Clase vs componentes funcionales en React

En esta guía vamos a hablar sobre el otro componente principal, que tiene dos nombres que escucharás con bastante frecuencia. Uno es un **functional componcente y el otro es un presentational componente**. Si escuchas cualquiera de esas dos palabras, debes saber que significan exactamente lo mismo.

Ahora veamos **cómo crear un componente funcional y lo llamaremos desde nuestro contenedor de cartera.** 

Ahora, vamos a crear un componente funcional. Vamos a abrirlo dentro de nuestro directorio de cartera y vamos a **crear un nuevo archivo y lo llamaremos portfolio-item.js.**

Ahora que tenemos eso, **comencemos a escribir este código**. Esto será muy diferente a crear un componente basado en una clase. Será mucho menos código. **Comenzará incluso desde el principio. Cuando diga "importar", simplemente importaré React, no importaré un componente.**

**Ahora, estamos importando React porque lo que React va a hacer es reconocer que hay una función aquí que estamos usando y va a decir, bien, quieren usar un componente funcional. Así que todavía vamos a obtener un poco de funcionalidad de React pero no tenemos que crear y extender clases ni hacer nada por el estilo.**

**Ahora, dentro de aquí, ya no tengo que tener una declaración de renderizado. Ahora puedo simplemente decir "return" y voy a poner un div aquí y diré simplemente "cartera de artículos". Y luego cerraré este div y vamos a prepararlo porque eventualmente lo vamos a poner en su propio encabezado y demás, así que diremos "etiqueta H3" y presionaremos "guardar".**

```javascript

// file : portfolio-item.js

import React from "react";

export default function() {
    return (
        <div>
            <h3>Portfolio Item</h3>
        </div>
    );
}
```

Bien, ahora lo que podemos hacer es importar este elemento de la cartera dentro de nuestro contenedor. Diré "importar" y quiero llamar a este elemento de la cartera desde y, como estamos en el mismo directorio, podemos decir "punto", lo que significa que quiero que comiences en este directorio/elemento de la cartera y presiones "guardar".

Ahora, dentro de aquí, ahora podemos llamar a esto, así que diré elemento de cartera, asegúrese de cerrar con una barra invertida y un signo mayor que, presione guardar, y ahora si regresa aquí puede ver que tiene nuestro elemento de cartera.

```javascript

// file : portfolio-container.js

import PortfolioItem from "./portfolio-item";
```

**Un componente funcional tiene mucha menos funcionalidad.** Por lo tanto, habrá todo tipo de cosas diferentes que un componente basado en clases puede hacer que uno funcional no puede. Por lo tanto, puedo agregar algunos comentarios aquí, pero no vamos a entrar en detalles todavía porque habrá guías completas dedicadas a ellos. Pero por ahora, **con la forma en que funciona React, si desea utilizar el estado, entonces necesita utilizar un componente basado en clases. Un estado actualmente no funcionará dentro de un componente funcional.**
