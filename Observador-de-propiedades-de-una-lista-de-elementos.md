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

La imagen siguiente muestra la aplicación hasta este punto.

![observadorLista01.png](https://github.com/moiseserg/webdev/blob/master/docs/images/pizzas/observadorLista01.png)

* En la parte superior, se muestra la lista de elementos en **Datos.js** renderizados sobre la página, además del componente `Elemento` codificado en el archivo **Elemento.js**.
* En la parte inferior se aprecian algunas llamadas en la consola después de hacer cambios en la entrada de tipo `number`.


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
          <p>{this.props.cantidad}</p>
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


### Enviando parámetros al componente `Elemento`

En el código de **Principal.js** en el método  `push` se enviaron datos de la siguiente forma:

```Javascript
	
<Elemento 
	  precio={valor.precio}
	  cantidad={valor.cantidad}
  />
```

* Como se puede apreciar, para acceder a los valores recibidos como parámetros se usa `this.props.propiedad` desde **Elemento.js** como por ejemplo en `this.props.precio`. Esto se aprecia en el `return` de `Elemento`:

```Javascript
return(
        <div>
          <p>{this.props.cantidad}</p>
          <p>{this.props.precio}</p>
          ...
        </div>
      )
```

Esto permite que `Principal` envíe como parámetro el valor tomado desde iDatos, en este caso cantidad y precio. Estos valores son renderizados usando cada instancia de `Elemento`. 

### Mostrando los valores recibidos como parámetros en el evento onChange del componente input


Si actualizar se cambia para poder mostrar los valores en el evento `onChange`, de la siguiente manera:

```Javascript
actualizar(evento){
    console.log(evento.target.value);
    console.log (this.props.precio);
    console.log (this.props.cantidad);
  }
```

Se observa el siguiente error:

![observador02.png](https://github.com/moiseserg/webdev/blob/master/docs/images/pizzas/observador02-Error.png)

Esto se corrige anclando la función de la siguiente forma:

```Javascript
<input type="number" onChange={this.actualizar.bind(this) } min="0"/>
```


Hasta este punto pueden observarse los valores recibidos como parámetros como consecuencia del evento `onChange`. Pero el valor de cantidad de cada producto aún no ha sido cambiado, para esto se agrega un método a **Datos.js**

```Javascript
	actualizaCantidad(indice, cantidad){
		this.productos.forEach(
			(value, index) => {
				if(indice === index){
					this.productos[ index ].cantidad = cantidad;
					console.log("Nuevo valor en productos.cantidad= " + this.productos[index].cantidad);
				}
            }
		)
	}
```

Ahora se cambia en **Principal.js** el código que hace el render de `Elemento`:

```Javascript

 <Elemento 

  precio={valor.precio}
  cantidad={valor.cantidad}

  indiceElem={indice}

  cambiarCantidad={ (indx, cant)=>{
    iDatos.actualizaCantidad(indx, cant)
  }}

 />
```


y `actualizar` en **Elemento.js** puede cambiarse de la siguiente forma para monitorear el cambio en `cantidad` durante el evento.

```Javascript
  actualizar(evento){
    console.log("Elemento.onChange");
    console.log(evento.target.value);     
    this.props.cambiarCantidad( this.props.indiceElem, evento.target.value);
  }
```

En la siguiente imagen se aprecia la salida en consola, ésta indica que se están ejecutando tanto el evento `onChange` en **Elemento** como el método `actualizaCantidad` en **Datos.js**:

![obs03](https://github.com/moiseserg/webdev/blob/master/docs/images/pizzas/observador03CambiosCantidad.png)


## Creación de un observador  de los cambios en `productos.cantidad`

Se crea el elemento que actua como observador se llamará **Pedidos.js**

```Javascript
import React, { Component } from 'react';
import iDatos from './Datos';
import {observer} from 'mobx-react';

class Pedidos extends Component{

  render(){

    let lista = [];

    iDatos.productos.forEach(
        function(val, indx){
          if(val.cantidad>0){            
            lista.push(
              <tr key={indx} >
                <td>{val.cantidad}</td>
                <td>{val.nombre}</td>
                <td>{val.precio*val.cantidad}</td>
              </tr>
            )
          }
        }

    )

    return(
      <div>
      Pedidos
      <table className="table table-striped">
        <tbody>
          {lista}
        </tbody>
      </table>
      </div>
    )
  }
}


export default observer(Pedidos);
```



El método `return` debe cambiarse en **Principal.js** (no olvidar el `import`)
```Javascript
return(
        <div>
          {lista}

          <Pedidos />

        </div>
      )
```

Se aprecia el comportamiento 

![obs04](https://github.com/moiseserg/webdev/blob/master/docs/images/pizzas/observer04.png)


