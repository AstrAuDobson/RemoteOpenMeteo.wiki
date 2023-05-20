# Matériel :
- carte arduino D1 mini + pcb minni : obligatoire si utilisation des 3D du boîtier fournis
- capteur bm280 ou bmp280 + DHT
- bouton poussoir
- écran oled 0,96"
- câbles dupont
- boîtier imprimé 3d

# Assemblage
L'écran et les capteurs (bme280 ou bmp280) se connectent sur les pins SDA/SCL de la carte arduino : SDA = D2, SCL = D1
Dans le cas de l'utilisation d'un DHT, vous pouvez connecter la pin Data sur la pin D7 de la carte arduino

Souder la carte D1 mini sur la carte PCB mini, connecter les capteurs comme indiqué précédemment.

![ROM_cablage](https://github.com/AstrAuDobson/RemoteOpenMeteo/assets/108142120/c525537e-23f5-40a3-8603-27489dd5fcf8)
