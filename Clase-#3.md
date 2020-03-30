Link al stream [acá](https://www.youtube.com/watch?v=epUvaDzIDw0)

## Temario
* Introducción a la física de Unity: `RigidBody2D`, `colliders`
* Implementación de salto para un personaje
* Diferencias entre `Input.GetKey`, `Input.GetKeyDown`, `Input.GetKeyUp`
* Tipos de colliders
* Constraints de `RigidBody2D`
* Trigger colliders. Método `OnTriggerEnter2D`
* Método `Destroy`

## Ejercicios
1. Agreguen monedas que se pueden agarrar y se destruyen cuando son agarradas (como hicimos en el stream). Ademas, declaren una variable de "`score`" y, cada vez que se agarre una moneda, incrementen ese score en 1.

2. Usando `GetComponent`, agarren el componente `SpriteRenderer `del player. Cada vez que se toca la letra E, el color del sprite renderer tiene que cambiar a rojo. Cuando se suelta la letra E, el sprite tiene que volver a ser blanco.

 El color del `SpriteRenderer `se puede cambiar usando la propiedad **color** que es parte del renderer. Ademas, Unity nos facilita algunos colores predefinidos usando **Color**.
Por ejemplo, para pintar nuestro renderer de color verde, hacemos:
`SpriteRenderer rend;`
`rend.color = Color.green;`

Pueden buscar mas info en la documentacion de Unity :)

3. Declaren una variable score inicializada en 0. En cada frame que la letra Q este apretada, score suma 1. Cuando dejo de apretar la letra Q, el valor de score se tiene que reiniciar y tengo que usar `print()` para mostrar el puntaje.

* Bonus:
Hagan un cuadradito que se mueva horizontalmente usando el eje `"Horizontal"`. Declaren una propiedad `velocidadNormal `y otra `velocidadCorriendo`, ambas modificables desde Unity. 
Hacer que el cuadradito se mueva a `velocidadNormal`, pero, si se esta apretando la tecla shift (`KeyCode.LeftShift`), la velocidad a la que se mueve el cuadradito sea `velocidadCorriendo`.

## Links útiles
* [Libro "Beginning C# Object Oriented Programming"](https://www.programming-book.com/download/?file=15270)
* [Rigidbody (Unity manual)](https://docs.unity3d.com/Manual/class-Rigidbody.html)
* [Collider2D (Unity manual)](https://docs.unity3d.com/Manual/Collider2D.html)