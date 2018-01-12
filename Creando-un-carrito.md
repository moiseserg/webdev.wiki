...

Agregar una propiedad que permita llevar el control de cuántos elementos se han añadido al carrito de cada tipo, esto se hace en el archivo Datos.js. Se agrega a todos los productos la propiedad **cantidad**.


```Javascript
productos:[
{ id: 1,
  categ: 1,
  nombre: 'NUMERO UNO', 
  descripcion: 'Sausage, Pepperoni, Onions, Peppers, Mushrooms, Chunky Tomato Sauce, Mozzarella And Romano.', 
  imagen: './src/imgs/numero-uno.jpg', 
  precio: 180,
  cantidad: 1
}

....
```


Enseguida se creará un objeto denominado Carro en el archivo **Carro.js**.

