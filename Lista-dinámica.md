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

