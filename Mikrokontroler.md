# **Uvod u PIC24FJ64GA702 Mikrokontroler**
PIC24FJ64GA702 je 16-bitni mikrokontroler kompanije Microchip, poznat po svojoj niskoj potrošnji energije i pouzdanim performansama. Ovaj model ima 64KB Fleš memorije i 8KB SRAM-a, što ga čini pogodnim za širok spektar ugrađenih aplikacija. Zbog svojih ugrađenih digitalnih signalnih mogućnosti (DSP) i podrške za različite komunikacione protokole kao što su UART, SPI, i I²C, koristi se u projektima koji zahtjevaju efikasnu obradu podataka i komunikaciju između uređaja.

![download](https://github.com/user-attachments/assets/b89ba314-f144-4a64-bbbe-bc87bb6bac31)


## Ključne Karakteristike

**Memorija i Procesiranje**

* Fleš memorija: 64KB za skladištenje programa
* SRAM: 8KB za podatke tokom rada
* Brzi 16-bitni CPU sa podrškom za DSP operacije
* Niska potrošnja energije, sa različitim režimima spavanja za optimizaciju potrošnje

**Komunikacioni Protokoli**

* UART, SPI, i I²C za fleksibilne opcije komunikacije
* USB 2.0 kompatibilnost (u zavisnosti od modela)
* Povezivanje sa raznim perifernim uređajima, poput senzora, displeja i drugih mikrokontrolera

## Osnovno povezivanje mikrokontrolera

**Napajanje:**

* VDD: Povezati na  +3.3V.
* VSS: Povezati na masu (GND).
* Potrebno je dodati 0.1μF i 10μF kondenzatore između VDD i VSS za stabilizaciju.

**Reset Pin:**

* MCLR: Povezati na +3.3V preko otpornika od 10kΩ za reset funkciju.

**Takt (Oscilator):**

* OSC1/OSC2: Priključiti eksterni kristal ako se koristi; inače konfigurisati internu frekvencu.

**Programiranje:**

* PGED/PGEC: Povezati sa ICSP programatorom za kodiranje i debugging.


![Screenshot 2024-11-26 113539](https://github.com/user-attachments/assets/cfbb6cad-3b5c-45d4-ab6f-3bdca32462b5)


**Ulazno/Izlazne Mogućnosti**

* Analogno-digitalni konvertor (ADC) sa rezolucijom od 10 bita
* Digitalno-analogni izlazi (DAC) za generisanje signala
* GPIO pinovi koji omogućavaju fleksibilne konfiguracije za različite aplikacije

## Alati za Programiranje i Razvoj

**Preporučeni softver za programiranje PIC24FJ64GA702 uključuje:**

* MPLAB X IDE: zvanično razvojno okruženje kompanije Microchip
* XC16 Compiler: kompajler za 16-bitne mikrokontrolere
* Pickit3 ili Pickit4: hardverski alati za programiranje i debugging mikrokontrolera

## Savjeti za Korišćenje i Debugging

* Provera napona: Uvek proverite napajanje i nivo napona pre nego što povežete mikrokontroler.
* Oscilator: U slučaju problema sa oscilatorom, proverite vrednost i stabilnost kristala.
* Greške u kodu: Koristite debugging alat u MPLAB X IDE za detektovanje grešaka u programskom kodu.

## Resursi i Dalja Literatura

**Za detaljnije informacije o hardverskim i softverskim specifikacijama PIC24FJ64GA702, preporučuje se sledeća dokumentacija:**

* [ Zvanična dokumentacija mikrokontrolera](https://ww1.microchip.com/downloads/aemDocuments/documents/MCU16/ProductDocuments/DataSheets/PIC24FJ256GA705-Family-Data-Sheet-DS30010118E.pdf)


