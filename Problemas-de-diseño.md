### Al menos tres situaciones del sistema donde un diseño ingenuo causaría código rígido, repetido o difícil de ampliar. Cada una se describe con un ejemplo concreto del proyecto.

* Problema 1: Productos personalizables (explosión de clases)

Diseño ingenuo: crear una subclase por cada combinación de producto y adiciones: CafeConLeche, CafeConLecheYShot, CafeConLecheShotYCaramelo, HamburguesaConQueso, HamburguesaConQuesoYTocineta...

Ejemplo concreto: con solo 3 productos y 4 adiciones ya hay decenas de clases posibles. Si el local agrega una adición nueva ("crema batida"), hay que crear clases para todas las combinaciones con ella. Además, el cálculo del precio y de la descripción se repite en cada una.

* Problema 2: Avisos de cambio de estado (código acoplado)

Diseño ingenuo: que la clase Pedido conozca a Cocina, Caja y Mesero y los llame directamente cuando cambia el estado: cocina.avisar(...), caja.avisar(...), mesero.avisar(...).

Ejemplo concreto: si mañana el local agrega una pantalla de turnos o un aviso al domiciliario, hay que abrir y modificar Pedido. Además, Pedido no se puede probar sin crear a todos los que avisa, y no hay forma de que un interesado deje de recibir avisos sin tocar el código.

* Problema 3: Creación de productos desde el menú (condicionales rígidos)

Diseño ingenuo: un método gigante con if/else o switch por tipo de producto: if (tipo.equals("bebida")) new Bebida(...) else if (tipo.equals("plato")) new Plato(...), repetido en consola y en la interfaz gráfica.

Ejemplo concreto: para agregar un tipo nuevo (por ejemplo "postre") hay que buscar y modificar todos los if donde se crean productos, en consola y en la GUI. Si se olvida uno, el sistema falla o se comporta distinto según la interfaz.

* Problema 4: Combos paso a paso (constructor largo y objetos incompletos)

Diseño ingenuo: un constructor con todos los componentes, new Combo(principal, bebida, acompanamiento, postre), pasando null en los que no se quieren. O una clase por cada combo (ComboDesayuno, ComboAlmuerzo).

Ejemplo concreto: new Combo(hamburguesa, null, papas, brownie) compila, pero es un combo sin bebida. Además es fácil confundir el orden de los parámetros, y la validación de "principal y bebida obligatorios" queda repetida en cada lugar donde se arma un combo, en consola y en la GUI.