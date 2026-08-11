# EU TIN Validator

Een lichtgewicht, self-contained validator voor fiscale nummers (TIN's) van natuurlijke personen in alle 27 EU-lidstaten. Kies een land, voer een nummer in, en de tool controleert het formaat en — waar het land een controlegetal kent — de checksum.

Alles zit in één bestand (`index.html`): geen build-stap, geen dependencies, geen server. Open het lokaal in een browser of host het op elke statische host.

## Wat het doet

- **Formaatcontrole** voor elk van de 27 landen (aantal tekens, cijfer/letter-structuur, datum-componenten waar van toepassing).
- **Controlegetalverificatie** voor de landen die een gepubliceerd algoritme kennen, met de berekening zichtbaar bij het resultaat.
- **Eerlijke terugkoppeling** waar geen checksum bestaat: die nummers worden als "formaat geldig" gemarkeerd (structuur gecontroleerd, geen checksum).

### Dekking van controlegetallen

| Type | Landen |
|------|--------|
| Controlegetal geverifieerd | BE, BG, HR, CY, DE, EE, ES, FI, FR, GR, HU, IE, IT, LT, LU, NL, PL, PT, RO, SE, SI; CZ/SK (10-cijferige variant) |
| Alleen structuur | AT, DK, LV, MT; CZ/SK (9-cijferige variant) |

De algoritmen zijn gebaseerd op de TIN-specificatie van de Europese Commissie (DG TAXUD). Het Griekse AFM-algoritme staat niet in die officiële spec maar is breed gedocumenteerd; dat wordt bij het resultaat vermeld.

**Officiële bron en referentie-checker:** [TIN on-the-Web — Europese Commissie](https://ec.europa.eu/taxation_customs/tin/). Gebruik deze om je invoer te toetsen; de checker daar controleert, net als deze tool, alleen syntaxis/structuur en niet of een nummer echt bestaat.

## Belangrijk: wat "geldig" betekent

"Geldig" betekent hier dat een nummer voldoet aan het verwachte formaat en, indien van toepassing, een correct controlegetal heeft. Het betekent **niet** dat het nummer daadwerkelijk aan een bestaand persoon is uitgegeven — dat vereist toegang tot de nationale belastingdatabase, die deze tool niet raadpleegt.

Voer geen echte persoonsgegevens van anderen in zonder geldige reden; verwerk fiscale nummers in lijn met de AVG/GDPR.

## Lokaal gebruiken

Open `index.html` in een willekeurige moderne browser. Dat is alles.

## Hosten

Elke statische host werkt. Bijvoorbeeld GitHub Pages: push dit naar een repository, ga naar **Settings → Pages**, selecteer de `main`-branch met de root-map, en de tool komt live op `https://<gebruikersnaam>.github.io/<repo>/`.

## Status

Enkele van de complexere validators (Cyprus, Italië, Luxemburg) zijn het lastigst om exact te implementeren en zijn het waard om tegen een set bekende geldige nummers te toetsen voordat je er in productie op vertrouwt.

## Licentie

Vrij te gebruiken en aan te passen.
