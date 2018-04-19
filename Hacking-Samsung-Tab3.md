Puedes seguir las instrucciones de instalación de LineageOS o el siguiente video, yo he seguido el video y he sucumbido a el sistema inoperativo de las ventanas. He de reconocer que para esto sirve :(

***
1. Descargamos imagen de la Samsung de [TWRP Recovery](https://twrp.me/Devices/)<p>
[Imagen Samsung Tab 3](https://eu.dl.twrp.me/lt02ltetmo/twrp-3.1.1-0-lt02ltetmo.img.tar.html)
2. Descargamos programa [Odin](https://odindownload.com/)
3. Abrimos Odin y cargamos la imagen. <p>




***

# Siguiendo las instrucciones de [LineageOS](https://wiki.lineageos.org/devices/lt02ltespr)
## Programas instalados:<p>
&emsp;**`# apt install adb`**<p>
&emsp;**`# apt install heimdall-flash heimdall-flash-frontend`**<p>
## Imagen
Nos descargamos la imagen desde [LineageOS Samsung Tab 3 7.0](https://download.lineageos.org/lt02ltespr) y seguimos las [instrucciones de instalación](https://wiki.lineageos.org/devices/lt02ltespr/install).

## Configuración Android Debug Bridge - adb <p>
Android debug bridge herramienta de desarrollo que permite la comunicación entre un dispositivo android y el ordenador.<p>
Antes de hacer cualquier cosa debemos configurar nuestro dispositivo en modo depurador USB para ello en nuestra tablet vamos a: Ajestes -> Acerca del dispositivo -> Numero de compilación <p>
Después debemos poner el dispositivo en modo BootLoader, con el dispositivo apagado,presionar Home+Volumen - +Apagado/Encendido simultáneamente. 
tocamos las veces necesarias para ponee el dispositivo en modo USB depurador ( es indicado en la pantalla ).<p>
Ahora podemos conectar la tablet al ordenador. A continuación ejecutaremos adb en un terminal. <p>
&emsp;**`# adb devices`**

Cuando conectamos el dispositivo al ordenador, con el comando **lsusb** o **dmesg* el id del usb, de la información obtenida nos quedamos con **idVendor=**.<p>
En la mayoría de los sistemas, ya viene instalado android-udev-rules. Puedes comprobarlo en: 

&emsp;**`# /lib/udev/rules.d/51-android.rules`**

En el caso de no ser así, creamos el siguiente fichero con el contenido indicado:<p>
Nota: podemos descargarlo de [GitHub](https://github.com/M0Rf30/android-udev-rules.git)<p>
&emsp;**`# vi /etc/udev/rules.d/51-android.rules`**


> SUBSYSTEM=="usb", ATTRS{idVendor}=="**numero_idVender**", SYMLINK+="android_adb", MODE="0666", OWNER="**user*"
<p> 

Creamos copiamos el fichero adroid-udev.conf en el directorio indicado:<p>

&emsp;**`# mkdir -p /usr/lib/sysusers.d/ && cp android-udev.conf /usr/lib/sysusers.d/`**<p>
&emsp;**`# groupadd adbusers`**<p>
&emsp;**`# usermod -a -G adbusers $(whoami)`**<p>

Creamos fichero:<p>
&emsp;**`$ ~/.android/adb_usb.ini`**<p>


> `# ANDROID 3RD PARTY USB VENDOR ID LIST -- DO NOT EDIT.`<p>
> `# USE 'android update adb' TO GENERATE.`<p>
> `# 1 USB VENDOR ID PER LINE.`<p>
**`0xidVendedor`**<p>
<p>

Rearancarmos el servicio udev y paramos el servicio adb<p>
&emsp;**`# udevadm control --reload-rules`**<p>
&emsp;**`# service udev restart`** o &emsp;**`# systemctl restart systemd-udevd.service`**<p> 
&emsp;**`# adb kill-server`**<p>
&emsp;**`$ adb devices`**<p>


## Usando Odin para la ROM
Todo lo anterior si tienes suerte y ves el dispositivo genial, sino usas Odin, solo para windows. WTF!
Abrir odin como administrador.

## Referencias
git clone https://github.com/M0Rf30/android-udev-rules.git