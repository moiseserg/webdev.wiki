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




```Javascript

```





```Javascript

```





```Javascript

```





```Javascript

```






