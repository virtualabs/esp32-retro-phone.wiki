Conversion de deux téléphones S63 en interphones WiFi
=====================================================


Préparation du téléphone
------------------------

### Démontage du téléphone


### Retrait des composants


Modification de la carte ESP32-Lyrat-Mini
-----------------------------------------

### Modification de l'entrée microphone pour accepter un micro externe

Dans la conception d'origine de la *board* Esp32-Lyrat-Mini version 1.2, il n'y a pas de moyen prévu pour connecter un microphone externe. Pour ce faire, il faut apporter quelques modifications au schéma électronique de celle-ci:

<img src="https://github.com/virtualabs/esp32-retro-phone/blob/main/doc/photos/esp32-mic-hack-schematic.png" width="500px">



### Soudure des fils du haut-parleur


### Modification pour alimenter la carte avec un seul câble USB


Modification du combiné du téléphone
------------------------------------

### Retrait du microphone d'origine


### Installation d'un module MAX9814


### Connexion à la platine




