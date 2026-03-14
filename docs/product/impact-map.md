# ElderBook - Impact Map

## Projectoverzicht

**Project**: ElderBook
**Omschrijving**: Een boeken uitleenapplicatie voor een woonzorgcentrum voor ouderen.
**Context**: Drie boekenvrijwilligers bezoeken maandelijks het woonzorgcentrum om boeken uit te lenen aan bewoners. Momenteel wordt Microsoft To Do gebruikt om uitleningen bij te houden, met een aparte lijst per bewoner. Dit is omslachtig en foutgevoelig.
**Datum**: 2026-03-14

---

## 1. Doelen

| # | Doel | Waarom | Succescriteria |
|---|------|--------|----------------|
| D1 | Het uitleenproces van boeken vereenvoudigen | Microsoft To Do vereist handmatig typen van titels/auteurs en apart delen van elke lijst met alle vrijwilligers | Een uitlening vastleggen kost slechts enkele seconden: bewoner selecteren, boektitel beginnen typen, autocomplete selecteren, klaar |
| D2 | Voorkomen dat bewoners een boek krijgen dat ze al eerder hebben gehad | Bewoners zijn vaak vergeetachtig; zonder leesgeschiedenis krijgen ze soms hetzelfde boek opnieuw | Bij het uitlenen is direct zichtbaar of een bewoner het boek al eerder heeft gehad, met een duidelijke waarschuwing |

---

## 2. Persona

### Boekenvrijwilliger

| Kenmerk | Beschrijving |
|---------|-------------|
| **Wie** | Vrijwilliger die maandelijks het woonzorgcentrum bezoekt om boeken uit te lenen aan bewoners |
| **Aantal** | 3 personen |
| **Apparaat** | Eigen telefoon of apparaat |
| **Behoeften** | Snel uitleningen vastleggen; leesgeschiedenis per bewoner raadplegen; gedeelde toegang tot alle data zonder handmatig lijsten te delen |
| **Huidige problemen** | Handmatig titels en auteurs typen bij elke uitlening; elke bewonerlijst apart delen via Microsoft To Do; geen overzicht van wat een bewoner al eerder heeft gelezen |
| **Gerelateerde doelen** | D1, D2 |

**Opmerking**: Bewoners van het woonzorgcentrum gebruiken de app zelf niet. De vrijwilligers bedienen de app namens de bewoners.

---

## 3. Impact Map

```
DOEL                          PERSONA              IMPACT                              DELIVERABLE
---------------------------------------------------------------------------------------------------------

D1: Uitleenproces             Boekenvrijwilliger   Besteedt minder tijd aan            Autocomplete op titel
    vereenvoudigen                                  het invoeren van boeken             en auteur

                                                                                       Boek automatisch
                                                                                       aanmaken bij eerste
                                                                                       uitlening

                                                   Hoeft geen lijsten meer             Google SSO login
                                                   apart te delen                      (gedeelde toegang)

                                                   Kan snel een bewoner                Bewoner selecteren
                                                   selecteren en een boek              uit lijst
                                                   toewijzen
                                                                                       Bewoners dynamisch
                                                                                       toevoegen/verwijderen

                                                   Kan teruggebrachte boeken           Retour-functie
                                                   eenvoudig afvinken                  (boek markeren als
                                                                                       teruggebracht)

D2: Dubbele boeken            Boekenvrijwilliger   Ziet direct of een bewoner          Waarschuwing bij
    voorkomen                                       een boek al eerder heeft            eerder geleend boek
                                                    gehad                               (met mogelijkheid
                                                                                        tot doorgaan)

                                                   Kan de volledige                    Leesgeschiedenis
                                                   leesgeschiedenis van een            per bewoner
                                                   bewoner raadplegen
```

---

## 4. Epics en Features

### Epic 1: Toegang en Authenticatie

| Feature | Beschrijving | Persona | Probleem/Behoefte | Doel |
|---------|-------------|---------|-------------------|------|
| F1.1 Google SSO | Inloggen via Google account (Single Sign-On) | Boekenvrijwilliger | Gedeelde toegang zonder apart delen van lijsten | D1 |

**User stories:**
- Als boekenvrijwilliger wil ik inloggen met mijn Google account zodat ik direct toegang heb tot alle gedeelde data zonder dat lijsten apart met mij gedeeld hoeven te worden.

---

### Epic 2: Bewonerbeheer

| Feature | Beschrijving | Persona | Probleem/Behoefte | Doel |
|---------|-------------|---------|-------------------|------|
| F2.1 Bewoner toevoegen | Een nieuwe bewoner registreren met naam | Boekenvrijwilliger | Bewoners roteren (nieuwe bewoners komen erbij) | D1 |
| F2.2 Bewoner verwijderen | Een bewoner uit het systeem verwijderen | Boekenvrijwilliger | Bewoners roteren (bewoners overlijden) | D1 |
| F2.3 Bewonerlijst | Overzicht van alle bewoners met zoek/selectie | Boekenvrijwilliger | Snel de juiste bewoner selecteren | D1 |

**User stories:**
- Als boekenvrijwilliger wil ik een nieuwe bewoner kunnen toevoegen zodat ik direct boeken aan deze persoon kan uitlenen.
- Als boekenvrijwilliger wil ik een bewoner kunnen verwijderen zodat de lijst actueel blijft.
- Als boekenvrijwilliger wil ik snel een bewoner kunnen selecteren uit een lijst zodat ik niet hoef te zoeken.

---

### Epic 3: Boekenbeheer

| Feature | Beschrijving | Persona | Probleem/Behoefte | Doel |
|---------|-------------|---------|-------------------|------|
| F3.1 Boek aanmaken bij eerste uitlening | Wanneer een boektitel niet bestaat in het systeem, wordt het boek automatisch aangemaakt | Boekenvrijwilliger | Collectie roteert vaak, toevoegen moet simpel zijn | D1 |
| F3.2 Autocomplete op titel en auteur | Bij het typen van een boektitel of auteur worden bestaande boeken als suggesties getoond | Boekenvrijwilliger | Handmatig typen van volledige titels is tijdrovend | D1 |

**User stories:**
- Als boekenvrijwilliger wil ik dat een nieuw boek automatisch wordt aangemaakt wanneer ik het voor het eerst uitleen zodat ik geen aparte registratiestap hoef te doen.
- Als boekenvrijwilliger wil ik bij het typen van een titel of auteur suggesties zien van bestaande boeken zodat ik snel het juiste boek kan selecteren zonder alles uit te typen.

---

### Epic 4: Uitleenproces

| Feature | Beschrijving | Persona | Probleem/Behoefte | Doel |
|---------|-------------|---------|-------------------|------|
| F4.1 Boek uitlenen | Bewoner selecteren, boek zoeken/aanmaken, uitlening vastleggen | Boekenvrijwilliger | Kernproces: uitlening registreren | D1 |
| F4.2 Waarschuwing bij dubbel boek | Toon een waarschuwing als de bewoner dit boek eerder heeft geleend, met optie om toch door te gaan | Boekenvrijwilliger | Voorkomen dat bewoners hetzelfde boek opnieuw krijgen | D2 |
| F4.3 Boek retourneren | Markeer een uitgeleend boek als teruggebracht (beschikbaar voor nieuwe uitlening) | Boekenvrijwilliger | Maandelijkse cyclus: weten welke boeken terug zijn | D1 |

**User stories:**
- Als boekenvrijwilliger wil ik een boek kunnen uitlenen aan een bewoner door de bewoner te selecteren en de boektitel te typen (met autocomplete) zodat het vastleggen van een uitlening snel en eenvoudig is.
- Als boekenvrijwilliger wil ik een waarschuwing zien wanneer een bewoner een boek al eerder heeft geleend zodat ik kan voorkomen dat de bewoner hetzelfde boek opnieuw krijgt.
- Als boekenvrijwilliger wil ik bij de waarschuwing de mogelijkheid hebben om toch door te gaan zodat ik het boek alsnog kan uitlenen als dat gewenst is (bijvoorbeeld bij een boek dat dubbel in de collectie zit).
- Als boekenvrijwilliger wil ik een boek als teruggebracht kunnen markeren zodat het weer beschikbaar is voor uitlening aan andere bewoners.

---

### Epic 5: Leesgeschiedenis

| Feature | Beschrijving | Persona | Probleem/Behoefte | Doel |
|---------|-------------|---------|-------------------|------|
| F5.1 Leesgeschiedenis per bewoner | Overzicht van alle boeken die een bewoner ooit heeft geleend (inclusief datum) | Boekenvrijwilliger | Inzicht in wat een bewoner al gelezen heeft | D2 |

**User stories:**
- Als boekenvrijwilliger wil ik de volledige leesgeschiedenis van een bewoner kunnen inzien zodat ik een goed boek kan uitkiezen dat de bewoner nog niet heeft gehad.

---

## 5. Roadmap en Prioritering

### MVP - Minimaal Werkbaar Product

Het absolute minimum om de twee kerndoelen te bereiken en Microsoft To Do te vervangen.

| # | Feature | Reden voor MVP |
|---|---------|----------------|
| F1.1 | Google SSO | Zonder inloggen geen gedeelde toegang. Vervangt het handmatig delen van lijsten. |
| F2.1 | Bewoner toevoegen | Zonder bewoners geen uitleningen mogelijk. |
| F2.2 | Bewoner verwijderen | Bewoners roteren; lijst moet actueel blijven. |
| F2.3 | Bewonerlijst | Nodig om snel de juiste bewoner te selecteren bij uitlening. |
| F3.1 | Boek aanmaken bij eerste uitlening | Collectie roteert; boeken moeten eenvoudig toegevoegd kunnen worden. |
| F3.2 | Autocomplete op titel en auteur | Kernbelofte: niet meer alles handmatig uittypen. |
| F4.1 | Boek uitlenen | Kernfunctionaliteit van de applicatie. |
| F4.2 | Waarschuwing bij dubbel boek | Kernbelofte doel D2: voorkomen dat bewoners dubbele boeken krijgen. |
| F4.3 | Boek retourneren | Nodig voor de maandelijkse cyclus en om beschikbaarheid bij te houden. |
| F5.1 | Leesgeschiedenis per bewoner | Zonder geschiedenis kan de dubbel-waarschuwing niet werken. Essentieel voor D2. |

**MVP-workflow:**
1. Vrijwilliger logt in met Google account
2. Selecteert een bewoner uit de lijst (of voegt een nieuwe bewoner toe)
3. Typt de eerste letters van een boektitel of auteur
4. App toont suggesties uit bestaande boeken (autocomplete)
5. Bij een nieuw boek: wordt automatisch aangemaakt
6. Bij een eerder geleend boek: waarschuwing wordt getoond
7. Uitlening wordt vastgelegd
8. Volgende maand: boek wordt als teruggebracht gemarkeerd

### Versie 1.0 - Uitbreidingen

| # | Feature | Omschrijving |
|---|---------|-------------|
| F6.1 | Foto-herkenning van boeken | Neem een foto van het boek en de app herkent titel en auteur automatisch (via OCR of beeldherkenning). Versnelt het registratieproces verder. |

### Buiten scope

De volgende zaken zijn bewust buiten scope geplaatst:

- **Bewonertoegang**: bewoners gebruiken de app niet zelf
- **Management-rapportages**: geen behoefte aan statistieken of rapportages
- **Reserveringssysteem**: bewoners reserveren geen boeken vooraf
- **Boekrecensies of beoordelingen**: geen behoefte
- **Catalogusbeheer**: geen uitgebreid boekenbeheer nodig; boeken worden aangemaakt bij eerste uitlening
- **Notificaties/herinneringen**: de maandelijkse cyclus wordt persoonlijk afgehandeld

---

## 6. Traceerbaarheid

Elke feature traceert terug naar minimaal een persona-behoefte en een projectdoel:

```
D1 (Vereenvoudigen) <-- F1.1 Google SSO
                    <-- F2.1 Bewoner toevoegen
                    <-- F2.2 Bewoner verwijderen
                    <-- F2.3 Bewonerlijst
                    <-- F3.1 Boek aanmaken bij eerste uitlening
                    <-- F3.2 Autocomplete op titel en auteur
                    <-- F4.1 Boek uitlenen
                    <-- F4.3 Boek retourneren

D2 (Dubbel voorkomen) <-- F4.2 Waarschuwing bij dubbel boek
                       <-- F5.1 Leesgeschiedenis per bewoner
```

Geen enkele feature is opgenomen zonder directe relatie tot een doel. Geen enkel doel is zonder ondersteunende features.
