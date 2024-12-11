## Šta je PICkit3?
PICkit3 je alat razvijen od strane Microchip Technology za programiranje i dibagovanje PIC mikrokontrolera. To je jeftin i praktičan uređaj koji omogućava korisnicima da direktno prenesu kod na mikrokontroler i testiraju njegov rad. Koristi se za razvoj i održavanje ugrađenih sistema baziranih na PIC mikrokontrolerima.

## Zašto koristiti PICkit3?
* Jednostavno povezivanje: Pruža lakoću u programiranju mikrokontrolera preko ICSP (In-Circuit Serial Programming) interfejsa.
* Dibagovanje u realnom vremenu: Omogućava praćenje rada programa dok se izvodi na mikrokontroleru.
* Podrška za različite uređaje: Kompatibilan je s velikim brojem PIC mikrokontrolera i dsPIC digitalnih signalnih kontrolera.


***

## Pinovi na PICkit3 uređaju

PICkit3 ima 5 pinova koji se povezuju sa mikrokontrolerom:

* VPP/MCLR: Koristi se za resetovanje mikrokontrolera i za postavljanje uređaja u režim programiranja.
* VDD: Napajanje mikrokontrolera.
* GND: Uzemljenje.
* PGD (Program Data): Linija za serijski prenos podataka između programatora i mikrokontrolera.
* PGC (Program Clock): Generiše serijske klok impulse potrebne za ICSP.

***

## ICSP (In-Circuit Serial Programming)
ICSP je ključni interfejs koji omogućava programiranje mikrokontrolera dok je povezan u svom okruženju (npr. na razvojnoj ploči ili ugrađenom sistemu). Bitne karakteristike ICSP-a:
* Minimalno okruženje: Zahtjeva samo nekoliko pinova za programiranje (PGC, PGD, VPP/MCLR, VDD, GND).
* Fleksibilnost: Omogućava korisnicima da ažuriraju kod bez skidanja mikrokontrolera sa ploče.
* Efikasnost: Štedi vrijeme tokom razvoja i testiranja.


***

## Interferencija signala između PGC i PGD linija
Signali PGC i PGD su kritični za ICSP, ali mogu doći do interferencije usljed:

* Šuma u signalima: Visoka frekvencija može izazvati smetnje između linija.
* Kapacitivnog sprezanja: Blizina vodiča može uzrokovati nepoželjne kapacitivne efekte.

Kako izbjeći interferenciju?
Decoupling kondenzatori: Postaviti ih između PGD i uzemljenja i PGC i uzemljenja.

**Važno je za napomenuti da se usljed ovog problema mijenja osnovna konfiguracija mikrokontrolera. Za dodatne informacije o načinu povezivanja ICSP PGC i ICSP PGD pinova pogledati [ovaj link.](http://www.embedinc.com/picprg/icsp.htm)**


***

## Povezivanje PICkit3 sa mikrokontrolerom
PICkit3 se povezuje sa mikrokontrolerom preko ICSP zaglavlja, najčešće sa 5 ili 6 pinova. Povezivanje se vrši na sledeći način:

* VPP/MCLR: Spojiti na odgovarajući MCLR pin mikrokontrolera.
* VDD: Spojiti na VDD mikrokontrolera.
* GND: Spojiti na GND mikrokontrolera.
* PGD: Spojiti na program data pin.
* PGC: Spojiti na program clock pin.

Napomena: Uvijek provjeriti dokumentaciju mikrokontrolera za tačne ICSP pinove.


![PICKit3-Pinout](https://github.com/user-attachments/assets/2f185c74-5a5a-4137-90cb-9baeaa6db11d)
