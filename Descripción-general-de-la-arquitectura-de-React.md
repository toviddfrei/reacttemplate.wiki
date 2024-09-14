#### Descripción general de la arquitectura de reacción

Para comenzar a crear aplicaciones React potentes, **uno de los primeros pasos que debes seguir es comprender la arquitectura general de React.**

**React te permite construir estas potentes interfaces**. Y si vienes de un lenguaje de programación diferente y un tipo diferente de frameworks web como Rails o Django o algún tipo de framework similar, **React es una forma muy diferente y crea una metodología diferente para construir este tipo de sistemas.**

**Analizar exactamente cuál es la arquitectura.**

[Reactjs.org](https://react.dev/) y esta es la página de inicio de React.

**React muchas veces se le llama marco** y la razón es porque React es muy potente y la gente lo usa como marco. Sin embargo, **React también es muy ligero y, como es tan ligero, técnicamente es una biblioteca de Javascript.** Te da la capacidad de crear aplicaciones muy similares a un marco como Angular, Rails o Django. Sin embargo, es tan ligero que técnicamente se le llama biblioteca.

Otra cosa que quiero señalar es que **React se basa en componentes. Eso significa que React organiza las bases de código en función de los componentes**

**Un componente reutilizable**

Se llama un componente de React

Quiero que empieces a desarrollar la mentalidad de que, en lugar de crear páginas web, que es la forma en que tradicionalmente crearías una aplicación, tienes esta serie de archivos HTML y los creas y agregas el contenido que quieres en cada uno de los archivos.

Página HTML individual.

**Es su propio archivo**

Con la forma en que funciona React, de hecho, no tenemos todos estos archivos HTML, y esto puede sorprenderte, pero **solo tenemos un archivo**.

**Todas las aplicaciones React que vamos a crear y todas estas aplicaciones que ves están en un solo archivo HTML. Luego, los datos y todos esos componentes simplemente se deslizan y se usan y se representan en la pantalla cada vez que la aplicación los llama. Y luego, cuando no se necesitan, simplemente se eliminan de la pila y luego aparece lo que el usuario quiera ver.**

Entonces, la forma en que funcionan los componentes aquí es que tenemos un componente que es este formulario, luego tenemos otro componente que es la historia y el contenido en sí y gran parte de esto, si parece un poco vago, no se preocupen, vamos a revisar cada línea de código hasta que tenga sentido. Pero quería darles una vista previa de la arquitectura porque creo que ayudará mucho. Cuanto más nos adentremos en el programa para comprender la metodología, porque si vienen de cualquier otro tipo de experiencia en desarrollo web, esto será muy diferente. **En lugar de crear todas estas diversas páginas web y preocuparnos por eso, ahora vamos a comenzar a ser muy detallados y granulares y simplemente nos vamos a preocupar por los componentes y luego nos vamos a preocupar por cuándo queremos que se muestren en la pantalla. Entonces, en resumen, esa es una descripción general de alto nivel de la arquitectura y también de la estrategia que vamos a tener a medida que construimos aplicaciones React.**
