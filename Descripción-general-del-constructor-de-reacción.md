#### Descripción general del constructor de reacción

Hablaremos sobre el constructor dentro de un componente de clase.

Entonces, **lo que hace un constructor es brindarte la capacidad de configurar algunos procesos automáticamente.** Por lo tanto, si tienes una cantidad de procesos que deseas ejecutar, como configurar datos o algo similar, entonces tu constructor puede permitirte hacerlo.

**Ahora, veremos otras formas de hacerlo más adelante, cuando comencemos a hablar sobre los ganchos de ciclo de vida. Por lo general, lo que hará el constructor es permitirle establecer un estado inicial para su componente y luego enumerar las funciones personalizadas que desea utilizar.**

Por lo tanto, **solo se puede usar un constructor dentro de un componente de clase, no se puede hacer esto dentro de un componente funcional, esto es algo específico de las clases.** Por lo tanto, **un constructor es una palabra clave incorporada dentro de JavaScript, y específicamente de las clases de JavaScript, por lo que debe asegurarse de no usar constructor como nombre para ninguna de sus otras funciones.**

Ejemplo : file portfolio-container.js

```javascript
import React, { Component } from "react";

import PortfolioItem from "./portfolio-item";

export default class PortfolioContainer extends Component {
    // constructor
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
Pero habrá un pequeño error aquí, así que voy a volver aquí y pueden ver que dice "Error al compilar". Y afortunadamente, nos da prácticamente la solución en el mensaje de error. Dice "SyntaxError:**falta la llamada super() en el constructor".**

```javascript
    constructor (){
        super();

        console.log('Hola');
    }

```