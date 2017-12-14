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


