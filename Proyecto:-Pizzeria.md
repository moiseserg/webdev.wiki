Se desea inicialmente crear el siguiente encabezado para la página. Las siguientes imágenes muestran el encabezado de la página usando bootstrap en mozilla y chrome.


![pizzeria heder](https://github.com/moiseserg/webdev/blob/master/docs/images/pizzas/pizza01chrome.png)

![pizzeria heder](https://github.com/moiseserg/webdev/blob/master/docs/images/pizzas/pizza01moz.png)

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





```Javascript

```




```Javascript

```




```Javascript

```




```Javascript

```




```Javascript

```

