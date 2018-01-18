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