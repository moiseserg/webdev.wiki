Se desea inicialmente crear el siguiente encabezado para la página. Las siguientes imágenes muestran el encabezado de la página usando bootstrap en mozilla y chrome.


![pizzeria heder](https://github.com/moiseserg/webdev/blob/master/docs/images/pizzas/pizza01moz.png)

![pizzeria heder](https://github.com/moiseserg/webdev/blob/master/docs/images/pizzas/pizza01chrome.png)

### Archivo index.js

El archivo que realiza el renderizado de todo el proyecto. 


```Javascript
import React from 'react';
import ReactDOM from 'react-dom';
import 'bootstrap/dist/css/bootstrap.css';
import 'bootstrap/dist/css/bootstrap-theme.css';
import './css/font-awesome.css' 

import Principal from './Principal';
import './index.css';


ReactDOM.render(
  <Principal/>,
  document.getElementById('root')
);
```


Notar los siguientes elementos:
* Importación de las bibliotecas de bootstrap:
```Javascript
import 'bootstrap/dist/css/bootstrap.css';
import 'bootstrap/dist/css/bootstrap-theme.css';
```
* Importación de *awesome fonts* (si se desea usar [bootstrap 4](https://getbootstrap.com/docs/4.0/getting-started/introduction/), recordar que los ejemplos están hechos sobre [bootstrap 3](https://getbootstrap.com/docs/3.3/components/), para la versión 3 se usarían glyphicons). De hacer lo anterior, se tendrían que importar los elementos de bootstrap desde el **index.html**.

```Javascript
import './css/font-awesome.css' 
```
 Para agregar *font-awesome* se puede agregar una carpeta css, y dentro el archivo de las hojas de estilo. También dentro de src se agregaría la carpeta fonts que contiene las fuentes incluidas, esto porque la hoja de estilo ya tiene las rutas de referencia a los archivos  usando esta estructura.

 ![Estructura archivos](https://github.com/moiseserg/webdev/blob/master/docs/images/pizzas/estructuraArchivos.png)


* Se importa `Principal` 


```Javascript
import Principal from './Principal';
```

y se renderiza:

```Javascript
ReactDOM.render(
  <Principal/>,
  document.getElementById('root')
);
```

### Código de Principal.js

Hasta este punto no se ha creado **Principal.js**, este archivo generará el contenido usando componentes de *bootstrap*.


```Javascript
import React, { Component } from 'react';
import logo from './imgs/pizza.png';

class Principal extends Component{
  render(){    
    return(
      <div className="container">
         <div className="row page-header">         
            <div className="col-xs-4 col-md-2 col-lg-2">         
              <img src={logo} alt="Logo pizzas" className="img-responsive" /> 
            </div>
            <div className="col-xs-6 col-md-6  col-lg-6">         
              <h3 className="titulo"> Pizza Pizza!!   </h3>
            </div>
         </div> 
       </div>
      )
  }
}
export default Principal;
```

* Se usa una  estructura de grids definida en *bootstrap*,  que indica que se debe tener un elemento de la clase  `container`, que debe contener otro de la clase `row` y los elementos divididos que indiquen como se renderizan a 12 columnas en diferentes tamaños de pantallas (ver [link](https://getbootstrap.com/docs/3.3/css/#grid) para más detalles):

```Javascript
    return(
      <div className="container">
         <div className="row page-header">         
            <div className="col-xs-4 col-md-2 col-lg-2">         
              ...
            </div>
            <div className="col-xs-6 col-md-6  col-lg-6">         
              ...
            </div>
         </div> 
       </div>
      )
```


* Se carga la imagen **pizza.png**, que será accesada mediante el objeto `logo`. Tenga en cuenta la siguiente estructura de archivos:

```
└── src
    ├── App.css
    ├── App.js
    ├── Counter.js
    ├── index.css
    ├── index.js
    ├── Principal.js
    ├── css
    │   ├── font-awesome.css
    │   └── font-awesome.min.css
    ├── fonts
    │   ├── drift.ttf
    │   ├── FontAwesome.otf
    │   ├── fontawesome-webfont.eot
    │   ├── fontawesome-webfont.svg
    │   ├── fontawesome-webfont.ttf
    │   ├── fontawesome-webfont.woff
    │   ├── fontawesome-webfont.woff2
    ├── imgs
    │   ├── berry-goat-cheese.jpg
    │   ├── pizza.png
```

Entonces se importa la imagen con la siguiente línea.

```Javascript
import logo from './imgs/pizza.png';
```


Note el renderizado usanddo el identificador **logo**, además se añade la clase `img-responsive` de *bootstrap*, de esta forma la imagen se hace responsiva al tamaño de la pantalla. 
```Javascript
              <img src={logo} alt="Logo pizzas" className="img-responsive" /> 
```


* El archivo **index.css** también fue modificado para agregar otros estilos, como la clase `titulo` y otros tipos de letra:


```CSS
body {
  margin: 0;
  padding: 0;
  font-family: sans-serif;
}
 
@font-face {
    font-family: 'drift';
    src: url('./fonts/drift.ttf');
}

.titulo{
    color: darkred;
    text-align: center;
    font: bold 50px drift;
    text-shadow: rgb(100,100,150) 3px 3px 5px;
}
```
Como se puede apreciar, las fuentes están en la carpeta `src/fonts`.

* Se puede usar las herramientas de desarrollo del navegador para inspeccionar el código en tiempo real.

![debugger](https://github.com/moiseserg/webdev/blob/master/docs/images/pizzas/claseTitulo.png)

En este caso, se aprecia que al elemento **p** tiene la clase `titulo`, a la derecha se aprecian los atributos de la clase.


# Creación de una clase como capa de datos

Se crea el archivo **Datos.js** que tendrá la información *observable* por **Principal**.

En este caso, se tiene un atributo llamado categorias con 4 elementos:
**pizzas**, **pastas**, **ensaladas** y **bebidas**.

Estas se van a renderizar como parte de un menú para visualizar alguno de estos tipos de productos. Así mismo,  está el atributo productos que contiene información detallada de productos(de ejemplo) con propiedades como: **id**, **categ**, ...


```Javascript
import { extendObservable } from 'mobx';

class Datos{   

  constructor(){
    extendObservable(
      this, 
      {
        categorias: 
        [{categ: 1,
        descripcion: "pizzas"},
        {categ: 2,
        descripcion: "pastas"},
        {categ: 3,
        descripcion: "ensaladas"},
        {categ: 4,
        descripcion: "bebidas"}
        ],

        productos:[
          { id: 1,
            categ: 1,
            nombre: 'NUMERO UNO', 
            descripcion: 'Sausage, Pepperoni, Onions, ...', 
            imagen: 'numero-uno.jpg', 
            precio: 180
          },
          ...          
          { id: 27,
            categ: 3,
            nombre: 'CLASSIC COBB', 
            descripcion: 'Mixed Greens, Gorgonzola, Chicken Breast ...', 
            imagen: 'classic-cobb.jpg', 
            precio: 190
          }
        ]
      }
    );
  }

}

var iDatos = new Datos();
export default iDatos;
```


## Uso de la clase Datos para mostrar las categorias como un menú.



```Javascript

```


## Uso de la clase Datos para renderizar los los diferentes tipos de productos.

Para simplificar el desarrollo se creará una clase para cada categoria, de tal forma que cada categoria procese sus propios productos.

```Javascript
import React, { Component } from 'react';

class Ensaladas extends Component{

	render(){
		return(
			<div>
				 Ensaladas
			</div>
		)
	}
}

export default Ensaladas
```

De manera análoga se crearán las clases para el resto de categorias.

Para renderizar las categorias, cada una debe importarse en **Principal.js**


```Javascript
import Ensaladas from './Ensaladas'
import Pizzas from './Pizzas'
import Pastas from './Pastas'
import Bebidas from './Ensaladas'
```


 ... y enseguida como tal invocarse desde el método `return` 



```Javascript
return(
    	<div className="container">
         <div className="row page-header">         
           ...
         </div> 

         <div className="row">
          <Pizzas />
          <Ensaladas />
          <Pastas />
          <Bebidas />
         </div>
       </div>
      )
```

Debe visualizarse el texto que se imprime en cada clase.

![pizzeria heder](https://github.com/moiseserg/webdev/blob/master/docs/images/pizzas/mostrandoCategorias.png)


Se usará la clase  [thumbnails](https://getbootstrap.com/docs/3.3/components/#thumbnails-custom-content) de bootstrap 3 para mostrar cada producto.



```Javascript
import React, { Component } from 'react';
import iDatos from './Datos'

import th from './imgs/thumb.jpg'

class Pizzas extends Component{

	render(){

    let lista=[];

    iDatos.productos.forEach(

      (valor, indice) => (  

          lista.push(
            <div className="col-sm-6 col-md-4 col-lg-3 thumbObjeto" key={indice}>
              <div className="thumbnail">
                <img src={th}  alt={valor.imagen}/>
                <div className="caption">
                  <h5>{valor.nombre}</h5>
                  <p>{valor.descripcion}</p>
                  <p><a href="#" className="btn btn-primary" 
                    role="button">Agregar</a> 
                  </p>
                </div>  
              </div>  
            </div>
            )
      )
    )

    return(
      <div>
         {lista}
      </div>
    )
  }
}

export default Pizzas
```

Note que hay que filtrar sólo los elementos que son de la categoria **Pizzas**.

![pizzeria heder](https://github.com/moiseserg/webdev/blob/master/docs/images/pizzas/renderingPizzas.png)



```Javascript

```






