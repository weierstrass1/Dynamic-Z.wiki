# ¿Qué es instalado con el DZI?

El DZI Realiza lo siguiente:
* Instala el parche utilizando asar.
* Modifica los recursos seleccionados como PIXI o Uberasm para que tengan acceso a la librería del Dynamic Z. Para esto crea 2 carpetas una llamada “ExtraDefines” y otra llamada “Macros”, la primera contiene las definiciones utilizadas por Dynamic Z y la segunda todas las Macros que pueden ser utilizadas por el parche. En el caso de PIXI estas son agregadas a la carpeta “asm”, en el caso de Uberasm son agregadas a la carpeta other y se modifica el archivo “macro_library.asm”, en el caso de GPS, se agregan a la carpeta principal y se modifica el archivo “defines.asm”. 
* Se agrega a la carpeta principal del ROM el programa “DRAdder” el que puede ser utilizado para insertar los recursos dinámicos, este incluye 2 carpetas, “DRAAsm” y “Dynamic Resources”, la primera contiene los archivos asm que son requeridos por el tool y la segunda es para añadir los recursos dinámicos, también incluye un archivo llamado “ResourceList.txt” que funciona similar al archivo “list.txt” del pixi y que es utilizado para vincular el tool con todos los archivos “.asm” que usan recursos dinámicos.
