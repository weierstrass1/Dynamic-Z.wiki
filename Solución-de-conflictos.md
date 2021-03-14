* El Sprite o archivo “.asm” funciona pero muestra gráficos corruptos.
> Debes insertar primero los recursos con el DRAdder y luego instalar el Sprite o el archivo “.asm” con su tool respectivo.
* A veces aparece una linea negra en el tope de la pantalla del juego, ¿A qué se debe?
> Cuando usas Exanimations y sprites dinamicos al mismo tiempo, pueden ocurrir esos problemas, lo recomendable seria que si usas Exanimations, entonces limites el número de sprites dinamicos en pantalla o bien uses el modo 50% más. En caso que no utilices Exanimations, entonces debes estar usando algun parche o recurso adicional que haga cambios de graficos o paletas y sobrecargue al juego, esta es una limitación del SNES y potenciada por la precaria programación del SMW, intenta detectar que puede estar enviando data adicional durante el NMI Handler (Realiza cambios de graficos o paletas) e intenta disminuir la cantidad de recursos dinamicos en pantalla. En caso que uses un sistema de Sample Streaming, es muy probable que se deba a este.
* Cuando hay flickering en mi hack, en ciertas situaciones y por un periodo muy corto de tiempo, los sprites muestran graficos corruptos.
> Cuando hay mucho slowdown y sobrecarga de la SNES, el juego se salta muchos pasos durante el periodo de escritura en pantalla, saltandose tambien la rutina dinamica de los sprites. Debido a esto, te recomiendo identificar la razon de ese flickering y arreglarla, ya que, este problema genera desincronización en los graficos y no es posible arreglarlo, ya que, el sprite tendria que predecir el futuro para evitar esos errores graficos.
* Cuando utilizo Dyzen/ SpriteSheet2Dzprite  para crear Sprites Dinamicos, el Tool Crashea o se freezea con los graficos grandes.
> Esto sera corregido en la proxima versión, se debe a que el algoritmo que utiliza es exponencial y le falta optimización, por ahora, intenta usarlo con sprites de 64x64 o menos.
* Cuando uso el Sprite, cambia los colores de otros sprites en pantalla.
> Esto se debe a que algunos sprites dinamicos suben su propia paleta de colores, revisa el Readme del sprite.
* Deseo utilizar sprites del DSX pero con el Dynamic Z. Es posible?
> No, lamentablemente no es posible utilizar sprites del DSX en el Dynamic Z, tendrias que transformarlo.
* Intente usar la rutina ChangeAnimationFromStart del Dyzen con un sprite dinamico, sin embargo, la rutina muestra gráficos corruptos por un periodo corto de tiempo.
> Debes utilizar una macro para sincronizar las rutinas dinamicas de los sprites de 30FPS, para esto usa lo siguiente:

```
	%CheckEvenOrOdd("DZ_DS_Loc_US_Normal")
	BEQ +

	JSR ChangeAnimationFromStart_Walk
+
```

"DZ_DS_Loc_US_Normal" es para sprites normales, utiliza "DZ_DS_Loc_US_Cluster" para los cluster sprites, utiliza "DZ_DS_Loc_US_Extended" para extended sprites y para sprites de overworld utiliza "DZ_DS_Loc_US_OW".

Si utilizas maquinas de estados, puedes hacer algo como lo siguiente:

```
IdleState:
	LDX !SpriteIndex

	LDA !AnimationIndex,x
	CMP #!AnimationThatYouWant
	BEQ +

	%CheckEvenOrOdd("DZ_DS_Loc_US_Normal")
	BEQ ++

	JSR ChangeAnimationFromStart_Animation
++
RTS
+
	;State Code
RTS
```

Eso esperaria a que la animación sea la correcta, en caso que no lo sea la cambiaria a la correcta.

* Instale el parche de Retry pero no funciona correctamente.
> Esto se debe a que el parche de Retry por razones muy extrañas, utiliza el hijack $00A300, lamentablemente no es compatible con las funcionalidades de player del Dynamic Z.

* Despues de crear un sprite con Dyzen/SpriteSheet2Dzprite , este no funciono bien. ¿A que se debe?
> Dos opciones, o bien no cambiaste el nombre del GFX al inicio del archivo (Reemplaza la linea ;@MyGFX.bin con el nombre del GFX) o bien el nombre del GFX tiene espacios entre medio.

* El DRAdder me envia errores extraños.
> Recuerda que para usar el DRAdder necesitas haber instalado el Dynamic Z previamente, sino, este fallara. Lo otro puede haber sido que borraras el Asar de la carpeta donde esta el DRAdder.

* Sigo teniendo problemas con el DRAdder y si esta instalado el Dynamic Z y esta el asar en la carpeta del ejecutable del DRAdder.
> Revisa que el Dynamic Z fuera instalado correctamente abriendo el archivo “Variables.txt”, si esta instalado correctamente contactame por pm en smwc o dm en discord.

