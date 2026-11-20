### Al menos tres situaciones del sistema donde un diseño ingenuo causaría código rígido, repetido o difícil de ampliar. Cada una se describe con un ejemplo concreto del proyecto.

Problema 1: Productos personalizables 

Diseño ingenuo: crear una subclase por cada combinación posible de un producto y sus adiciones: Producto1, Producto1+adicion1, Producto1+adicion1-y-adicion3, Producto2, Producto2+adicion4, Producto2+adicion1-y-adicion4...

Ejemplo concreto: con solo 3 productos y 4 adiciones  son muchas las combinaciones posibles. Si el local agrega otra adición (“adicion5”), hay que crear clases para todas las combinaciones con esa nueva adición. Además, el cálculo del precio y de la descripción se repite en cada una.

