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



## Modificando Datos.js para agregar un elemento a la lista de tareas

Se agregará la función `agregarTarea` que insertará un elemento  recibido como parámetro al final del arreglo **tareas**.

```Javascript
     agregarTarea(tarea){
          //console.log(tarea);
          this.tareas.push(tarea);
     }
```

Puede usarse un `console.log` para monitorear que se esté ejecutando la función correctamente.

La clase **Datos** quedaría con el siguiente contenido:

```Javascript
import { extendObservable } from 'mobx';

class Datos{

     agregarTarea(tarea){
          //console.log(tarea);
          this.tareas.push(tarea);
     }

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

## Agregando un evento al `input` que permita agregar elementos a la lista.

Se agrega a la clase **Lista** un método para agregar un elemento a `iDatos.tareas`, pero antes probaremos el evento usando `console.log`.

```Javascript
     agregarItemLista(evento){
          console.log(evento);
          console.log(evento.which);
     }
```


El método return se modifica para que se ejecute cada vez que se presiona una tecla:

```Javascript
     <input onKeyPress={this.agregarItemLista.bind(this)} />
```

Si de monitorea la ejecución, se puede ver algo como:

![salida](https://github.com/moiseserg/webdev/blob/master/docs/images/mobxLista/lista02evento.png)


Se puede usar `evento.which` para saber qué tecla fue presionada, en este caso, es común que al presionar **enter** (valor 13) se borre el contenido para esto podemos mostrarlo en la consola, y enseguida borrarlo:

```Javascript
     agregarItemLista(evento){
          //console.log(evento);
          //console.log(evento.which);
          if(evento.which === 13){
               console.log(evento.target.value);
               evento.target.value="";
          }
     }
```

Para realizar el cambio en  `iDatos.tareas`, se deberá invocar a al método `agregarTarea`, enviándole la cadena contenida en el campo de texto.

```Javascript
     agregarItemLista(evento){
          if(evento.which === 13){
               iDatos.agregarTarea(evento.target.value);
               evento.target.value="";
          }
     }
```


Falta hacer que Lista sea observable, para ello se modifica la última línea:

```Javascript
export default observer(Lista);
```

Recordar que debe importarse `observer` desde `'mobx-react'`
```Javascript
import {observer} from 'mobx-react';
```

El código completo de **Lista.js** se muestra enseguida:

```Javascript
import React, { Component } from 'react';
import iDatos from './Datos';
import {observer} from 'mobx-react';

class Lista extends Component{

     agregarItemLista(evento){
          if(evento.which === 13){
               iDatos.agregarTarea(evento.target.value);
               evento.target.value="";
          }
     }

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
                    <input onKeyPress={this.agregarItemLista.bind(this)} />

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

export default observer(Lista);
```

Ahora puede agregar elementos a la lista de manera dinámica:

![salida](https://github.com/moiseserg/webdev/blob/master/docs/images/mobxLista/lista03conObserver.png)


# Eliminando elementos al hacer click  sobre ellos.

 

Se agrega el método para eliminar un elemento del arreglo **tareas** en **Datos.js**. 
* La función `splice` recibe como parámetros el índice en que se inicia la eliminacíón de elementos y la cantidad de ellos.
[referencia splice](https://www.w3schools.com/jsref/jsref_splice.asp)

```Javascript
	eliminarTarea(indice){
		this.tareas.splice(indice, 1);
	}
```

En **Datos.js**, al insertar elementos a `listaUL`, se agrega el evento que detecte un click.
Para esto se declara una función que invoque a `eliminarTarea` dentro de la instancia de `iDatos`.

```Javascript
listaUL.push(
	<li onClick={function(){iDatos.eliminarTarea(indice)}} 

		key={indice}>
		{valor}
	</li>
	)
```

Con esto, el funcionamiento obtenido es que al hacer click sobre los elementos de la lista, éstos detectan el evento y eliminan el elemento **li**, y  a través del atributo *key* se elimina el elemento (que corresponde con el índice en el arreglo controlado en **tareas**).


