### Es importante revisen las siguientes ligas:
* [Agregar bootstrap](https://github.com/mobxjs/create-react-app-mobx#adding-bootstrap)
* [Agregar una hoja de estilo](https://github.com/mobxjs/create-react-app-mobx#adding-a-stylesheet)
* [Agregar imágenes y fuentes](https://github.com/mobxjs/create-react-app-mobx#adding-images-and-fonts)


### Agregar bootstrap según las instrucciones:
Se instala bootstrap usando NPM:
```shell
npm install react-bootstrap --save
npm install bootstrap@3 --save
```

Además se debe importar las hojas de estilo de bootstrap en  **src/index.js**:
```Javascript
import 'bootstrap/dist/css/bootstrap.css';
import 'bootstrap/dist/css/bootstrap-theme.css';
```

Finalmente, para agregar los componentes en las aplicaciones, éstos deberán ser importados explícitamente:

```Javascript
import { Navbar, Jumbotron, Button } from 'react-bootstrap';
```


Por ejemplo, si se desea modificar la aplicación anterior para que quede según la siguiente imagen:

![Bootstrap](https://github.com/moiseserg/webdev/blob/master/docs/images/mobxLista/listaBoots.png)

Se puede modificar el método `return` según el siguiente código:

```Javascript
return(
	<div className="container">
		<h3> Lista </h3>
		<hr/>
		
		<div className="input-group">
			<span className="input-group-addon" id="basic-addon2">+</span>
			<input onKeyPress={this.agregarItemLista.bind(this)} 
				placeholder="Escribe la tarea a agregar"
				aria-describedby="basic-addon2"					
				className="form-control"
			/>
		</div>
	

		<div className="row">
			<div className="col-xs-8 col-md-8 col-lg-8">
				<ul>
					{listaUL}
				</ul>
			</div>				
		</div>

	</div>
	)
```



Otra forma es usar el CDN, [link](https://github.com/mobxjs/create-react-app-mobx#adding-images-and-fonts)

y modificar el archivo **index.html** que está en el origen del proyecto (abajo de la carpeta **src**:

```html 
<!-- Latest compiled and minified CSS -->
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css" integrity="sha384-BVYiiSIFeK1dGmJRAkycuHAHRg32OmUcww7on3RYdg4Va+PmSTsz/K68vbdEjh4u" crossorigin="anonymous">

<!-- Optional theme -->
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap-theme.min.css" integrity="sha384-rHyoN1iRsVXV4nD0JutlnGaslCJuC7uwjduW9SVrLvRYooPp2bWYgmgJQIXwl/Sp" crossorigin="anonymous">

<!-- Latest compiled and minified JavaScript -->
<script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js" integrity="sha384-Tc5IQib027qvyjSMfHjOMaLkfuWVxZxUPnCJA7l2mCWNIpG9mGCD8wGNIcPD7Txa" crossorigin="anonymous"></script>
```


