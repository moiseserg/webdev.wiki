# Creación de la aplicación

## Biblioteca react.

Se carga la clase component para crear la primer aplicación

```Javascript
import React, { Component } from 'react';
```

Se usa el método render  que regresa código HTML, en este caso el mensaje `<h2>Hola desde componente Principal</h2>`

Este sería el código fuente completo:


```Javascript
import React, { Component } from 'react';

class Principal extends Component{
  render(){
    return(
	<h2>Hola desde componente Principal</h2>
	 )
   }
}

export default Principal;
```

La línea:
```
export default Principal;
```
permite que el componente pueda invocarse desde otros archivos.


Una importación del componente **Principal** puede ser:

```Javascript
import React from 'react';
import ReactDOM from 'react-dom';
import Principal from './Principal'
import './index.css';

ReactDOM.render(
  <Principal />,
  document.getElementById('root')
);
```

