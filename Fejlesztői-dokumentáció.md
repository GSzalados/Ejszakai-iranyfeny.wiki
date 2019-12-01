## Tartalomjegyzék:
1. Feladatleírás
2. A feladat megoldására kitalált koncepció
3. Hardware specifikáció
4. Felhasznált elemek
5. Szoftver specifikáció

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

> Hivatalos 5.1V 3A USB-C tápegység 

![](https://www.rpibolt.hu/img/15922/RPI-SC0213/485x350/RPI-SC0213.jpg?time=1573810861)

## Felhasznált elemek:
> Adafruit TSL2591 Lux szenzor (fényérzékelő):
- Közvetlenül csatlakoztatható a Raspberry PI 3.3V-os jelszinten működő i2c interfészéhez.

![](https://www.rpibolt.hu/img/15922/ADA-1980_altpic_1/ADA-1980_altpic_1.jpg?time=1571383371)

> PIR mozgásérzékelő szenzor:

![](https://www.rpibolt.hu/img/15922/RPI-641616_altpic_1/RPI-641616_altpic_1.jpg?time=1570976433)

- Ez az 5V-os “Passive Infra Red” érzékelő közvetlenül csatlakoztatható a Raspberry PI-hez.
- Szenzor bekötése:

![](https://lh6.googleusercontent.com/qPWBm3Gawf0qiEiMmZ5--6yjjIDuHPS0X0trWDDBJhrabRZCmj5ikMNVXLIpbR9ccUctlLemtlqllwlXPk6SD1BQCALeF2L4vk9UHl_b9paUDOCDmrc1hNaBRQ-SFb4rCB8pswq0)


> Jumper kábelek:
- ANYA-ANYA illetve APA-ANYA formátumban

![](https://www.rpibolt.hu/img/15922/RPI-206310/485x350/RPI-206310.jpg?time=1573641443)

> 400 csatlakozós próbapanel:

![](https://www.rpibolt.hu/img/15922/RPI-113066/485x350/RPI-113066.jpg?time=1570976433)

> A285 flexi-strip kültéri RGB LED szalag:
- Amit egy 12V-os külső tápegység lát el energiával, mivel a Raspberry maximális kimenete 5V
- A vezérléshez N csatornás tranzisztorokat használtam (IRLB8743PBF)
- A kábelcsatlakozásokat Wago-val oldottam meg

![](https://malnapc.cdn.shoprenter.hu/custom/malnapc/image/cache/w640h480wt1/images/285-00.jpg?lastmod=1572342267.1566830224)

## Szoftver specifikáció:
- A használt operációs rendszer:
  - Raspbian OS
  - Raspbian GNU/Linux
  - Release: 10
  - Codename: buster
- A programozást python3-ban végeztem (ez fontos a felmerült problémák résznél bővebben...)
- Az SD kártya "imagelése" Win32DiskImagerrel történt
- Raspbianra telepített kiegészítő modulok:
  - Első sorban a frissítések: sudo apt-get update
  - Általában a sudo install pip3 XYZ paranccsal telepíthetőek a szükséges modulok    
  - Adafruit-Blinka                  3.0.0
  - adafruit-circuitpython-tsl2591   1.1.3
  - Adafruit-PlatformDetect          1.3.4
  - Adafruit-PureIO                  0.2.3
  - board                            0.0.0.
  - ipykernel                        4.9.0
  - ipython                          5.8.0
  - ipython-genutils                 0.2.0
  - piglow                           1.2.4
  - pigpio                           1.44
  - pip                              18.1
  - psutil                           5.5.1
  - python-apt                       1.8.4
  - python-dateutil                  2.7.3
  - RPi.GPIO                         0.7.0
  - ssh-import-id                    5.7


