# Tartalomjegyzék


***

1. Összeszerelési útmutató
2. Csatlakozás az eszközre
3. Program elindítása

***

# 1. Összeszerelési útmutató:
Ha megvan az összes alkatrész a következő rajz illetve leírás alapján össze kell rakni az eszközt:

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

Ezek után bedugjuk a Raspberrybe a hálózati kábelt.

Már csak a tápcsatlakozók vannak hátra egy a LED-nek egy a gépnek. A csatlakozók típusából egyértelmű, hogy a Raspberry kapja az USB-C csatlakozóval rendelkező tápot a LED pedig a kerek 12V-os "dugasztápot"


# 2. Csatlakozás az eszközhöz:

- Várjuk meg míg az eszköz bebootol és életképes lesz a hálózat rajta (kb. 1 perc)
- Szükségünk lesz az eszköz IP címére, amit a saját routerünk DHCP listájából kaphatunk meg. Vagy ha Windows környezetben dolgozunk arp -a paranccsal a CMD-ben 
- Szükségünk lesz Putty-ra vagy bármilyen Terminál programra
- Válasszuk az ssh kapcsolatot és írjuk be az IP címet a csatlakozáshoz:

![](http://www.kepfeltoltes.eu/images/2019/12/03/763K_pkiv_g_s.png)



# 3. Program futtatása:

- Bejelentkezünk az alapértelmezett felhasználó és jelszó kombinációval
  - Felhasználó: pi
  - Jelszó: raspberry
- Ezek után már csak be kell írnunk a konzolba: python3 code.py
- Szakíthatjuk a kapcsolatot az eszközzel és az áramtalanításig ez így ilyen formában működő
- Fejlesztés alatt van, hogy elég legyen bekapcsolni az eszközt automatikusan futtassa a kódot.

![](http://www.kepfeltoltes.eu/images/2019/12/02/809python_code.png)

