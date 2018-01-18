Se inicia escribiendo un componente **Principal**, que será accedido desde **index.js** con el siguiente código:

```Javascript
import React from 'react';
import ReactDOM from 'react-dom';
import Principal from './Principal';
import './index.css';

ReactDOM.render(
  <Principal/>,
  document.getElementById('root')
);
```

El código de Principal, de inicio sólo renderizará un texto de prueba para asegurarnos que no haya errores.

```
import React, { Component } from 'react';

class Principal extends Component{

  render(){    
    return(
        <div>
           Principal
        </div>
      )
  }
}
export default Principal;
```

Hasta este punto únicamente debe renderizarse el texto <code> Principal </code> en el navegador 

### Renderizado de una lista de productos

Se usará el archivo **Datos.js** de los ejemplos anteriores:

```Javascript

import { extendObservable } from 'mobx';

class Datos{   

  constructor(){
    extendObservable(
      this, 
      {         
        productos:[
          { id: 1,
            categ: 1,
            nombre: 'NUMERO UNO', 
            descripcion: 'Sausage, Pepperoni, ....', 
            imagen: './src/imgs/numero-uno.jpg', 
            precio: 180,
            cantidad: 1
          },
          { id: 2,
            categ: 1,
            nombre: 'PRIMA PEPPERONI', 
            descripcion: 'Extra Pepperoni With Chunky ....', 
            imagen: './src/imgs/pepperoni.jpg', 
            precio: 210,
            cantidad: 0
          },
          { id: 3,
            categ: 1,
            nombre: 'FARMERS MARKET', 
            descripcion: 'Caramelized Onions, Spinach, ...', 
            imagen: './src/imgs/farmers-market.jpg', 
            precio: 190,
            cantidad: 0
          }
        ]
      }
    );
  }
}

var iDatos = new Datos();
export default iDatos;
```

Para renderizar desde *Principal*  de importa **iDatos** 

```Javascript

import React, { Component } from 'react';
import iDatos from './Datos';

class Principal extends Component{

  render(){    
    let lista = [];

    iDatos.productos.forEach(

      function(valor, indice){
        lista.push(
            <div key={valor.id}>
              <div>
                {valor.nombre}  
              </div>
            </div>
          ) 
      }
    )

    return(
        <div>
          {lista}
        </div>
      )
  }
}

export default Principal;
```

Hasta este punto deberá observar la lista de productos renderizados en la página Web.

### Agregando un elemento input para capturar las cantidades de cada producto solicitado.

El siguiente código permite  mostrar un componente de un formulario que permite la captura de un número.

* Cuando se introduce un número el evento <code>onChange</code> invoca al método `actualizar`,  y envía un mensaje en la consola del navegador.

```Javascript
import React, { Component } from 'react';

class Elemento extends Component{

  actualizar(evento){
    console.log(evento.target.value);
  }

  render(){        
    return(
        <div>
          <p>{this.props.precio}</p>
          <input type="number" onChange={this.actualizar} />
        </div>
      )
  }
}

export default Elemento;
```


El archivo debe ser invocado desde **Principal.js** , hay que modificar el archivo agregando en la cabecera el `import` correspondiente y se renderiza en el método `return`


```Javascript
import React, { Component } from 'react';
import logo from './imgs/pizza.png';
import iDatos from './Datos';
import Elemento from './Elemento';

class Principal extends Component{

  render(){    
    let lista = [];

    iDatos.productos.forEach(

      function(valor, indice){
        lista.push(
            <div key={valor.id}>
              <div>
                {valor.nombre}  
                <Elemento 

                  precio={valor.precio}
                  cantidad={valor.cantidad}
                  />
              </div>
            </div>
          ) 
      }
    )

    return(
        <div>
          {lista}

        </div>
      )
  }
}
export default Principal;
```


```Javascript

```


```Javascript

```


```Javascript

```


```Javascript

```


```Javascript

```


```Javascript

```


```Javascript

```
