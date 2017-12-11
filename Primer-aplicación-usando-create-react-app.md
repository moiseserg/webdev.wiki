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