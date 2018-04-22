# Introducción
Lo primero es reconocer públicamente que he tenido que hacer el hack desde windows ... ( perdón por la pausa, he tenido que ir al baño, nauseas )
Antes de hacer cualquier cosa debemos configurar nuestro dispositivo en modo depurador USB. En la tablet vamos a: `Ajustes -> Acerca del dispositivo -> Numero de compilación` y activar usb depuración <p>

# Instalación
1. Descargar drivers oficiales de Samsung.
2. Seguir las instruciones de [ésta página](http://www.droidviews.com/root-galaxy-tab-3-7-0-sm-t210-sm-t210r-and-install-twrp-recovery/) para instalar TWRP en tu tablet.
3. Copia UPDATE-SuperSU.zip en tu tablet.
4. Arranca el dispositivo en modo BootLoader, esto es hacer un combo de teclas con tecla inicio + Volumen - + Encendido/apagado ( mientras con la otra mano le echas un trago a la cerveza )<p>
5. Descargamos programa [Odin](https://odindownload.com/) 
6. Abrimos Odin como administradores y cargamos la imagen T210.TWRP.3.0.0-0.tar.md5. Start y a correr.
Para comprobar si ha funcionado, arranca la tablet en modo recovery presionando las teclas home + Apagado/encendido + Volumen + Simultáneamente. Cuando aparezca las letras de Samsung Tab 3 levantar el dedo del botón entendido.
7. Arrancamos la tablet y ponemos la imagen más reciente de [LineageOS](https://download.lineageos.org/lt02ltespr) en la tarjeta SD.
8. Apagamos y arrancamos en modo recovery.
https://www.lineageosrom.com/2017/01/download-lineage-os-galaxy-tab-3.html
https://android-fix.com/android-errors/61-status-error-7-twrp.html
***


El proceso termina con un reboot de la tablet. 
5. Apagamos la tablet y la encendemos en modo Recovery `Home+Tecla Apagado/Encendido+Volumen+` Simultaneamente
Cuando aparezca las "Samsung GALAXY Tab 3" soltar el boto de Apagado/Encendido, mantener los otros dos y cuando desparezcan estas el letro dejar de presionar. 
NOTA para Samsung: Mientras presionaba las tres letras y soltaba una de ellas estaba haciendo ganchillo con la nariz.

&emsp;**`# apt install adb`**<p>
&emsp;**`# apt install heimdall-flash heimdall-flash-frontend`**<p>


## Referencias
git clone https://github.com/M0Rf30/android-udev-rules.git