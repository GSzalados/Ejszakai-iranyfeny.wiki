## Tartalomjegyzék:
1. Feladat
2. A feladat megoldására kitalált koncepció
3. Hardware specifikáció
4. Felhasznált elemek
5. Szoftver specifikáció
6. Bekötési rajz
7. Python kód
8. Pár kép a kész projektről
9. Felmerült problémák
10. Továbbfejlesztési ötletek

## 1. Feladat:
Egy rendszer megtervezése és megépítése amit egy mikrokontroller vezérel (RaspberryPi, Arduino stb.). 

## 2. Koncepció:
Egy RaspberryPi által vezérelt LED sor ami egy mozgásérzékelő hatására kapcsolódik fel, ha a fényerő 2 Lux alá esik (nagyjából sötétedés). A fény 10 másodpercig kitart utána pedig lekapcsol. A LED szalag az évszaknak előre definiált színben világít. (Tél - kék, Tavasz - zöld, Nyár - piros, Ősz - narancssárga)

## 3. Hardware Specifikáció:
> Raspberry Pi 4 model B

- Broadcom BCM2711, quad-core Cortex-A72 (ARM v8) 64-bit SoC @ 1.5GHz
- dual-band 2.4 GHz és  5GHz wireless LAN / Bluetooth 5.0/BLE,
- LPDDR4 RAM 1GB

![](https://www.rpibolt.hu/img/15922/RPI-PI4B1GB/485x350/RPI-PI4B1GB.jpg?time=1574694398)  

> Hivatalos 5.1V 3A USB-C tápegység 

![](https://www.rpibolt.hu/img/15922/RPI-SC0213/485x350/RPI-SC0213.jpg?time=1573810861)

## 4. Felhasznált elemek:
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

## 5. Szoftver specifikáció:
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

> Én statikus IP-t állítottam az eszköznek: 192.168.0.20, de az elején DHCP-ről kapta illetve WiFi-vel is működik, talán ez a legkényelmesebb módja a további csatlakozáshoz.

## 6. Bekötési rajz:

Fényérzékelő bekötése:
* VIN - PIN 17 - 3V
* GND - PIN 9 - Ground
* SDA - PIN 3 - SDA BCM 2
* SCL - PIN 5 - SCL BCM 3

Mozgásérzékelő bekötése:
* +5V - PIN 2 - 5V
* OUT (Jel) - PIN 26 - GPIO 7
* GND - PIN 33 - Ground

LED szalag bekötése:
* Green - PIN 15 - GPIO 22 
* Red - PIN 11 - GPIO 17
* Blue - PIN 18 - GPIO 24



***


![](http://www.kepfeltoltes.eu/images/2019/12/01/587rajz.png)


## 7. Python kód:

- Importáltam a könyvtárakat és létrehoztam a kommunikációs csatornákat

```
import time 	
import board	
import busio	
import adafruit_tsl2591	
import pigpio	

i2c = busio.I2C(board.SCL, board.SDA) 
sensor = adafruit_tsl2591.TSL2591(i2c)

import RPi.GPIO as GPIO	
GPIO.setmode(GPIO.BCM)

from datetime import datetime
dateTimeObj = datetime.now()
```

- Mozgásérzékelő PIN és trigger jel definiálás


```
PIR_PIN = 7	
GPIO.setup(PIR_PIN, GPIO.IN)	
GPIO.add_event_detect(PIR_PIN, GPIO.RISING)
```

- LED szalag RGB kiosztása és PIN-ek definiálása

```
RED_PIN   = 17	
GREEN_PIN = 22
BLUE_PIN  = 24
```

- Létrehoztam 4 tömböt amiben a hónapokat jelképezik a számok

```
tel = [12,1,2]
tavasz = [3,4,5]
nyar = [6,7,8]
osz = [9,10,11]
```
- A dátumból kiszedtem a hónapot és ez alapján 4 különböző színt definiáltam a LED számára, az a szín fog a színt fogja kapni a LED amelyik hónapot éppen írjuk

```
if dateTimeObj.month in tel:
	bright = 255 
	r = 0.0
	g = 0.0
	b = 255.0
elif dateTimeObj.month in tavasz:
	bright = 255
	r = 0.0
	g = 128.0
	b = 0.0
elif dateTimeObj.month in nyar:
	bright = 255
	r = 255.0
	g = 0.0
	b = 0.0	
elif dateTimeObj.month in osz:
	bright = 255
	r = 255.0
	g = 165.0
	b = 0.0	
else:
	nothing
```

- Létrehoztam a setLights függvényt ami kiszámolja és beállítja a "brightness" és az RGB értékek alapján a 

```
pi = pigpio.pi()

def setLights(pin, brightness):
	realBrightness = int(int(brightness) * (float(bright) / 255.0))
	pi.set_PWM_dutycycle(pin, realBrightness)
```
- És végre a látványos rész, egy ciklus fut egészen amíg meg nem szakítjuk. A while cikluson belül lekérdezzük a fényérzékelő szenzor értékét és ki is írja az adott luxot, ez nem fontos, de a fejlesztésnél hasznos volt. A késleltetés 1 másodperc. Ha a fényerő 2 lux alá esik -nagyjából sötétedés, de ez opcionális, hogy hol húzzuk meg a határt- akkor kiírja, hogy "Sotet van" -szintén fejlesztés szempontjából volt érdekes- és lekérdezi a mozgásérzékelőt. Ha a mozgásérzékelő triggerelve van azaz, mozgást érzékel, akkor a már fent említett setLights függvénnyel és a hónapok kombinációjával beállításra kerül a szín.
10 seces késleltetés után vissza állnak a nulla értékek és kvázi lekapcsol a LED szalag. A try-except funkciót azért építettem bele, mert ha 10 sec alatt valami miatt megszakadt a számláló, akkor a LED-ek nem jutottak el a "lekapcsolási" fázisba, de erről majd a felmerült problémáknál bővebben. A print funkciók zöme a fejlesztés miatt került bele, hogy valamilyen visszajelzést kapjak arról, hogy mi történik éppen. Nem vettem ki őket, mert ha tovább szeretném vinni a fejlesztést akkor egyszerűbb belenyúlni.
 
```	
while True:
	lux = sensor.lux
	print(lux)
	time.sleep(1.0)
	if lux < 2:
		print('Sotet van')
		if GPIO.event_detected(PIR_PIN):
			setLights(RED_PIN, r)
			setLights(GREEN_PIN, g)
			setLights(BLUE_PIN, b)
				
			try:
				time.sleep(10.5)
				setLights(RED_PIN, 0)
				setLights(GREEN_PIN, 0)
				setLights(BLUE_PIN, 0)
				
			except KeyboardInterrupt:
				setLights(RED_PIN, 0)
				setLights(GREEN_PIN, 0)
				setLights(BLUE_PIN, 0)
		else:
			print('Nincs mozgas')
```


***

![](http://www.kepfeltoltes.eu/images/2019/12/02/809python_code.png)

- A kép azt hivatott illusztrálni, hogy nagyjából mi zajlik a Terminálon, mikor fut a program. Ahogy látszik az elején 136 Lux-ot érzékel a szenzor, ezután letakartam a szenzort és beesett az érték 2 alá viszont nem történt mozgás. A képen ez látszik a 2 Lux alatti értékből, a "Sotet van" illetve "Nincs mozgas" kombinációból. Mikor csak Lux érték és "Sotet van" kombinációt látunk, akkor mozgás történt, felkapcsolt a LED és 10 másodpercig kitartott. A kódnál említettem, hogy voltak további kiíratások számomra, hogy a fejlesztés könnyebb legyen, itt is ezeket látjátok.

## 8. Felmerült akadályok:
- A Raspbian OS SD kártyára varázsolása, mivel nem volt elég formázni a kártyát
  - Flashelni kellett Win32DiskImager nevű programmal

- Mivel headless módon használtam a Raspberryt, így SSH-t használtam a csatlakozáshoz 
  - Az SD kártyára létre kell hozni egy SSH.txt nevű üres fájlt, ez engedélyezi a csatlakozást
  - Rákötöttem az itthoni routeremre és DHCP-ről kapott egy IP címet ezt ARP táblából megszereztem és Putty-tyal csatlakoztam a csodálatosan biztonságos alapértelmezett felhasználó és jelszó kombóval.

- i2C csatlakozás engedélyezése
  - sudo raspi-config
  - Advanced Options
  - Enable I2C
  - Reboot (sudo reboot)

- sudo moduleok telepítése, ezt már fentebb említettem

- Maga az eszközök és hozzátartozó alkatrészek megrendelése
  - Nagyon alaposan megtervezendő az elején, de tapasztalat hiányában nem volt rá lehetőségem, szóval így maradt az az út, hogy 4-5 alkalommal rendeltem külön az eszközöket

- sudo pigpiod module nem indult el a Raspberry bootolása után és ez miatt nem működött a rendszer
  - ezt a modulet automatikusan be kell töltetni boot után mégpedig ezzel a paranccsal: sudo systemctl enable pigpiod

- Belefutottam olyan hibába, hogy a Python-ban működött az adott szenzor egy parancsa, de Python3-ban nem futott le, viszont a másik szenzorhoz szükség volt, hogy Python3-ban fusson
  - Többször is átstrukturáltam és más paranccsal vagy Libraryval dolgoztam adott esetben


## 9. Képek:

![](http://www.kepfeltoltes.eu/images/2019/12/02/260IMG_1912.jpeg)

***

![](http://www.kepfeltoltes.eu/images/2019/12/02/703IMG_1914.jpeg)

***

![](http://www.kepfeltoltes.eu/images/2019/12/02/105IMG_1915.jpeg)

***

![](http://www.kepfeltoltes.eu/images/2019/12/02/823IMG_1916.jpeg)

## 10. Fejlesztési ötletek:
- Sötétedési adatok gyűjtése adatbázisba
- Távirányító felprogramozása