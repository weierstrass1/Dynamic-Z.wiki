Para evitar problemas, se realizaran los siguientes pasos iniciando desde un ROM limpio:
1. Expandir el ROM limpio en Lunar Magic o un Tool de expansión a al menos 2MB. En caso de usar LM, no realizar ninguna otra acción salvo la de expandir el ROM.
2. En caso de usar SA-1, abrir el archivo “sa1.asm” y cambiar la linea:

`!DSX		= 1`

Y cambiarla por:

`!DSX		= 0`

Luego instalar SA-1 usando Asar.

3. Hacer alguna modificación en el ROM usando el Lunar Magic.

4. Abrir el archivo “Dynamic Z Installer.exe” (DZI).

5. Seleccionar las funcionalidades deseadas y apretar el boton “Next”. Por default vienen seleccionadas todas las funcionalidades que no tienen conflictos con otros recursos.

6. Incluir las rutas de archivos que son pedidas por el Tool y apretar el boton “Install”, la unica ruta obligatoria es la del ROM, las demás son solo en caso de ser requeridas.

7. Luego del paso 6 saldran mensajes diciendo que esta haciendo el tool, solo deles a la opción “OK”. Luego de la instalación habra un archivo en la carpeta llamado “Variables.txt” que contiene todas las variables utilizadas por el Dynamic Z.
