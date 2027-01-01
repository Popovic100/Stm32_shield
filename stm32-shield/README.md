# STM32 Shield: USB-UART, CAN, Ethernet i kamera

Četvoroslojna štampana ploča koja proširuje STM32 razvojnu ploču komunikacionim interfejsima, konektorom za kameru i priključcima za dodatne module. Projektovana je u Altium Designer-u, a integritet napajanja i signala proveren je simulacijama u Ansys SIwave-u.

![3D prikaz ploče](slike/render.png)

> Repozitorijum služi za prikaz projekta. Šema, layout i proizvodni fajlovi nisu javni.

## Šta se nalazi na ploči

| Celina | Opis |
|---|---|
| **USB-UART** | FT232RL konvertor, mini USB konektor, LED indikatori za prijem i slanje |
| **CAN** | SN65HVD230 primopredajnik, terminacija se uključuje džamperom |
| **Ethernet** | RJ45 konektor, diferencijalni parovi TX± i RX± sa terminacionim otpornicima |
| **Kamera** | 8-bitna paralelna magistrala, VSYNC, HSYNC, PCLK i XCLK, podešavanje preko I2C |
| **Shuttle click 1 i 2** | dva konektora za dodatne module: SPI, I2C, UART i GPIO |
| **Napajanje** | ulaz Vin sa zaštitom od pogrešnog polariteta i filtriranjem |
| **Testne tačke** | dve GND tačke za lakše merenje |

## Blok dijagram

![Blok dijagram](slike/blok_dijagram.png)

## Štampana ploča

- Dimenzije: 120 × 80 mm
- Broj slojeva: 4, materijal FR-4

| Sloj | Namena |
|---|---|
| Top | signali |
| Unutrašnji 1 | neprekidna masa (GND) |
| Unutrašnji 2 | napajanje 3.3 V |
| Bottom | signali |

Komponente su grupisane po celinama, a svaka je smeštena uz svoj konektor da bi osetljive veze bile kratke. Diferencijalni parovi su vođeni sa što manje prelaza između slojeva, a blokirajući kondenzatori su postavljeni blizu integrisanih kola.

## Simulacije

### Pad napona (DC IR Drop)

Potrošači su modelovani strujama od 20 do 30 mA.

| Mreža | Najveći pad napona | Najveća gustina struje |
|---|---|---|
| 3.3 V | 0.167 mV | 1.55 A/mm² |
| 5 V | 4.224 mV | 2.98 A/mm² |

Sve grane su unutar zadate tolerancije od ±5 %.

![Power tree za 3.3 V](slike/power_tree_3v3.png)

![Power tree za 5 V](slike/power_tree_5v.png)

Raspodela struje na sloju od 3.3 V:

![Gustina struje na sloju od 3.3 V](slike/gustina_struje_3v3.png)

### Impedansa (TDR)

| Par | Cilj | Rezultat |
|---|---|---|
| USB D± | 90 Ω | od 88.96 do 90.03 Ω |
| Ethernet TX± | 100 Ω | ustaljuje se na oko 50.5 Ω |
| Ethernet RX± | 100 Ω | ustaljuje se na oko 50.5 Ω |

USB par je dobro prilagođen. Kod Etherneta simulirana vrednost odstupa od cilja, pa je to glavna stavka za sledeću reviziju.

![TDR za USB](slike/tdr_usb.png)

![TDR za Ethernet TX](slike/tdr_ethernet_tx.png)

### Dijagram oka

| Interfejs | Brzina u simulaciji | Visina oka | Džiter (P2P) |
|---|---|---|---|
| USB | 480 Mbps | 399.24 mV | 8.3 ps |
| Ethernet TX | 100 Mbps | 660.42 mV | 80 ps |
| Ethernet RX | 100 Mbps | 661.30 mV | 80 ps |

USB je simuliran na 480 Mbps, što je znatno stroži uslov od stvarnog rada, jer FT232RL radi na 12 Mbps (USB Full Speed). Pobuda je idealizovan PRBS izvor, bez IBIS modela.

![Dijagram oka za USB](slike/eye_usb.png)

![Dijagram oka za Ethernet TX](slike/eye_ethernet_tx.png)

## Alati

- Altium Designer: šema i layout
- Ansys SIwave: DC IR Drop, TDR i dijagram oka

**Autori:** Aleksandar Popović

## Autorska prava

© 2027 Aleksandar Popović. Sva prava zadržana.

Sadržaj je objavljen samo radi prikaza. Kopiranje, izmena i proizvodnja ploče nisu dozvoljeni bez pisane saglasnosti autora.
