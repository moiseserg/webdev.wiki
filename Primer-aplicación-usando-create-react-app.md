# Creación de la aplicación

## Usando la biblioteca react.

Se carga la clase component para crear la primer aplicación

```Javascript
import React, { Component } from 'react';
```

Se usa el método render  que regresa código HTML, en este caso el mensaje `<h2>Hola desde componente Principal</h2>`

Este sería el código fuente dentro de la carpeta **src** creada en el proyecto generado por ``create-react-app` el archivo debe llamarse **Principal.js**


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


Una importación del componente **Principal** puede ser modificando el archivo **index.js** creado dentro de la carpeta **src** para que quede de la siguiente manera:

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

Es importante notar que Principal es manejado como una etiqueta HTML desde el método **render**.

![Principal](https://github.com/moiseserg/webdev/blob/master/docs/images/holaPrincipal.png)


Así mismo la importación del archivo anterior se realiza usando la línea:
```Javascript
import Principal from './Principal'
```
Note que se mantiene el nombre **Principal** definido en el *export* y el archivo **Principal.js** se importa únicamente con el texto  `'./Principal'` (sin la extensión js).

