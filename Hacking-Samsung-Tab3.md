# Requistos:
## Programas instalados:<p>
&emsp;# **apt install adb**<p>
&emsp;**# apt install heimdall-flash heimdall-flash-frontend**<p>
## Imagen
Nos descargamos la imagen desde [LineageOS Samsung Tab 3 7.0](https://download.lineageos.org/lt02ltespr) y seguimos las [instrucciones de instalación](https://wiki.lineageos.org/devices/lt02ltespr/install).

## Configuración Android Debug Bridge - adb <p>
Android debug bridge herramienta de desarrollo que permite la comunicación entre un dispositivo android y el ordenador.<p>
Antes de hacer cualquier cosa debemos configurar nuestro dispositivo en modo depurador USB para ello en nuestra tablet vamos a: Ajestes -> Acerca del dispositivo -> Numero de compilación <p>
tocamos siete veces y ponemos el dispositivo en modo USB depurador ( es indicado en la pantalla ).<p>
Ahora podemos conectar la tablet al ordenador. A continuación ejecutaremos adb en un terminal. <p>
&emsp;**# adb devices**

Cuando conectamos el dispositivo al ordenador, con el comando **lsusb** o **dmesg* el id del usb, de la información obtenida nos quedamos con **idVendor=**.<p>
Creamos el siguiente fichero con el contenido indicado:<p>
&emsp;**vi /etc/udev/rules.d/51-android.rules**<p>
> SUBSYSTEM=="usb", ATTRS{idVendor}=="**numero_idVender**", SYMLINK+="android_adb", MODE="0666", OWNER="**user*"
<p> 

Rearancarmos el servicio udev y paramos el servicio adb
**service udev restart**<p>
**kill-server**<p>