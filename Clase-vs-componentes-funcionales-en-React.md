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

**Pero por ahora, si quieres usar el estado o lo que se denomina ganchos de ciclo de vida, que vamos a analizar en detalle, son dos herramientas muy potentes. Te ayudan a trabajar con eventos y a administrar datos dentro de un componente. Si quieres hacer eso, necesitas usar un componente basado en clases. Si simplemente quieres renderizar algún contenido, entonces un componente funcional es el camino a seguir.**

**Ahora bien, la primera pregunta que probablemente debería hacerse es cuándo utilizar uno u otro. Y el mejor enfoque que se puede adoptar, el enfoque que trato de adoptar, es que si sé que voy a utilizar el estado, es decir, si sé que tendré que tener datos dinámicos en los que pueda obtener datos y actualizarlos en la página o en ese componente específico y necesito poder reaccionar a los cambios y ese tipo de cosas, entonces probablemente necesite utilizar un componente basado en clases.**

**Si utilizo formularios o algo similar, entonces ese componente tiene que ser un componente basado en clases.** Si solo estoy renderizando contenido, entonces un componente funcional funciona perfectamente y por eso elegí este como ejemplo. Es una excelente manera de entender cómo deberían funcionar los dos.

Por otro lado, el elemento de cartera es algo a lo que simplemente le pasaremos datos. No hará nada más que mostrar una imagen, un título, tener un enlace y ese tipo de cosas. Por lo tanto, puedes pensar en tus componentes funcionales casi como componentes tontos, y no lo digo en un sentido negativo. Solo quiero decir que no deberían tener mucha lógica.

Debería ser simplemente algo que tome datos y los muestre en la página, mientras que un componente basado en clases debe tener un poco más de capacidad intelectual. Tendrá que realizar algunas operaciones, tendrá que pensar en los datos que está administrando y ese tipo de cosas.

