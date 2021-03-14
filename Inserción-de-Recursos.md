Seguir los siguientes pasos:
1. Poner los recursos dinamicos en la carpeta “Dynamic Resources” del DRAdder.
2. Abrir el archivo “ResourceList.txt”, se vera asi:

```
PIXI:
.Normal
.Cluster
.Extended
OTHER:
```

3. Para los sprites de PIXI, se debe añadir el nombre del sprite debajo de los labels pertinentes, por ejemplo:

```
PIXI:
.Normal
Klaptrap
Klump
.Cluster
DKCContactEffect
DKCExplosion
.Extended
KlumpGrenade
OTHER:
```

4. Para otros recursos, debe añadirse la ruta completa del archivo “.asm”, por ejemplo:

```
PIXI:
.Normal
Klaptrap
Klump
.Cluster
DKCContactEffect
DKCExplosion
.Extended
KlumpGrenade
OTHER:
Patches\PlayerRevolution\Players\NSMBPlayer.asm
```

5. Hacer doble click sobre el archivo “DynamicResourceAdder.exe” (DRAdder), puede hacer drag n’ drop de los archivos o escribir las rutas que son requeridas por el programa.

6. Instalar los recursos utilizando sus tools respectivos (en el caso de los sprites, utilizar Pixi, en caso de codigos de Uberasm usar uberasm, en caso de bloques GPS, etc.)
 
