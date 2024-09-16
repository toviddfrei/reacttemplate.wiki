#### Funciones personalizadas en React y uso de Map para recorrer datos

Usaremos funciones constructoras con cada tipo de componente de clase con el que trabajemos, en su mayor parte, solo para realizar una configuración básica.

**En React, en los componentes de clase de React y también en los componentes funcionales, tienes la posibilidad de crear tus propias funciones personalizadas.** Esto podría ser cualquier tipo de comportamiento que sea diferente, por ejemplo, del constructor o de los ganchos del ciclo de vida de los que hablaremos más adelante.

**Entonces, eso funciona, pero normalmente no vas a tener ese tipo de datos codificados de forma fija.** El proceso habitual es que vas a tener datos que vienen de una fuente externa, como una API. Vamos a entrar en eso en algunas secciones. **Entonces, vamos a estar extrayendo datos en vivo y luego vamos a tener que hacer un bucle sobre esos datos y luego renderizarlos.**

Por lo tanto, en una aplicación normal del mundo real, es posible que obtengas un elemento, que no obtengas ninguno o que obtengas mil. Realmente depende del tipo de datos con los que estés trabajando. Por lo tanto, **necesitamos poder tener un comportamiento dinámico, y esa es una muy buena manera de comprender y usar una función personalizada.**

**Ahora lo que quiero hacer es recorrer estos datos y, al mismo tiempo, crear una lista de elementos de la cartera. Por lo tanto, hay una forma que es la forma recomendada de hacer eso en React y es usando la función de mapa. Entonces, esa es la función de mapa tal como está.**

Lo llamaré elemento, porque creo que eso describe lo que es, es un elemento de cartera. Y luego, desde allí, pasaremos una función de flecha. Este es el proceso que queremos que se ejecute y luego las llaves. Esa es una sintaxis para crear un mapa. Primero pasas el elemento, así es como lo registramos.

```javascript
PortfolioItems() {
    const data = [ " Quip " , " Eventbrite " , " Ministerio Seguro " ];

    return data.map(item => {

    })
}
```

Tal como hemos comentado el complemento portfolio-item es importado por portfolio-container.

```javascript
import React, { Component } from "react";

import PortfolioItem from "./portfolio-item";

export default class PortfolioContainer extends Component {
    constructor (){
        super();

        console.log('Hola');
    }

    PortfolioItems (){
        const data = ["Hitachi", "Cos", "Sico", "Mrw-Alzira", "Ibañez"];

        return data.map( item => {
            return <PortfolioItem title={item} url={"google.com"}/>
        })
    }

    render() {
        return (
            <div>
                <h2>Portfolio items go here Update...</h2>

                <this.PortfolioItems />
            </div>
        );
    }
}
```

**Y voy a decir this.portfolioItems y como es una función que queremos llamar de inmediato, asegúrate de agregar los paréntesis al final y pulsa Guardar. Y ahora, si vuelves y cambias aquí, puedes ver que todavía tenemos tres elementos. Por lo tanto, se ha repetido cada uno de esos tres.**

**Pero eso es, en pocas palabras, cómo puedes crear una función personalizada, cómo puedes iterar sobre los datos para crear una colección y luego cómo puedes llamarla desde un método de renderizado.**