# Creación del objeto para desplegar la lista



## Se crea un componente heredado de `Component` para renderizar la lista

Se hereda de `Component` una clase que servirá para mostrar la lista:

```Javascript

import React, { Component } from 'react';

class Lista extends Component{
   render(){
      return(
         <div>
            <h3> Lista </h3>
         </div>
         )
   }
}
export default Lista;
```

Recordar:
* Aplicar la herencia desde `Component`.
* Renderizar en este caso un texto que sirva de título.
* Exportar la clase para poderla usar desde otros componentes.


## Cambiar `index.js` para desplegar **Lista**

```Javascript
import React from 'react';
import ReactDOM from 'react-dom';
import Lista from './Lista';
import './index.css';

ReactDOM.render(
  <Lista/>,
  document.getElementById('root')
);

```

Después de probar, debería apreciarse una página como la siguiente:


![salida](https://github.com/moiseserg/webdev/blob/master/docs/images/mobxLista/lista00.png)

## Crear una instancia con datos que sea observable 

Se crea el archivo **Datos.js**  que permita definir una clase con atributos que serán observables:

```Javascript
import { extendObservable } from 'mobx';

class Datos{
  constructor(){
    extendObservable(
      this, 
      {
        tareas: 
        ["Importar archivos",
         "Crear clase",
         "Exportar la clase"
        ]
      }
    );
  }
}

var iDatos = new Datos();
export default iDatos;
```

* El atributo **tareas** será el elemento *observable* que contendrá un arreglo de cadenas que será renderizado como una lista usando las etiquetas de HTML **ul,li**.
* Se crea una instancia de la clase que en este caso se llamará **iDatos**, no olvidar exportar la instancia de **iDatos**, para que sea visible desde otros objetos.


### Modificando la clase Lista para renderizar el objeto iDatos.

Se modificará el método `return` del archivo **Lista.js** para que renderize una lista **ul**, temporalmente se enviará un mensaje de prueba:


```Javascript
  return(  <div>
        <h3> Lista </h3>
        <hr/>
        <input/>

        <div>
          <div>
            <ul>
              <li>datos aqui </li>
            </ul>
          </div>        
        </div>
      </div>
      )
```


Enseguida debe recorrerse la lista almacenada en **iDatos**, para esto debe importarse en la cabecera del archivo:

```Javascript
import iDatos from './Datos'
```

Antes de iniciar el metodo `return` al inicio del método `render` se crea una variable (**listaDiv**) que almacenará los datos a mostrar usando  con estructura de etiquetas **li** usando una pila.

Se accesa a `iDatos.tareas` recorriéndolo con el método `forEach`, al procesar cada elemento de **tareas** se insertará en la pila almacenada en **listaDiv**.


```Javascript
render(){
    let listaUL = [];
    iDatos.tareas.forEach(
      function(valor, indice) {
        listaUL.push(
          <li key={indice}>
            {valor}
          </li>
          )
      }
    );
    return(...)
}    
```


El recorrido de los elementos en **tareas** también puede hacerse con una función flecha:

```Javascript
  iDatos.tareas.forEach(
    (valor, indice) => (
      listaUL.push(
        <li key={indice}>
          {valor}
        </li>
        )
    )
  );
```

Finalmente, para renderizar la variable **listaUL**  se cambia el contenido de  la etiqueta **ul** en el método `return`


```Javascript
  <ul>
    {listaUL}
  </ul>
```


Quedando el archivo con el siguiente contenido:

```Javascript
import React, { Component } from 'react';
import iDatos from './Datos'

class Lista extends Component{
  render(){
    let listaUL = [];
    iDatos.tareas.forEach(
      function(valor, indice) {
        listaUL.push(
          <li key={indice}>
            {valor}
          </li>
          )
      }
    );
    return(
      <div>
        <h3> Lista </h3>
        <hr/>
        <input/>
        <div>
          <div>
            <ul>
              {listaUL}
            </ul>
          </div>        
        </div>
      </div>
      )
  }
}
export default Lista;
```

La página deberá desplegar algo como lo siguiente:

![salida](https://github.com/moiseserg/webdev/blob/master/docs/images/mobxLista/lista01.png)


