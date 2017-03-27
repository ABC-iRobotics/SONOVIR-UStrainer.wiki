Data transmission between US probe and PC uses a serial interface - with USB/Serial conversion.
 
#Serial port parameters


A soros port paraméterei:
COM1...n, Baud rate=115200, Data bits=8, none Parity,  Stop bits=1
A COMport címe változhat ezt mindég detektálni kell.
 
Protokoll:
Az adatfolyam stringként kerül továbbításra a pc. felé.
A string szerkezete:
Az adatok egymás után folyamatosan áramlanak blokkokban  spaceszekkel elválasztva egymástól.
 
Blokkok:
1.-blokk= On vagy Off
               On= a dőlésszögmérő kalibrált
               Off= a dőlésszögmérő nem kalibrált
2.-Blokk= space _
 
3.-Blokk= dőlésszögmérő elfordulási szögeit tartalmazza fokokban, érték 
tartománya, 0-179.-ig
4.-Blokk= space _
 
5.-Blokk= dőlésszögmérő oldalra dőlés szögeit tartalmazza.
6.-Blokk= space _
 
7.-Blokk= dőlésszögmérő oldalra dőlés szögeit tartalmazza.
8.-Blokk= space _
 
9.-Blokk= Az RFID gyári ID-ját tartalmazza, 8db Hexa szám formában, az az 16karakter hosszú.
10.-Blokk= space _
 
PÉLDA String:
on_158.02_15.32_53.12_e00401001a2eb17a_
utána kezdődik elölről a folyamat.
 
 
Négy parancsot képes értelmezni a pc. felől:

 A  parancsok végén a 0001 az eszköz címe, a 0001 transcuder címe.

1.-  Get ID 0001 

2.-  Get Status 0001 

3.-  Get Data 0001

4.-  Do Stop 0001

A (Get ID 0001) parancsra a transducer válasza a pc.-nek (US_Trainer). Ez a parancs alkalmas pl. a transcuder megtalálására az USB portok végig kérdezésével.

A  (Get Status 0001) parancsra a transducer válasza a pc.-nek 3 különböző lehet, attól függően hogy a transducer éppen melyik működési állapotában van. Első válasz (Calibrating),  második (STOP),  és a harmadik (DataSending).

(Get Data 0001) parancsra a transducer elkezdi küldeni az adatokat a pc.-nek.

(Do Stop 0001) parancsra értelemszerűen az adatküldést felfüggeszti, és stop állapotba kerül.

# Finding transducer

# Receiving data

# Possible signals