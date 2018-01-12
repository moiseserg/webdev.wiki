...

Agregar una propiedad que permita llevar el control de cuántos elementos se han añadido al carrito de cada tipo, esto se hace en el archivo Datos.js. Se agrega a todos los productos la propiedad **cantidad**.


```Javascript
productos:[
{ id: 1,
  categ: 1,
  nombre: 'NUMERO UNO', 
  descripcion: 'Sausage, Pepperoni,  ... ', 
  imagen: './src/imgs/numero-uno.jpg', 
  precio: 180,
  cantidad: 1
}

....
```



Enseguida se creará un objeto denominado Carro en el archivo **Carro.js**.

```Javascript

import React, { Component } from 'react';
import iDatos from './Datos'

class Carro extends Component{

  render(){
    let lista=[];

    iDatos.productos.forEach(
        function(valor, indice){
        }
      )


    return(
      <div>
         Carro
      </div>
    )
  }
}

export default Carro;

```

Este archivo deberá importarse desde **Principal.js** para su renderizado:


```Javascript

...

import Carro from './Carro'

...

class Principal extends Component{
  render(){    

    return(
      <div className="container">

        ...

         <div className="row">
            <Carro />
         </div>

       </div>
      )
  }
}

export default Principal;


```

* Se importa Carro en la cabecera del archivo:

```Javascript
import Carro from './Carro'
```


* Se agrega en algún lugar donde se desee desplegar el botón que permitirá ver el carrito

```Javascript
         <div className="row">
            <Carro />
         </div>
```

para este ejemplo, se puso el botón al final del renderizado.



Se prueba, y deberá mostrar algo como lo siguiente:

![Carro01](https://github.com/moiseserg/webdev/blob/master/docs/images/pizzas/Carro01.png)



