Link al stream [acá](https://www.youtube.com/watch?v=z3vy3-cnWZ0)

## Temario
* Importar sprites. Sprite editor. 
* Creación de prefabs.
* Introducción a arreglos. Declaración, inicialización. Uso en Unity. 
* Instanciación de prefabs.
* Uso de la clase `Random` de Unity
* Hacer que la cámara siga a un personaje (usando la jerarquía)

### Código del stream
El código del proyecto que usamos en el stream está disponible en [este mismo GitHub](https://github.com/kawzar/introduccion-programacion-vj). Si sabés usar git, podés clonar el repositorio. Si no, te invitamos a ir a [la home de este repositorio](https://github.com/kawzar/introduccion-programacion-vj), y bajar el código como una carpeta comprimida `.zip`, usando el botón que se muestra en la siguiente imagen:
![Descargar código de GitHub como .zip](https://i.imgur.com/wjQpOah.png)

### Créditos de los assets utilizados:
* [Sprites para las pociones](https://armisius.itch.io/multi-size-simple-potions)
* [Sprite del personaje](https://free-game-assets.itch.io/free-tiny-hero-sprites-pixel-art)
* [Sprite de fondo](https://blank-canvas.itch.io/parallax-pixel-art-background-desert)

## Ejercicio
Usando como base el proyecto que vimos en el stream y que está disponible más arriba ☝:
* Importar sprites para monedas. Pueden encontrar varios [acá](https://free-game-assets.itch.io/free-game-coins-sprite). En este caso, las imágenes de las monedas son individuales, así que va a ser más fácil que con las pociones. Vamos a necesitar un sprite de moneda dorada, otro de moneda de plata y otro de moneda color bronce.
* Crear un prefab de moneda **dorada** con el sprite elegido y que posea un `CircleCollider2D`, marcado como `IsTrigger = true`
* Usando como base el prefab anterior, crearemos los prefabs correspondientes a una moneda de plata y una moneda de bronce.
* En `Player.cs`, agregar una variable de tipo entero que lleve el conteo de puntos. 
* En `Player.cs`, implementar el método `OnTriggerEnter2D` de modo que, cuando el player agarre una moneda, sume 1 punto. _En el próximo stream veremos cómo hacer que las monedas tengan distintos valores._ Luego de sumar puntos, la moneda debe destruirse (Recordemos el método `Destroy` de la clase `GameObject`).
* Modificar `ArraysTest.cs` para crear monedas de distinto tipo al azar, en posiciones al azar cuando ponemos play. 
* **Probar el juego!** _Van a notar que si agarramos pociones, también nuestro personaje va a sumar puntos. En el próximo stream veremos como solucionar este problema_.
    
## Links útiles
* [Sprite Editor (Unity manual)](https://docs.unity3d.com/Manual/SpriteEditor.html)
* [Prefabs (Unity manual)](https://docs.unity3d.com/Manual/Prefabs.html)
* [Creación de prefabs (Unity manual)](https://docs.unity3d.com/Manual/CreatingPrefabs.html)
* [Arreglos (C# programming guide)](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/arrays/)
* [Random.Range (Unity Scripting API)](https://docs.unity3d.com/ScriptReference/Random.Range.html)