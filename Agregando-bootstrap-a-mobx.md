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