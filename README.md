# Border Bloemen — tuinboek

Een mobiele, installeerbare webapp voor Border Bloemen. De eerste versie gebruikt HTML, CSS en JavaScript zonder buildstap of server.

## In deze versie

- Dashboard met aantallen en snelle toegang
- Plantenbibliotheek met zoeken, filters en detailfiches
- Twaalf meegeleverde plantenpaspoortafbeeldingen, geopend vanaf de detailfiche
- Gestileerd plantenpaspoort met kenmerken, verzorging en bronvermelding
- Seizoenskalender met maandideeën en eigen taken
- Voorraad voor zaden en bollen
- Leeg 8 × 6 borderplan waarin je een plant aan een vak koppelt
- Bodemmetingen en compostlogboek
- Tuinjournaal met notities en fotoverwijzingen
- Taken toevoegen en afvinken
- Lokale opslag, JSON-back-up en import
- PWA-installatie en beperkte offline toegang

## Gegevens uit de projectchats

De startbibliotheek bevat planten die in de projectchats en de Plantenbibliotheek-chat zijn genoemd. De meegeleverde onepager-afbeeldingen zijn gebundeld in `assets/plants/` en openen vanaf de detailfiche op volledige grootte. Zo blijven ze ook beschikbaar op een gepubliceerde site. Waar mogelijk staat daarnaast een gestileerde samenvatting met kenmerken, verzorging en bron. De Allium-fiche is algemeen en moet voor ‘Globemaster’ nog aan cultivarspecifieke informatie worden getoetst. Hydrangea ‘Wims Red’, sneeuwklokje en blauwe druifjes komen alleen uit aangeleverde onepagers; ze zijn niet bevestigd als eigen planten.

De Borderplanten Logboek-chat bevestigt onder meer de aanwezigheid van gladiolen, Echinacea, Coreopsis, Rudbeckia en Salvia. De gebruiker meldde dat de border goed draineert en dat er geen plassen blijven staan. Deze notities worden in de app als chatinformatie getoond.

Er zijn geen bevestigde hoeveelheden zaden of bollen, bodemmetingen, compostbeurten, gedateerde observaties of borderposities ingevoerd. Die onderdelen beginnen bewust leeg. De maandelijkse kalender bevat algemene tuinsuggesties en is geen historisch logboek of persoonlijk schema. Inferred/specifieke cultivardetails zijn per fiche als onbevestigd benoemd.

## Lokaal starten

Open `index.html` in een moderne browser. Je wijzigingen worden alleen in de lokale browser bewaard. De service worker en installatie als app werken via HTTPS, bijvoorbeeld op GitHub Pages.

## Publiceren met GitHub Pages

1. Zet de bestanden in de hoofdmap van een GitHub-repository.
2. Open **Settings → Pages**.
3. Kies **Deploy from a branch**, selecteer je publicatiebranch en map `/ (root)`.
4. Open de HTTPS-link op je telefoon en kies in het browsermenu **Zet op beginscherm** of **Installeer app**.

Bij wijzigingen kan de browser nog kort de vorige offline versie tonen. Sluit de app en open haar opnieuw om de bijgewerkte cache te laden.

## Opslag en back-ups

Gegevens staan in `localStorage` van de huidige browser en synchroniseren niet tussen toestellen. Gebruik **Meer → Back-up downloaden** om een JSON-kopie op te slaan. **Back-up importeren** zet die kopie over naar een andere browser of telefoon. Bewaar geregeld een back-up voordat je browsergegevens wist.

## Opbouw

- `index.html`: appstructuur en navigatie
- `styles.css`: responsieve mobiele en desktopstijl
- `app.js`: schermen, startinhoud, formulieren en gegevensopslag
- `assets/plants/`: aangeleverde plantenpaspoortafbeeldingen
- `manifest.webmanifest`, `sw.js`, `icon.svg`: installatie, offline shell en icoon

De startinhoud en persoonlijke invoer zijn gescheiden van externe diensten. Foto's worden in deze versie niet geüpload; een bestandsnaam of beschrijving kan als tekst worden opgeslagen. Synchronisatie tussen apparaten vraagt later een backend of gekozen opslagdienst.
