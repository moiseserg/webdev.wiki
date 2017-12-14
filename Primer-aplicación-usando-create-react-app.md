# Creación de la aplicación

Se modificará el archivo **index.js** para que tenga el siguiente contenido:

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

La línea `  <Principal />,` hace el llamado al archivo que se creará a continuación y se importa usando la línea: `import Principal from './Principal'`

## Usando la biblioteca react.

Se carga la clase **Component** para crear la primer aplicación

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


## Creando un segundo componente

Usando la misma idea, se puede crear un segundo componente al que se llamará **Segundo.js**, el código, similar al de **Principal** puede ser:


```Javascript
import React, { Component } from 'react';

class Segundo extends Component{
	render(){
		return(
			<div>
				<h4>Ejecutando desde  componente 
				      <b>Segundo </b></h4>
			</div>
			)
	}
}

export default Segundo;
```

Es importante recalcar que sólo se puede regresar un componente HTML, sin embargo, es común que ese componente sea  `<div>` que a su vez puede contener a otros componentes, de esta forma pueden renderizarse múltiples componentes.


Siendo así, **Segundo** puede invocarse desde **Principal** usando `import Segundo from './Segundo';` y llamando a su renderización desde el código HTML dentro de la etiqueta `<div>`.

```Javascript
import React, { Component } from 'react';
import Segundo from './Segundo';

class Principal extends Component{
	render(){
		return(
			<div>
				<h2>Hola desde componente Principal</h2>
				<h2>usando create-react-app</h2>
				<Segundo/>
			</div>
			)
	}
}

export default Principal;
```

Recordar que **index.js** quedaría de la siguiente manera:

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


![Salida](https://github.com/moiseserg/webdev/blob/master/docs/images/PrincipalSegundo.png)