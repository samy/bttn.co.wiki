- Une carte ESP32, ou toute autre carte compatible Arduino et WiFi (j'ai utilisé le [uPesy ESP32 Wroom DevKit](https://upesy.com/products/upesy-esp32-wroom-devkit-board))
- Un bouton poussoir (n'importe quel modèle peut convenir mais c'est ici un [EG START](https://www.amazon.fr/gp/product/B01MSNXLN0/) qui a été retenu
- Une LED pour indiquer que le bouton a été enfoncé (ici on utilise celle du bouton)
- Un câble USB (pour alimenter et programmer le boitier). Il existe d'ailleurs des [câbles à angle droit](https://www.amazon.fr/gp/product/B071YMDNQN) qui sont très pratiques !

Concernant la LED, celle qui est inclue dans le bouton est vraiment trop faible, j'ai donc utilisé une [LED blanche à 12.9 candelas, de chez Nichia](https://fr.rs-online.com/web/p/led/7133942).
<p align="center">
  <img width="250" src="https://user-images.githubusercontent.com/1282106/150688128-fbac1c43-a632-424c-971c-7bf3bb4adf4f.png">
</p>

# ESP32
![](https://circuits4you.com/wp-content/uploads/2018/12/ESP32-Pinout.jpg)

ESP32 Wroom32 DevKit has total 25 GPIOs out of that few pins are Input only Pins,

## Input Only Pins

* GPIO 34
* GPIO 35
* GPIO 36
* GPIO 39
Not all pins have input pullup, you need external pullup on these pins when using as input pullup.

## Pins with internal pull up INPUT_PULLUP

* GPIO14
* GPIO16
* GPIO17
* GPIO18
* GPIO19
* GPIO21
* GPIO22
* GPIO23
## Pins without internal pull up

* GPIO13
* GPIO25
* GPIO26
* GPIO27
* GPIO32
* GPIO33