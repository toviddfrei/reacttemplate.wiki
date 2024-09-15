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
