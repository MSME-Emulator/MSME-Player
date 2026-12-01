# MSME Player

[English](README.md) · **Nederlands**

**Speel klassieke fruitautomaten op je computer.**

MSME is een emulator voor Nederlandse en Engelse fruitautomaten. Hij bootst de echte hardware van de
kast na tot op chipniveau: de processor, de geluidschips, de rollen, lampen, displays en knoppen.
Het originele spelprogramma draait ongewijzigd, precies zoals het in de kast in het café of de
speelhal draaide.

De Player-editie opent een layout en laat je die spelen. Hij is gratis te gebruiken.

## Downloaden

Download de nieuwste versie van de **[Releases-pagina](https://github.com/MSME-Emulator/MSME-Player/releases/latest)**.

| Systeem | Bestand |
| --- | --- |
| Windows 10/11 (64-bit) | `MSME.Player-win-Setup.exe` |
| Linux (x64) | `MSME.Player.AppImage` |
| macOS, Apple silicon (M1 en nieuwer) | `MSME.Player-osx-arm64-Setup.pkg` |
| macOS, Intel | `MSME.Player-osx-x64-Setup.pkg` |

Liever niet installeren? Voor elk platform is er ook een `Portable.zip`. Een portable versie werkt
zichzelf niet bij.

### De eerste keer starten

MSME Player is nog niet digitaal ondertekend, dus je systeem waarschuwt één keer:

- **Windows:** "Windows heeft uw pc beschermd" → klik op **Meer info** → **Toch uitvoeren**.
- **macOS:** de app is "van een niet-geïdentificeerde ontwikkelaar". Klik met rechts op de app →
  **Open** → **Open**, of sta hem toe onder Systeeminstellingen → Privacy en beveiliging.
- **Linux:** maak de AppImage uitvoerbaar (`chmod +x MSME.Player.AppImage`) en start hem. Hij heeft
  FUSE 2 nodig (`libfuse2`).

### Updates

Een geïnstalleerde Player kijkt een paar seconden na het starten of er een nieuwe versie is. Is die
er, dan vraagt hij of je die wilt downloaden en opnieuw wilt starten; de opgeslagen stand van je kast
blijft bewaard. Je zet deze controle uit onder Instellingen → Updates.

## Een kast spelen

MSME Player opent een **layout**: de afbeelding van de kast met de rollen, lampen en knoppen. Hij leest:

- de eigen layouts van MSME (`.lay`);
- MFME-layouts (`.fml`, met het `.gam`-bestand ernaast);
- BFMulator-layouts (`.gam`, of een `.zip`).

De **ROM-bestanden** van de kast horen in dezelfde map als de layout. MSME Player bevat zelf geen
ROMs en geen layouts. De meters en het batterijgeheugen van de kast worden naast de layout opgeslagen,
zodat een kast zijn credits en instellingen onthoudt tussen sessies.

De app is er in het Nederlands en het Engels.

## Ondersteunde borden

MSME bootst het moederbord na, niet één bepaald spel, dus elke kast die op een ondersteund bord is
gebouwd kan draaien. Deze borden spelen nu:

| Fabrikant | Borden |
| --- | --- |
| Barcrest | MPU2, MPU3, MPU4, MPU4 Video, MPU5 |
| Bell-Fruit | Scorpion 1, Scorpion 2, Scorpion 4, Scorpion 5, System 83, System 85 |
| JPM | MPS2, System 5, System 80, Impact, SRU |
| Heber | Pluto 1, Pluto 5, Pluto 6 |
| Maygay | M1, Epoch, MV1 |
| ACE | System One, SP.ACE, ACE 8035 |
| Astra | IO3 |
| Project Coin | Proconn |
| Overig | ADP, Novomatic Z80, NSM MPU-95, Rouvoet, Rouvoet 68000, Summit Coin, Trident, Triple M, Unidesa |

Niet elk spel op een bord is al geprobeerd, en sommige kasten hebben extra instellingen of hardware
nodig waar nog aan gewerkt wordt. Draait een kast niet, open dan een issue.

## Vragen en problemen

Een fout gevonden, of een kast die niet goed draait? Open een
[issue](https://github.com/MSME-Emulator/MSME-Player/issues) en noem de kast, de layout en wat je
verwachtte dat er zou gebeuren.

## Juridisch

- **Er zitten geen ROMs bij.** Op de spelprogramma's (ROMs) van deze kasten rust auteursrecht van de
  fabrikanten of de huidige rechthebbenden. Gebruik alleen ROM-bestanden die je rechtmatig mag
  gebruiken, bijvoorbeeld uitgelezen uit een kast die je zelf bezit. Vraag hier niet om ROMs; issues
  die daarom vragen worden gesloten.
- **Geen band met fabrikanten.** MSME is een onafhankelijk hobbyproject. Het is niet verbonden aan,
  goedgekeurd door of gelieerd aan welke fabrikant dan ook. Alle namen van fabrikanten, kasten en
  merken zijn eigendom van hun respectieve eigenaren en worden alleen gebruikt om aan te geven welke
  hardware wordt nagebootst.
- **Alleen voor vermaak en behoud.** Bij MSME is geen echt geld betrokken. Het is bedoeld om historische
  kasten te bewaren en ervan te genieten, niet om te gokken.
- **Geen garantie.** MSME Player wordt geleverd "zoals hij is", zonder enige garantie. Gebruik is op
  eigen risico.

MSME Player is gratis te downloaden en te gebruiken; de broncode is niet openbaar.
