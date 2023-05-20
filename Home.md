# Matériel
- carte arduino D1 mini + pcb minni : obligatoire si utilisation des 3D du boîtier fourni
- capteur bme280 ou bmp280 + DHT
- bouton poussoir
- écran oled 0,96" i2c
- câbles dupont
- boîtier imprimé 3d

# Assemblage
L'écran et les capteurs (bme280 ou bmp280) se connectent sur les pins SDA/SCL de la carte arduino : SDA = D2, SCL = D1
Dans le cas de l'utilisation d'un DHT, vous pouvez connecter la pin Data sur la pin D7 de la carte arduino

Souder la carte D1 mini sur la carte PCB mini, connecter les capteurs comme indiqué précédemment.

![ROM_cablage](https://github.com/AstrAuDobson/RemoteOpenMeteo/assets/108142120/c525537e-23f5-40a3-8603-27489dd5fcf8)


# Firmware :
Dans l'environnement de développement arduino IDE, ajouter les bibliothèques suivantes :
Adafruit BME280 library
 ou
Adafruit BMP280 library et DHT sensor library
(ces bibliothèques sont directement disponibles de puis le gestionnaire de bibliothèque.)

Pour ajouter la bibliothèque ROM, aller dans "sketch/include library/ Add .ZIP library" et ouvrez le zip ROM_V1_LIB.zip.

Dans "Fichier/Examples", il est possible maintenant d'ouvrir le code correspondant à votre montage 
![ROM_V1_lib_install](https://github.com/AstrAuDobson/RemoteOpenMeteo/assets/108142120/e83291f5-4dec-4d01-b6e4-0823d554b7b8)


Renseigner les pins associées au bouton et au cpateur DHT si utilisé
![ROM_V1_pins](https://github.com/AstrAuDobson/RemoteOpenMeteo/assets/108142120/a7de3ce0-5d4d-4f59-b730-342497444e07)


Téléverser le code sur la carte. 
<b>Attention :</b> le bouton sert allumer/éteindre l'écran pour limiter la pollution lumineuse de celui-ci.

# Driver ASCOM
Installer le driver Ascom  : "Remote Open Meteo setup.exe"


# Utilisation
Dans N.I.N.A, aller dans "Weather" et sélectionner "Remote Open Meteo" puis dans paramètres, sélectionner le port COM auquel est relié la station
![ROM_V1_nina](https://github.com/AstrAuDobson/RemoteOpenMeteo/assets/108142120/44f03465-ec4e-4a96-8b99-27a73e8df978)

Appuyer sur "Connecter"
