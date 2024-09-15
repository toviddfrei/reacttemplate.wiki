#### Introducción a los componentes de React

Bienvenido a la sección sobre React y los fundamentos de React.

Vamos a comenzar a desarrollar nuestra aplicación de portafolio y vamos a aprender estratégicamente los aspectos básicos a lo largo del camino. Así es como vamos a abordar esta sección.

Para empezar, debido a que **React es lo que se llama una arquitectura impulsada por componentes**, eso significa que creo que **uno de los mejores lugares para comenzar es comprender qué son los componentes**, y eso es por lo que vamos a comenzar en esta guía.

No podemos incluir todo lo relacionado con los componentes en un solo video, eso llevaría horas y horas. Por eso, lo dividiremos en diferentes partes de un componente de React y comenzaremos creando uno nuevo aquí y luego lo llamaremos.

**Recuerda, el comando para eso es npm run start, que ejecutará tu servidor.**

Entonces, vamos a realizar prácticamente todo nuestro trabajo, durante casi todo el resto del curso, en este directorio SRC. Si lo abro, pueden ver que tenemos esta lista de componentes y, dentro de ella, tenemos un archivo llamado app.js.

**Ahora, ya hemos visto esto, pero ahora profundicemos un poco más en qué es un componente React, porque al final del día, todos los componentes que vamos a construir a lo largo de este curso, estarán anidados dentro de este componente de aplicación.**



```javascript

//file name = app.js

import React, { Component } from 'react';
import moment from "moment";

import PortfolioContainer from './portfolio/portfolio-container';

export default class App extends Component {
  render() {
    return (
      <div className='app'>
        <h1>Daniel Miñana Montero React PortFolio</h1>
        <div>{moment().format('MMMM Do YYYY, h:mm:ss a')}</div>
        <PortfolioContainer />
      </div>
    );
  }
}
```

**Primero, necesitas importar React**, y eso es algo, ya sea... y vamos a repasar que hay todo tipo de componentes diferentes, dos principales, pero hay diferentes que puedes usar, y vamos a repasar cuándo vas a querer usar cada tipo, pero sin importar lo que uses, **siempre debes asegurarte de importar React en la parte superior.**

```javascript
import React, { Component } from 'react';
```

**Entonces, lo que estamos haciendo es decir: "Quiero que mires dentro del directorio de módulos del nodo, quiero que tomes React y luego, quiero importar la biblioteca de React y, en este caso, también queremos importar el componente"**.

Las llaves que encierran a Component significan, que son lo que debes hacer cuando seleccionas específicamente una biblioteca que no se ha exportado de forma predeterminada.

```javascript
export default class App extends Component {
```

**Solo debes saber que es algo similar a lo que tenemos aquí, ¿Ves dónde dice "Exportar aplicación de clase predeterminada"?**

Entonces, tenemos esta **class App que extends component**. Esto es Vanilla Javascript, lo que dice es que existe esta biblioteca de componentes que tiene React. Si ingresas al código fuente de React, encontrarás una clase llamada Component, **y lo que estamos haciendo es decir: "Quiero que incluyas todo el comportamiento, los datos, todas esas cosas que tienes dentro de Component, y quiero usarlas, quiero usarlas dentro de esta ClassApp".** Así es como funciona la programación orientada a objetos, estamos extendiendo la funcionalidad de Component para nuestra aplicación específica Component aquí.

```javascript

// file : bootstrap.js

import React from "react";
import ReactDOM from "react-dom";
import { Provider } from "react-redux";
import { createStore, applyMiddleware } from "redux";
import { BrowserRouter } from "react-router-dom";
import App from "./components/app";
import reducers from "./reducers";

const createStoreWithMiddleware = applyMiddleware()(createStore);

import "./style/main.scss";

function main() {
  ReactDOM.render(
    <Provider store={createStoreWithMiddleware(reducers)}>
      <BrowserRouter>
        <App />
      </BrowserRouter>
    </Provider>,
    document.querySelector(".app-wrapper")
  );
}

document.addEventListener("DOMContentLoaded", main);
```

**Lo primero que hay que recordar de nuestro fichero bootstrap.js que es el punto de inicio en la parte de programación, por lo tanto es la pieza clave y donde se importara toda nuestra lógica.**

Bueno, esto significa que hay otro archivo, y de hecho, si quieres verlo, está en nuestro archivo Bootstrap aquí, esto es lo que importa la aplicación. Entonces, ves cómo estamos exportando, estamos diciendo: "Exporta la clase predeterminada de la aplicación aquí". Y luego, dentro de nuestro archivo Bootstrap, estamos diciendo: "Quiero que importes la aplicación".**

**Y observe que no usamos llaves, y la razón es que, siempre que tenga una exportación predeterminada, eso significa que técnicamente puede llamarla como quiera. Simplemente está extrayendo el archivo y está tratando todo el archivo como una biblioteca, y luego puede llamarlo como quiera.**

**Por lo tanto, cada vez que uses estas llaves, sería como decir: "Quiero simplemente exportar ClassApp, no el valor predeterminado". Entonces debes ser muy específico, debes colocar las llaves y debes nombrarlo.**

A veces, notarás que **solo importamos React, otras veces importamos React y Component.**

**La diferencia es cuando queremos usar un componente de clase, en comparación con lo que se llama un componente de presentación o funcional.**

**Volviendo al file app.js**

**Entonces, eso es lo que tenemos, no hay muchos elementos que necesites para tener un componente. Si estás usando un componente de clase, necesitas tener este método de render aquí, y como puedes ver, esta es una función. Entonces, estamos diciendo "render" y luego no estamos pasando ningún argumento, y luego, dentro de render tienes que tener una declaración de retorno, y esta declaración de retorno es lo que devuelve lo que se muestra en la página.**

**Vamos a crear nuestro primer componente**

Crearemos el **file portfolio-container.js** tras crear un directorio portfolio dentro de nuestro directorio components, la organización de la estructura como arquitectura de nuestra aplicación es fundamental.

```javascript

// file : portfolio-container.js

import React, { Component } from "react";

export default class PortfolioContainer extends Component {
    render() {
        return (
            <div>
                <h2>Portfolio items go here...</h2>
            </div>
        );
    }
}
```

Y si haces referencia a la función anterior, lo que hacemos ahora es que necesitamos tener un método de renderizado. Si estás usando un componente basado en clases, siempre necesitarás tener un método de renderizado. Entonces, diré "render" y luego, dentro del renderizado, voy a devolver y pasas "return", normalmente tu proceso le pasará este tipo de paréntesis.

Entonces, voy a decir, regresa aquí, y ahora **podemos poner lo que se verá como código HTML, en realidad es JavaScript. Y hay un nombre específico para eso, se llama JSX, y esa es una de las herramientas que usarás mucho en este curso. Por ahora, puedes pensar en ello como HTML, y vamos a tener una guía completa dedicada a JSX.**

**Entonces, tenemos nuestra aplicación apareciendo. Entonces, lo que podemos hacer es llamar a este Componente, podemos importarlo y luego llamarlo directamente desde nuestro componente de aplicación. Entonces, voy a bajar aquí, y la convención dentro de React, y realmente todo JavaScript es que quieres separar tus importaciones, y entonces, cualquier cosa que se importe desde una biblioteca, o desde React, entonces mantenlas en la parte superior, y luego cualquier otra cosa que se importe desde tu propia aplicación, entonces mantenlas separadas y mantenlas juntas.**

```javascript

// file : app.js

import PortfolioContainer from './portfolio/portfolio-container';
```

**Aquí puedo decir, importar PortfolioContainer desde, y ahora, no puedo decir simplemente portfolio-container, y la razón es que si recuerdas cuando repasamos todos los archivos, dije que cuando estás importando, y estás importando desde un módulo de nodo, ahí es cuando puedes simplemente pasar el nombre del módulo de nodo, pero si estás importando algo que has creado desde tu propio archivo, entonces lo que necesitas hacer es pasar la ruta real para ese archivo.**

**Repasemos rápidamente esos pasos. Primero tenemos que importar React, luego, en este caso, como estamos creando lo que se llama una clase Component, también tenemos que abrir Component, que va entre llaves. Luego, desde allí, creamos, exportamos y definimos una clase. Entonces, le damos el nombre a la clase, que extiende Component, lo que significa que incluye todas las cosas interesantes de React. Así es como nuestra aplicación y todos nuestros componentes tendrán acceso a React.**

**Luego, necesitamos llamar a una declaración de renderizado y luego devolver algo de JSX, que se parece mucho a HTML, y luego, desde allí, llamamos a ese componente desde cualquier otro lugar de la aplicación. Entonces, si tuviera que crear tres de estos, si tuviera que llamar a tres de estos y presionar guardar, ahora puede ver que tenemos tres de estos.**

**Con suerte, esto comienza a darle una pequeña idea de cuán poderosa es la arquitectura basada en componentes, porque en lugar de tener que simplemente escribir HTML en su aplicación y luego crear todos estos archivos diferentes y estas vistas diferentes, lo que puede hacer es encapsular y pensar en su aplicación en pequeños fragmentos, y luego puede reutilizarlos en lo que necesite.**

**Por lo tanto, si desea tener un componente de botón, puede crear un componente que sea tan pequeño como un botón. Si desea un campo de formulario, un componente de imagen, algo similar, puede crearlos y luego reutilizarlos, tal como lo hicimos aquí.**