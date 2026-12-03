<p align="center"><img src="docs/images/icon.png" width="128" alt="MSME-logo"></p>

<h1 align="center">MSME Player</h1>

<p align="center"><b>Speel klassieke Nederlandse fruitautomaten op je computer.</b></p>

<p align="center">
  <a href="https://github.com/MSME-Emulator/MSME-Player/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/MSME-Emulator/MSME-Player?label=release&color=f5b942"></a>
  <a href="https://github.com/MSME-Emulator/MSME-Player/releases/latest"><img alt="Downloads" src="https://img.shields.io/github/downloads/MSME-Emulator/MSME-Player/total?color=5fb3d9"></a>
  <img alt="Windows, Linux and macOS" src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-8a93a8">
</p>

<p align="center"><a href="README.md">English</a> · <b>Nederlands</b></p>

![Zes Nederlandse fruitautomaten in MSME](docs/images/machines.jpg)
<p align="center"><sub>Getoonde layouts: Dami en Patje.</sub></p>

MSME is een emulator voor fruitautomaten, in de eerste plaats gemaakt voor **Nederlandse** kasten. Hij bootst de echte hardware van de
kast na tot op chipniveau: de processor, de geluidschips, de rollen, lampen, displays en knoppen.
Het originele spelprogramma draait ongewijzigd, precies zoals het in de kast in het café of de
speelhal draaide.

De Player-editie opent een layout en laat je die spelen. Hij is gratis te gebruiken.

Ook een aantal **Engelse, Duitse en Tsjechische** kasten draait. Net als de Engelse zijn de Duitse en
Tsjechische kasten nooit goed getest, dus daar kan af en toe iets misgaan.

> [!TIP]
> Uitleg over de emulator, hoe je hem gebruikt en welke kasten hij speelt, vind je op
> **[fruitemu.nl](https://fruitemu.nl)**.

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

<img src="docs/images/space2000.gif" width="300" align="right" alt="Space 2000 in MSME">

MSME Player opent een **layout**: de afbeelding van de kast met de rollen, lampen en knoppen. Hij leest:

- de eigen layouts van MSME (`.lay`);
- MFME-layouts (`.fml`, met het `.gam`-bestand ernaast);
- BFMulator-layouts (`.gam`, of een `.zip`).

De **ROM-bestanden** van de kast horen in dezelfde map als de layout. MSME Player bevat zelf geen
ROMs en geen layouts. De meters en het batterijgeheugen van de kast worden naast de layout opgeslagen,
zodat een kast zijn credits en instellingen onthoudt tussen sessies.

De app is er in het Nederlands en het Engels.
<br clear="right">

## Ondersteunde borden

MSME bootst het moederbord na, niet één bepaald spel, dus elke kast die op een ondersteund bord is
gebouwd kan draaien. Deze borden spelen nu:

<table>
  <tr><td>ACE 8035</td><td>MPU4 Video</td><td>Rouvoet 68000</td><td>System 80</td></tr>
  <tr><td>ADP</td><td>MPU5</td><td>Scorpion 1</td><td>System 83</td></tr>
  <tr><td>Epoch</td><td>MV1</td><td>Scorpion 2</td><td>System 85</td></tr>
  <tr><td>Impact</td><td>Novomatic Z80</td><td>Scorpion 4</td><td>System One</td></tr>
  <tr><td>IO3</td><td>NSM MPU-95</td><td>Scorpion 5</td><td>Trident</td></tr>
  <tr><td>M1</td><td>Pluto 1</td><td>SP.ACE</td><td>Triple M</td></tr>
  <tr><td>MPS2</td><td>Pluto 5</td><td>SRU</td><td>Unidesa</td></tr>
  <tr><td>MPU2</td><td>Pluto 6</td><td>Stella 68000</td><td></td></tr>
  <tr><td>MPU3</td><td>Proconn</td><td>Summit Coin</td><td></td></tr>
  <tr><td>MPU4</td><td>Rouvoet</td><td>System 5</td><td></td></tr>
</table>

Niet elk spel op een bord is al geprobeerd, en sommige kasten hebben extra instellingen of hardware
nodig waar nog aan gewerkt wordt. Draait een kast niet, open dan een issue.

## Vragen en problemen

Op vragen over het gebruik van MSME staat het antwoord vaak al op [fruitemu.nl](https://fruitemu.nl). Een fout gevonden, of een kast die niet goed draait? Open een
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
