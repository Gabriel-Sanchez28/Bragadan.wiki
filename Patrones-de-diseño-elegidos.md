### Para cada problema, el patrón que lo resuelve, por qué se eligió frente a otra alternativa y qué consecuencias tiene. Los patrones deben pertenecer a por lo menos dos categorías distintas (creacionales, estructurales o de comportamiento).

Patrones de diseño elegidos

* Problema 1 → Decorator (estructural)

Cómo resuelve el problema: cada adición es un "envoltorio" que se pone sobre el producto base y suma su precio y su descripción. Un Cafe envuelto en ConLeche y luego en ConShot da el precio y la descripción acumulados, sin una clase por combinación.

Por qué este y no otro: la alternativa era herencia (una subclase por combinación), pero las clases crecen de forma multiplicada con cada adición nueva. Con Decorator, una adición nueva es una sola clase, y las combinaciones se arman en tiempo de ejecución.

Consecuencias: ganas flexibilidad y cumples abierto/cerrado. A cambio, hay más objetos pequeños y el orden de los envoltorios puede importar al depurar.

* Problema 2 → Observer (comportamiento)

Cómo resuelve el problema: Pedido guarda una lista de observadores (cocina, caja, mesero) y, cuando cambia el estado, los notifica a todos por una interfaz común. Pedido no sabe quiénes son, solo que pueden recibir avisos.

Por qué este y no otro: la alternativa era consulta periódica (que cada empleado pregunte cada tanto por el estado). Eso no es "instantáneo", gasta recursos y complica el código de cada pantalla. Con Observer el aviso llega en el momento exacto del cambio.

Consecuencias: agregar un interesado nuevo (ej. pantalla de turnos) es crear una clase y suscribirla, sin tocar Pedido. A cambio, el orden de notificación no está garantizado y un observador que falle puede afectar a los demás si no se maneja bien.

* Problema 3 → Factory Method (creacional)

Cómo resuelve el problema: hay una clase creadora abstracta con un método que devuelve un Producto, y cada tipo (bebida, plato) tiene su creadora concreta que decide qué objeto armar según la configuración del menú. Consola y GUI piden el producto a la fábrica y no usan new directamente.

Por qué este y no otro: la alternativa era una fábrica simple (un método estático con switch por tipo). Es más corto, pero sigue obligando a editar ese switch cada vez que aparece un tipo nuevo. Con Factory Method, un tipo nuevo es una creadora nueva y no se toca lo que ya funciona.

Consecuencias: el código queda extensible y consola y GUI crean productos de la misma forma. A cambio, hay más clases que en la versión simple, algo que hay que justificar bien en el documento.

* Problema 4 → Builder (creacional)

Cómo resuelve el problema: ComboBuilder arma el combo paso a paso con agregarPrincipal(), agregarBebida(), etc. y build() valida que estén los obligatorios antes de entregarlo. ComboDirector guarda las recetas fijas (desayuno, almuerzo).

Por qué este y no otro: la alternativa era un constructor largo o setters sobre el Combo. Ambos permiten objetos incompletos y repiten la validación. Con Builder el combo solo existe si está completo.

Consecuencias: la creación queda en un solo lugar y es legible. A cambio, hay dos clases más (builder y director). Hay un solo ComboBuilder porque hay una única forma de armar combos, y conviene decirlo en el documento.