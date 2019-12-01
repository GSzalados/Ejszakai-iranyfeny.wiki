## Tartalomjegyzék:
1. Feladatleírás
2. A feladat megoldására kitalált koncepció
3. Hardware specifikáció
4. Felhasznált elemek

## Feladat:
Egy rendszer megtervezése és megépítése amit egy mikrokontroller vezérel (RaspberryPi, Arduino stb.). 

## Koncepció:
Egy RaspberryPi által vezérelt LED sor ami egy mozgásérzékelő hatására kapcsolódik fel, ha a fényerő 2 Lux alá esik (nagyjából sötétedés). A fény 10 másodpercig kitart utána pedig lekapcsol. A LED szalag az évszaknak előre definiált színben világít. (Tél - kék, Tavasz - zöld, Nyár - piros, Ősz - narancssárga)

## Hardware Specifikáció:
> Raspberry Pi 4 model B

- Broadcom BCM2711, quad-core Cortex-A72 (ARM v8) 64-bit SoC @ 1.5GHz
- dual-band 2.4 GHz és  5GHz wireless LAN / Bluetooth 5.0/BLE,
- LPDDR4 RAM 1GB

![](https://www.rpibolt.hu/img/15922/RPI-PI4B1GB/485x350/RPI-PI4B1GB.jpg?time=1574694398)  

## Felhasznált elemek:
> Adafruit TSL2591 Lux szenzor (fényérzékelő)
- Közvetlenül csatlakoztatható a Raspberry PI 3.3V-os jelszinten működő i2c interfészéhez.

![](https://www.rpibolt.hu/img/15922/ADA-1980_altpic_1/ADA-1980_altpic_1.jpg?time=1571383371)

> PIR mozgásérzékelő szenzor

![](https://www.rpibolt.hu/img/15922/RPI-641616_altpic_1/RPI-641616_altpic_1.jpg?time=1570976433)

- Ez az 5V-os “Passive Infra Red” érzékelő közvetlenül csatlakoztatható a Raspberry PI-hez.
- Szenzor bekötése:

![](https://lh6.googleusercontent.com/qPWBm3Gawf0qiEiMmZ5--6yjjIDuHPS0X0trWDDBJhrabRZCmj5ikMNVXLIpbR9ccUctlLemtlqllwlXPk6SD1BQCALeF2L4vk9UHl_b9paUDOCDmrc1hNaBRQ-SFb4rCB8pswq0)