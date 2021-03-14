Los sprites dinámicos se utilizan como cualquier otro, solo que el primer Extra Byte es utilizado para definir ciertas variables del sprite. Para modificar el Extra Byte, al momento de añadir un sprite o al mantener presionada la tecla “Alt” y hacer click derecho sobre un sprite en Lunar Magic, aparecerá una pantalla como la siguiente:

![Generic Extra Byte](https://i.postimg.cc/L646QYbY/tuto1.png)

La casilla llamada “Extension” son los valores de los Extra Bytes, el primer Extra Byte es el de más a la izquierda, en este caso, el que tiene el valor 05.
Notese que esto puede que no sea necesario para el usuario regular modificarlo si el desarrollador del sprite, especificó los valores dentro de el archivo “.json”.

## Sprites Dinamicos

El primer Extra Byte tiene el siguiente formato:
* SS 000 PPP

> SS: Sincronización para sprites de 30FPS, si es 00 realiza sincronización automatica, 01 es para que solo pueda enviar data a la VRAM durante frames pares y 02 es para que solo pueda enviar data a la VRAM durante frames impares. Para el usuario normal, solo deberia usar 00 como valor. Esto queda en desuso si el sprite es 60FPS.

> PPP: Paleta de colores, puedes elegir cualquiera de las 8 paletas de colores destinadas para sprites. Esto es optativo y depende de cada sprite, se recomienda a los desarrolladores siempre implementarlo, ya que, es bastante practico para evitar conflictos con otros sprites.

Ejemplo de uso:

![Dynamic Sprite Extra Byte](https://i.postimg.cc/L646QYbY/tuto1.png)

En este caso el sprite usaria el valor 05, por lo tanto, se asignaria su sincronización de manera automatica y usaria la paleta 5 de sprites (Paleta D).
En el caso de que un sprite dinamico sea Cluster, Extended o de Overworld, la asignación de este valor debera hacerla el spawner, en dicho caso el Spawner debera traer entre sus Extra Bytes uno que sea para hacer esta asignación.
