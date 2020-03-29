Link al stream [acá](https://www.youtube.com/watch?v=fMVvQBV4Q14)

## Temario
* Recorrido por el espacio de trabajo de Unity. 
* Introducción a GameObjects y Components
* Transform. 
* Ciclo de vida de Unity (métodos mágicos: `Start`, `Awake`, `Update`
* Movimiento de un personaje. `Time.deltaTime`. 
* Captura de inputs de usuario. `Input Manager`

## Ejercicios
1. Fijandose en `Input Settings` (Edit -> Project Settings -> Input) como se llama el axis vertical, hagan un cuadradito que se pueda mover tambien para arriba y para abajo

2. Expongan un booleano (que se pueda modificar desde Unity) que indique si el cuadradito puede o no moverse. Si es falso, tocar las teclas no deberia hacer nada en el juego.

3. De exactamente la misma manera que modificamos la posicion, podemos modificar la escala usando `transform.localScale`. Modifiquen la escala en Y usando el axis que se llama "Mouse ScrollWheel" (la ruedita del mouse).

* Bonus stage
Expongan tres floats que se llamen "`velocidadMinima`", "`velocidadMaxima`", "`velocidadActual`". 
El cuadradito se tiene que mover horizontalmente a la velocidad velocidadActual, pero ese valor se puede modificar usando el eje "Vertical" (usando W o flechita para arriba velocidadActual sube, S o flechita para abajo, baja). El valor de velocidadActual nunca puede ser mas chico que velocidadMinima ni mas grande que velocidadMaxima.

## Links útiles
* [Ciclo de vida de Unity](https://docs.unity3d.com/Manual/ExecutionOrder.html)
* [Input Manager](https://docs.unity3d.com/Manual/class-InputManager.html)