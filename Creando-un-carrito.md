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



Se prueba, y deberá mostrar algo como lo siguiente (Notar el texto **Carro** al final):

![Carro01](https://github.com/moiseserg/webdev/blob/master/docs/images/pizzas/Carro01.png)


## Usando una tabla para mostrar la información del carrito


La función `render` es modificada para recorrer el arreglo de `productos` de tal forma que los elementos que tienen una cantidad superior a `0` deben ser renderizados:


```Javascript

 render(){
    let lista=[];

      iDatos.productos.forEach(
        function(valor, indice){
              if(valor.cantidad > 0)
                lista.push(
                    <tr key={valor.id}><td>{valor.cantidad}</td>
                        <td>{valor.nombre}</td>
                        <td>{valor.precio}</td>
                        <td>{valor.cantidad * valor.precio}</td>
                    </tr>
                    
                  )
        }
      )
```

* Para esto necesariamente debe cambiar algunas cantidades en **Datos.js** para que tengan valores superiores a `0` (Esto es para probar, al final se dereberán regresar a 0).

* Así mismo, debe modificarse el método `return` para mostrar los elementos.

```Javascript
return(
      <div>

        <table>
         {lista}
        </table>
      </div>
    )
```

Se debería apreciar una tabla como la siguiente para este componente:

![Carro02](https://github.com/moiseserg/webdev/blob/master/docs/images/pizzas/Carro02.png)


### Aplicando formato a la tabla

Si se desea aplicar algunos estilos de *bootstrap 4* para la tabla, podría modificarse la clase en el método `return` 

```Javascript
return(
      <div>
        <table className="table table-hover table-striped">
          <thead>
            <tr className="bg-dark text-light">
                <td>Cant</td><td>Descripción</td><td>Precio Unit</td><td>Total</td>
            </tr>
          </thead>
          <tbody>
            {lista}
          </tbody>
        </table>
      </div>
    )
```

Se obtiene una tabla como la que se muestra en la siguiente figura:

![Carro03](https://github.com/moiseserg/webdev/blob/master/docs/images/pizzas/Carro03.png)

* Es importante usar las etiquetas `thead` y `tbody`  para indicar las partes de la tabla.


## Mostrar el carro usando `modal`


Se usará el ejemplo del siguiente [link](https://getbootstrap.com/docs/4.0/components/modal/#live-demo).

El código que aparece es el siguiente:

```html 
<!-- Button trigger modal -->
<button type="button" class="btn btn-primary" data-toggle="modal" data-target="#exampleModal">
  Launch demo modal
</button>

<!-- Modal -->
<div class="modal fade" id="exampleModal" tabindex="-1" role="dialog" aria-labelledby="exampleModalLabel" aria-hidden="true">
  <div class="modal-dialog" role="document">
    <div class="modal-content">
      <div class="modal-header">
        <h5 class="modal-title" id="exampleModalLabel">Modal title</h5>
        <button type="button" class="close" data-dismiss="modal" aria-label="Close">
          <span aria-hidden="true">&times;</span>
        </button>
      </div>
      <div class="modal-body">
        ...
      </div>
      <div class="modal-footer">
        <button type="button" class="btn btn-secondary" data-dismiss="modal">Close</button>
        <button type="button" class="btn btn-primary">Save changes</button>
      </div>
    </div>
  </div>
</div>

```



