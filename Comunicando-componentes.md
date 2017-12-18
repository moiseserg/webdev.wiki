## Instalacion de mobx

Descargar el zip o usar git para descargar 

[link](https://github.com/mobxjs/create-react-app-mobx)


Como superusuario, entrar a la carpeta descomprimida 

```shell
cd create-react-app-mobx-master
```

y ejecutar el instalador de npm

```
npm install 
npm WARN deprecated babel-preset-latest@6.14.0: 
...
...
added 634 packages in 202.687s

```

Enseguida se puede lanzar el proyecto  a ejecución:


```shell 
npm start
```

Al hacerlo, debe aparecer una página con  dos botones que responden al evento de hacer click modificando una etiqueta con la funcionalidad de un contador.

![mobx01](https://github.com/moiseserg/webdev/blob/master/docs/images/reactMobX.png)


El archivo **index.js** renderiza la página que se está viendo:

```Javascript
import React from 'react';
import ReactDOM from 'react-dom';
import Counter from './Counter';
import App from './App';
import './index.css';

ReactDOM.render(
  <App counter={new Counter()} />,
  document.getElementById('root')
);
```


Será modificado el archivo para renderizar un componente que será creado paso a paso. Empezaremos creando una clase que se llamará `Principal` en el archivo **Principal.js**. Con un código como el siguiente:

```Javascript
import React, { Component } from 'react';

class Principal extends Component{
  render(){
    return(
        <h1> Estoy en principal </h1>
      )
  }
}

export default Principal;
```


Para  que el componente pueda  ser observado desde otros componentes/archivos usando **import**, se usa la siguiente línea al final del archivo.


```Javascript
export default Principal;
```


Entonces, se modifica   **index.js**  para poder renderizar Principal con el siguiente código.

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

Que obtiene como salida la página siguiente:

![mobx01](https://github.com/moiseserg/webdev/blob/master/docs/images/mobx/reactMobx01.png)

* Note que no se usa por ahora el código en **App.js**. 
* Es importante que vea que los cambios que son guardados se muestran de manera automática en tiempo real en la aplicación web.



### Creación del un controlador de datos


Se creará un archivo  **Data.js**  que contendrá a la clase `Data`:

```Javascript
import { extendObservable } from 'mobx';

class Data {
	constructor(){
		extendObservable(
			this, 
			{numero: 0}
			);
	}
}

var instanciaData = new Data();
export default instanciaData;
```

En este caso,  `extendObservable`  permite crear una clase que instanciará objetos que pueden ser observados por otros componentes.

* Más detalles de [extendObservable](https://mobx.js.org/refguide/extend-observable.html).
* El constructor indica que el objeto actual contendrá un atributo *numero* cuyo valor inicial es `0`. Este atributo es el que será observado por otros componentes:


```Javascript
extendObservable(
	this, 
	{numero: 0}
	);
```

Así mismo se va a mantener una instancia llamada `instanciaData` de la clase `Data`. Esta será accesible usando `import` desde otros archivos.
```Javascript
var instanciaData = new Data();
export default instanciaData; 
```


Si se desea importar desde Principal, el código se modifica de la siguiente forma:


```Javascript
import React, { Component } from 'react';
import instanciaData from './Data';

class Principal extends Component{
  render(){
    return(
    	<div>
	        <h1> Estoy en principal </h1>
	        <p> Valor: {instanciaData.numero} </p>
        </div>
      )
  }
}
//para poder ser observado el componente desde afuera
export default Principal;
```

Es importante notar que se importa el archivo **Data.js**, cuya información es accesible a través de la instancia llamada `instanciaData`


```Javascript
import instanciaData from './Data';
```

Para renderizar la propiedad `numero` contendida en `instanciaData`, se modifica el método `return` de la siguiente manera:


```Javascript
return(
    	<div>
	        <h1> Estoy en principal </h1>
	        <p> Valor: {instanciaData.numero} </p>
        </div>
      )
```


Se accede al valor usando llaves y el nombre de la variable, punto y el nombre del atributo:  `{instanciaData.numero}`.


Se podrá visualizar la siguiente información en el navegador:

![mobx02](https://github.com/moiseserg/webdev/blob/master/docs/images/mobx/reactMobx01.png)


### Agregando botones para incrementar/decrementar numero

Se crearán dos componentes que renderizaran un botón cada uno. El primer componente renderizará un botón con la leyenda `Incrementar`, el otro con `Decrementar`. 


La clase *Incrementar* se codificará en el archivo **Incrementar.js**:

```Javascript
import React, { Component } from 'react';

class Incrementar extends Component{
	render(){
		return(
			<button>Incrementar </button>
			)
		}
}

export default Incrementar;
```

La clase *Decrementar* se codificará en el archivo **Decrementar.js**:


```Javascript
import React, { Component } from 'react';

class Decrementar extends Component{
	render(){
		return(
			<button>Decrementar </button>
			)
		}
}

export default Decrementar;
```

Para renderizarlos en Principal.js, se importan y se indica lo necesario en el método `render`.


```Javascript
import React, { Component } from 'react';
import instanciaData from './Data';
import Incrementar from './Incrementar';
import Decrementar from './Decrementar';

class Principal extends Component{
  render(){
    return(
    	<div>
	        <h1> Estoy en principal </h1>
	        <p> Valor: {instanciaData.numero} </p>
	        <Incrementar/>
	        <Decrementar/>
        </div>
      )
  }
}

export default Principal;
```

Con esto, se renderiza lo siguiente en la página:
![mobx03](https://github.com/moiseserg/webdev/blob/master/docs/images/mobx/reactMobx03.png)


Enseguida, se añadirá la funcionalidad de *incrementar/decrementar*. 

Se modificará el archivo **Incrementar.js**:

* Primero se modifica el método `return` añadiendo el evento `onClick` de tal forma que reaccione invocando a `sumar1`


```Javascript
<button onClick={
		function(){
			{instanciaData.sumar1()}
		}
	}   
	> Incrementar </button>
```

Para que funcione, deberá importar a `instanciaData`, esto usando:


```Javascript
import instanciaData from './Data';
```

Por lo que el archivo **Incrementar.js** tendrá el siguiente contenido:

```Javascript
import React, { Component } from 'react';
import instanciaData from './Data';

class Incrementar extends Component{

	 
	render(){
		return(
				<button onClick={
					function(){
						{instanciaData.sumar1()}
					}
				}
				>Incrementar </button>
			)
		}
}

export default Incrementar;
```

La función `sumar1` aún no está definida, deberá hacerse en el archivo **Data.js**:

```Javascript
import { extendObservable } from 'mobx';

class Data {
	constructor(){
		extendObservable(
			this, 
			{numero: 0}
			);
	}

	sumar1(){
		this.numero = this.numero+1;
	}
	restar1(){
		this.numero = this.numero-1;
	}
}

var instanciaData = new Data();
export default instanciaData;
```


Así mismo, para la funcionalidad de `restar1`, se agregó el método que es usado para el otro botón. 
Sin embargo, si se prueba, aún no funciona el evento. Para esto, deberá indicar que Principal es el **observador** cambiando la última línea de **Principal.js** de:

```Javascript
export default  Principal;
```

a

```Javascript
export default observer(Principal);
```

Para poder indicar que `Principal` es un **observador**,  deberá agregar al inicio del archivo la siguiente línea.

```Javascript
import { observer } from 'mobx-react'
```


Al hacerlo, deberá tener funcionando correctamente el evento de *incrementar*.

**Como ejercicio, haga los cambios necesarios para dar la funcionalidad al botón de Decrementar**.


![mobx04](https://github.com/moiseserg/webdev/blob/master/docs/images/mobx/reactMobx04.png)

El proyecto terminado puede encontrarlo en [link](https://github.com/moiseserg/webdev/tree/master/docs/mobx/proyecto00)


El objetivo de este ejercicio es mostrar cómo pueden comunicarse componentes usando la biblioteca de **mobx**, en este caso el observador es **Principal** y el elemento observable es **instanciaData**.

Aquí un  [tutorial](https://mobx.js.org/index.html).
