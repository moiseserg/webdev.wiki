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
<button type="button" class="btn btn-primary" 
        data-toggle="modal" data-target="#exampleModal">
  Launch demo modal
</button>

<!-- Modal -->
<div class="modal fade" id="exampleModal" 
      tabindex="-1" role="dialog" 
      aria-labelledby="exampleModalLabel" aria-hidden="true">
  <div class="modal-dialog" role="document">
    <div class="modal-content">
      <div class="modal-header">
        <h5 class="modal-title" 
            id="exampleModalLabel">Modal title</h5>
        <button type="button" class="close" 
                data-dismiss="modal" aria-label="Close">
          <span aria-hidden="true">&times;</span>
        </button>
      </div>
      <div class="modal-body">
        ...
      </div>
      <div class="modal-footer">
        <button type="button" class="btn btn-secondary" 
                data-dismiss="modal">Close</button>
        <button type="button" 
                class="btn btn-primary">Save changes</button>
      </div>
    </div>
  </div>
</div>
```


Todos los atributos **class** deben cambiarse a **className**

como se muestra en la siguiente figura:

![Carro-className](https://github.com/moiseserg/webdev/blob/master/docs/images/pizzas/Carro-className.png)

Quedando el siguiente contenido:

```html
<!-- Button trigger modal -->
<button type="button" className="btn btn-primary" 
        data-toggle="modal" data-target="#exampleModal">
  Launch demo modal
</button>

<!-- Modal -->
<div className="modal fade" id="exampleModal" 
      tabindex="-1" role="dialog" 
      aria-labelledby="exampleModalLabel" aria-hidden="true">
  <div className="modal-dialog" role="document">
    <div className="modal-content">
      <div className="modal-header">
        <h5 className="modal-title" 
            id="exampleModalLabel">Modal title</h5>
        <button type="button" className="close" 
                data-dismiss="modal" aria-label="Close">
          <span aria-hidden="true">&times;</span>
        </button>
      </div>
      <div className="modal-body">
        ...
      </div>
      <div className="modal-footer">
        <button type="button" className="btn btn-secondary" 
                data-dismiss="modal">Close</button>
        <button type="button" 
                className="btn btn-primary">Save changes</button>
      </div>
    </div>
  </div>
</div>

```

Ahora, este texto puede agregarse a **Carro.js**. Sin embargo, si se prueba, aún no funciona, esto debido a que debe modificarse el archivo **index.html** para que cargue *jquery* y *popper*:




```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>React App</title>
    <link rel="stylesheet" href="./src/css/bootstrap.min.css">

    <script src="./src/js/jquery-3.2.1.slim.min.js"></script>
    <script src="./src/js/popper.min.js"></script>
    <script src="./src/js/bootstrap.js"></script>

 ...
```


![Carro-className](https://github.com/moiseserg/webdev/blob/master/docs/images/pizzas/CarroModal.png)

Queda por poner títulos acordes al proyecto y puede usar awesome fonts, por ejemplo ... para poner el logo de un carrito, y además puede poner el botón en el o los lugares que considere adecuados para mostrar el carrito.



Ahora, solo falta agregar el contenido del carrito para que aparezca en la ventana emergente. Esto se hace mostrando la tabla en el `modal-body` del código de la función `return`.


```Javascript
    return(
      <div>
          <button type="button" className="btn btn-primary" 
                  data-toggle="modal" data-target="#exampleModal">
            Carro
          </button>

        
          <div className="modal fade" id="exampleModal" 
                tabindex="-1" role="dialog" 
                aria-labelledby="exampleModalLabel" aria-hidden="true">
            <div className="modal-dialog modal-lg" role="dialog">
              <div className="modal-content">
                <div className="modal-header">
                  <h5 className="modal-title" 
                      id="exampleModalLabel">Compra actual</h5>
                  <button type="button" className="close" 
                          data-dismiss="modal" aria-label="Close">  
                    <span aria-hidden="true">&times;</span>
                  </button>
                </div>
                <div className="modal-body">
                      <table className="table table-hover table-striped">
                            <thead>
                              <tr className="bg-dark text-light"><td>Cant</td><td>Descripción</td><td>Precio Unit</td><td>Total</td></tr>
                            </thead>
                            <tbody>
                              {lista}

                            </tbody>
                      </table>
                </div>
                <div className="modal-footer">
                  <button type="button" className="btn btn-secondary" 
                          data-dismiss="modal">Cerrar</button>
                  <button type="button" 
                          className="btn btn-primary">Procesar orden</button>
                </div>
              </div>
            </div>
          </div>
      </div>
```



* Puede modificar `modal-dialog` a `modal-dialog modal-lg` para hacer más ancho el dialogo.
```html
<div className="modal-dialog modal-lg" role="dialog">
```


Le corresponde hacer los cambios necesarios para obtener la información de de manera similar a la siguiente imagen.

![CarroFormateado](https://github.com/moiseserg/webdev/blob/master/docs/images/pizzas/CarroFormateado.png)






# Respondiendo a cambios en la capa de datos usando mobx

Se agregará un elemento que sea encargado de renderizar una entrada tipo número (*input type='number'*) para cada producto, enseguida estos elementos reaccionarán al evento de cambios en su contenido, haciendo que el observador (el carrito de compras) renderice la tabla actualizada.

![CarroFormateado](https://github.com/moiseserg/webdev/blob/master/docs/images/pizzas/ObservadorCantidad.png)

Por ejemplo este podría ser un carrito con productos... 

![CarroFormateado](https://github.com/moiseserg/webdev/blob/master/docs/images/pizzas/ObservadorCantidadCarro.png)




