# Qué es React

[React es](https://es.wikipedia.org/wiki/React) una biblioteca Javascript de código abierto para crear interfaces de usuario con el objetivo de animar al desarrollo de aplicaciones en una sola página. Es mantenido por Facebook, Instagram y una comunidad de desarrolladores independientes y compañías.


React es una biblioteca de JavaScript, por lo que se trabajará con elementos de este lenguaje como son:  funciones  flecha, clases, literales de plantilla, let y const. 

Aquí un pequeño [tutorial resumido de JS](https://developer.mozilla.org/en-US/docs/Web/JavaScript/A_re-introduction_to_JavaScript)

## Primer ejemplo

Para usar React se usará la información del siguiente [link](https://reactjs.org/docs/hello-world.html)  que contiene el siguiente ejemplo:

```Javascript
ReactDOM.render(
  <h1>Hello, world!</h1>,
  document.getElementById('root')
);
```

El resultado de este ejemplo es el mensaje <pre>Hello world</pre>

Usar el siguiente [link](https://raw.githubusercontent.com/reactjs/reactjs.org/master/static/html/single-file-example.html) par descargar el código completo (con las bibliotecas necesarias).


### Segundo ejemplo funcional

En el siguiente ejemplo se tienen los siguientes elementos:

* Inclusión de los archivos:
<pre>https://unpkg.com/react@15.3.2/dist/react.js</pre>
<pre>https://unpkg.com/react-dom@15.3.2/dist/react-dom.js</pre>
<pre>https://cdnjs.cloudflare.com/ajax/libs/babel-core/5.8.24/browser.min.js</pre>
Que permiten que funcione React en la página, recordar que es una biblioteca de JS.

* Creación de un componente de React notar que se referencia al elemento con identificador *marco*, que es donde se renderiza el componente de React.
El 

```Javascript
ReactDOM.render(
   <Principal/>,
   document.getElementById('marco')
);
```
Así mismo, el componente a renderizar se llama **Principal** cuya creación es hecha usando herencia sobre la clase React.Component. La llamada es realizada como si fuera una etiqueta HTML 

`<Principal/>`

En el código de la función **render** se regresa el código HTML que se desea generar, en este caso un mensaje. 



```html
<!DOCTYPE html>
<html>
<head>
  <title>Ejemplo usando React</title>
  <script src="https://unpkg.com/react@15.3.2/dist/react.js"></script>
  <script src="https://unpkg.com/react-dom@15.3.2/dist/react-dom.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/babel-core/5.8.24/browser.min.js" ></script>
</head>
<body>
  <h2>Ejemplo React</h2>
  <div id="marco" ></div>

  <script type="text/babel">
    class Principal extends React.Component{
      render(){
        return(
          <div> 
            <h2>Hola desde componente de React!</h2>
          </div>
          );
      }
    }
    ReactDOM.render(
      <Principal/>,
      document.getElementById('marco')
      );
  </script>
</body>
</html>
```

## Instalación
El contenido está basado en el siguiente [link](https://reactjs.org/docs/installation.html) 

Se requiere tener instalado <pre>npm</pre>, enseguida usar [create-react-app](https://github.com/facebookincubator/create-react-app) para crear un proyecto base sobre el que se trabajará.


```shell
npm install -g create-react-app
create-react-app my-app

cd my-app
npm start
```

Si no tiene **npm**, use la siguiente referencia [https://www.npmjs.com/package/npm](https://www.npmjs.com/package/npm)


## Instalando create-react-app

Usar las instrucciones del siguiente [link ](https://github.com/facebookincubator/create-react-app)

```
npm install -g create-react-app

```

Después de instalar **create-react-app** se ejecuta añadiendo el nombre que se desee para el proyecto, en este caso el nombre será **ejemplo**:

```
create-react-app ejemplo 

Creating a new React app in /home/liz/react/ejemplo.

Installing packages. This might take a couple of minutes.
Installing react, react-dom, and react-scripts...


> uglifyjs-webpack-plugin@0.4.6 postinstall /home/liz/react/ejemplo/node_modules/uglifyjs-webpack-plugin
> node lib/post_install.js

+ react@16.2.0
+ react-dom@16.2.0
+ react-scripts@1.0.17
added 1152 packages in 570.883s

Success! Created ejemplo at /home/liz/react/ejemplo
Inside that directory, you can run several commands:

  npm start
    Starts the development server.

  npm run build
    Bundles the app into static files for production.

  npm test
    Starts the test runner.

  npm run eject
    Removes this tool and copies build dependencies, configuration files
    and scripts into the app directory. If you do this, you can’t go back!

We suggest that you begin by typing:

  cd ejemplo
  npm start

Happy hacking!
```
El siguiente paso es entrar a la carpeta y lanzar el servidor.

```
cd ejemplo/
npm start
```

recordar entrar a la carpeta del proyecto creado, después ejecutar **npm start**.

Generalmente se lanza en el puerto 3000, en ocasiones si está ocupado el puerto puede lanzarse en otro, sin embargo, en este caso se indica la(s) direccion(es) donde puede visualizarse el proyecto.

```

Compiled successfully!

You can now view ejemplo in the browser.

  Local:            http://localhost:3000/
  On Your Network:  http://192.168.213.108:3000/

Note that the development build is not optimized.
To create a production build, use npm run build.
```


Se mostrará en el navegador algo como:

![primer react app](https://github.com/moiseserg/webdev/blob/master/docs/images/reactPrimerApp.png)


