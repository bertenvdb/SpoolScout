# Wensendocument — Beheerplatform voor campings en vakantieparken

| | |
|---|---|
| **Versie** | 0.1 — eerste concept |
| **Datum** | 29 november 2026 |
| **Status** | Ter bespreking — nog niets vastgelegd |
| **Taal** | Nederlands |

> Dit document beschrijft **wat** het platform moet doen, niet **hoe** het gebouwd wordt. Technische keuzes (architectuur, technologie, hosting) komen pas aan bod nadat het concept gevalideerd is.

---

## 1. Visie en doel

Eén geïntegreerd platform waarmee een camping of vakantiepark de volledige operatie beheert: van de online boeking door een gast tot het poetsen van het verblijf, het onderhoud van materiaal en voertuigen, de afrekening en het financiële rapport.

Kernprincipes:

1. **Modulair** — een klant betaalt alleen voor wat hij gebruikt. Een kleine camping zonder activiteiten of vervoer neemt het basispakket.
2. **SaaS én lokaal** — standaard aangeboden als cloudoplossing, maar ook bruikbaar op locaties met slechte of onbetrouwbare internetverbinding.
3. **Meertalig vanaf dag één** — ontwikkeling in het Nederlands, maar de architectuur laat vertaling naar Engels, Frans, Duits en Spaans toe zonder herbouw.
4. **Koppelbaar** — integratie met boekhoudpakketten, betaalproviders en boekingsplatformen (Airbnb e.a.) is een kerntaak, geen bijzaak.

## 2. Doelgroep

| Segment | Kenmerken | Typische modules |
|---|---|---|
| Kleine camping / minicamping | 10–50 plaatsen, eigenaar doet alles zelf, vaak beperkte IT-kennis | Basis + online boeken + boekhoudexport |
| Middelgrote camping | 50–300 plaatsen, seizoenspersoneel, eigen winkel/snackbar | Basis + huishouding + technische dienst + winkel + personeel |
| Vakantiepark | Huisjes/lodges, externe poetsdiensten, hoge bezettingsdruk | Basis + huishouding + channel management + extern beheer + analyse |
| Avontuurlijke / activiteitencamping | Activiteiten, verhuurmateriaal, transfers | Basis + activiteiten + vervoer + wagenpark |
| Groepsaccommodatie | Groepen, maaltijden, programma's | Basis + horeca/keuken + activiteiten + vervoer |

**Gebruikersrollen** (eerste inschatting): eigenaar/beheerder, receptie, poetspersoneel, technische dienst, chauffeur, activiteitenbegeleider, keuken/horeca, boekhouder (intern of extern), externe dienstverlener, gast.

## 3. Uitrolmodellen: SaaS en lokaal

### 3.1 Wens

- **SaaS (cloud):** standaardaanbod. Klant logt in via browser, wij beheren hosting, updates en back-ups.
- **Lokaal:** voor klanten met slechte internetverbinding draait de applicatie (of een deel ervan) op locatie, zodat de dagelijkse werking niet stilvalt bij een internetonderbreking.

### 3.2 Functionele eisen

- Receptie, check-in/check-out, poetsplanning, taken en kassa moeten **blijven werken zonder internet**.
- Zodra de verbinding terug is, worden gegevens **automatisch gesynchroniseerd**.
- Dezelfde functionaliteit en dezelfde gebruikerservaring, ongeacht het uitrolmodel.
- Updates moeten ook bij lokale installaties beheersbaar uitgerold kunnen worden.
- Back-ups van lokale installaties mogen niet afhangen van de discipline van de klant.

### 3.3 Inherente beperking — expliciet te erkennen

Een aantal functies **vereist per definitie internet**, ook bij een lokale installatie:

- website met boekingsmodule (gasten boeken van buitenaf)
- synchronisatie met Airbnb, Booking.com en andere kanalen
- online betalingen
- e-mail/sms/WhatsApp naar gasten
- chatbot
- e-facturatie via Peppol

**Conclusie:** "volledig lokaal" bestaat voor deze doelgroep in de praktijk niet. Het realistische model is **hybride**: een lokaal systeem dat de dagelijkse werking garandeert, gekoppeld aan een cloudcomponent voor alles wat naar buiten gericht is. De kern van het probleem verschuift daarmee naar **conflictafhandeling**: wat gebeurt er als een gast online boekt terwijl de receptie offline dezelfde plaats toewijst? Dit moet conceptueel opgelost zijn vóór er een regel code geschreven wordt (zie §8, openstaande vragen).

## 4. Modulaire opbouw

### 4.1 Uitgangspunt

Veel gevraagde onderdelen zijn varianten van hetzelfde concept. Poetsen, reparaties, onderhoud van materiaal, onderhoud van voertuigen en ook een deel van vervoer zijn allemaal **een taak (werkorder) op een object, toegewezen aan een persoon of dienstverlener, op een tijdstip**. Daarom bevat de kern één gemeenschappelijke **taak- en planningsmotor** en één **objectenregister**; de modules bouwen daarop verder in plaats van elk een eigen planningssysteem te hebben.

### 4.2 Basispakket (altijd inbegrepen)

| Code | Module | Inhoud |
|---|---|---|
| K1 | **Accommodatiebeheer** | Plaatsen, verblijven, types, capaciteit, voorzieningen, plattegrond/kaart van het terrein, seizoenen |
| K2 | **Boekingen** | Reserveringen, beschikbaarheid, prijzen en tarieven, check-in/check-out, wijzigingen en annulaties, wachtlijst, seizoensplaatsen |
| K3 | **Gastenbeheer** | Gastprofielen, boekingshistoriek, voorkeuren, notities, AVG/GDPR-toestemmingen |
| K4 | **Facturatie & betalingen (basis)** | Facturen, voorschotten, waarborgen, contante en kaartbetalingen registreren, openstaande saldi |
| K5 | **Wettelijke verplichtingen** | Gastenregister (nachtregister/reizigersregistratie), toeristenbelasting, statistiekaangiftes |
| K6 | **Gebruikers & rechten** | Gebruikers, rollen, rechten per module, audit log |
| K7 | **Taken & planning (motor)** | Generieke taken/werkorders, toewijzing, kalender, status, foto's, meldingen — basis voor de operationele modules |
| K8 | **Objectenregister** | Centrale lijst van alles wat beheerd wordt: verblijven, materiaal, voertuigen, installaties |
| K9 | **Basisrapportage** | Bezetting, omzet, aankomsten/vertrekken, dagoverzicht |
| K10 | **Instellingen & vertaling** | Talen, valuta, btw-tarieven, bedrijfsgegevens, sjablonen |

### 4.3 Optionele modules

| Code | Module | Inhoud | Vereist |
|---|---|---|---|
| M1 | **Website & online boeken** | Websitebouwer of inbedbare boekingsmodule, online beschikbaarheid, online betaling | K1–K4, M2 |
| M2 | **Online betalingen** | Koppeling met betaalproviders, betaallinks, automatische herinneringen, terugbetalingen | K4 |
| M3 | **Channel management** | Beschikbaarheid en prijzen synchroniseren met Airbnb, Booking.com, e.a.; boekingen automatisch importeren | K1, K2 |
| M4 | **Boekhoudkoppeling & export** | Export naar boekhoudpakketten, e-facturatie (Peppol), dagboeken, btw-overzichten (zie §6) | K4 |
| M5 | **Huishouding** | Poetsplanning op basis van aankomsten/vertrekken, checklists, linnenbeheer, controle/goedkeuring, statusbord "klaar voor gast" | K7 |
| M6 | **Technische dienst & onderhoud** | Reparatiemeldingen (ook door gasten), preventief onderhoud, onderhoudsschema's, onderdelen, historiek per object | K7, K8 |
| M7 | **Wagenpark** | Voertuigen, keuringen, verzekeringen, onderhoud, kilometerstanden, brandstof, beschikbaarheid | K7, K8 |
| M8 | **Vervoer & transfers** | Luchthaventransfers, vervoer naar activiteiten, ritplanning, chauffeurtoewijzing, boekbaar door gasten | K7, M7 |
| M9 | **Activiteiten & verhuur** | Activiteitenaanbod, inschrijvingen, capaciteit, begeleiders, verhuurmateriaal (fietsen, kano's), onderhoud activiteitenmateriaal | K7, K8 |
| M10 | **Horeca & keuken** | Maaltijden/catering voor gasten of groepen, menuplanning, bestellingen, allergenen | K4 *(scope te verduidelijken, zie §8)* |
| M11 | **Winkel, kassa & inkoop** | Campingwinkel, kassasysteem, voorraad, inkoop/boodschappen, leveranciers | K4 *(scope te verduidelijken, zie §8)* |
| M12 | **Personeel** | Personeelsdossiers, roosters, beschikbaarheid, urenregistratie, seizoenscontracten | K6, K7 |
| M13 | **Externe dienstverleners** | Externe poetsers, technici, leveranciers: eigen beperkte toegang, opdrachten, afrekening per prestatie | K6, K7 |
| M14 | **Gastcommunicatie** | Automatische e-mails/sms/WhatsApp (bevestiging, vóór aankomst, na vertrek), gastportaal, berichtencentrale | K3 |
| M15 | **Chatbot (FAQ)** | Automatische beantwoording van veelgestelde vragen via website en berichtenkanalen, overdracht naar medewerker | M14 |
| M16 | **Analyse & advies** | Winst/kostenanalyse per verblijf/module/periode, financiële rapporten, prognoses, optimalisatieadvies | K9 |
| M17 | **Dynamische prijszetting** *(voorstel, niet gevraagd)* | Prijzen automatisch aanpassen aan vraag, seizoen, bezetting en lead time | K2, M16 |

### 4.4 Voorgestelde pakketten (commercieel, voorlopig)

| Pakket | Inhoud |
|---|---|
| **Basis** | K1–K10 |
| **Online** | Basis + M1, M2, M3, M14 |
| **Operations** | Basis + M5, M6, M12, M13 |
| **Compleet** | Alles |

Losse modules blijven bovenop elk pakket bij te nemen.

## 5. Functionele wensen per domein

### 5.1 Boekingen (K2)
- Boeken per plaats, per type of per verblijf; toewijzing van een specifieke plaats al dan niet automatisch.
- Visuele planning (tijdlijn per plaats) en terreinkaart met actuele status.
- Tarieven per seizoen, per persoon, per voertuig, per huisdier, extra's (elektriciteit, ligbad, ontbijt...), kortingen en promoties, minimumverblijf.
- Groepsboekingen, seizoensplaatsen en vaste gasten.
- Annuleringsvoorwaarden en annuleringsverzekering.
- Voorkomen van dubbele boekingen over alle kanalen heen (receptie, website, Airbnb, ...).

### 5.2 Boekhouding en betaalbeheer (K4, M2, M4)
- Facturen, creditnota's, voorschotfacturen, waarborgen.
- Betalingen registreren: contant, kaart, overschrijving, online.
- Automatisch bankafschriften inlezen en betalingen matchen.
- Btw-berekening per land en per type dienst (verblijf, horeca, verhuur hebben vaak verschillende tarieven).
- Dagafsluiting / kassarapport.
- Export naar boekhoudpakketten (zie §6).

### 5.3 Huishouding (M5)
- Poetslijst automatisch genereren op basis van vertrekken en aankomsten.
- Prioriteit op verblijven met aankomst dezelfde dag.
- Checklists per verblijfstype, foto's van problemen, doorsturen naar technische dienst.
- Werkt op smartphone/tablet op het terrein.

### 5.4 Technische dienst & onderhoud (M6, M7, M9)
- Meldingen van defecten (door personeel of gast), met foto en locatie.
- Preventief onderhoud op basis van tijd, gebruik of kilometerstand.
- Volledige historiek per object (verblijf, installatie, voertuig, activiteitenmateriaal).
- Keuringen en wettelijke controles met herinneringen (voertuigen, speeltuigen, gasinstallaties, brandblussers).
- Object tijdelijk blokkeren voor verhuur/boeking tijdens herstelling.

### 5.5 Vervoer (M8)
- Transfers van/naar luchthaven en station, vervoer naar activiteiten.
- Gast kan transfer mee boeken bij reservering.
- Ritplanning met chauffeur en voertuig, rekening houdend met capaciteit.
- Koppeling met vluchtgegevens is wenselijk (vertraging).

### 5.6 Activiteiten (M9)
- Aanbod met data, capaciteit, leeftijdsgrenzen, prijs.
- Inschrijving door gast (online of receptie), aanrekenen op de boeking.
- Begeleiders en materiaal toewijzen.

### 5.7 Personeel en externe diensten (M12, M13)
- Roosters, beschikbaarheden, verlof, urenregistratie.
- Externe dienstverleners krijgen beperkte toegang: alleen hun opdrachten.
- Afrekening van externe prestaties (bv. per gepoetst verblijf).

### 5.8 Planning (K7)
- Eén centrale planning over alle modules: wie doet wat, waar, wanneer, met welk middel.
- Conflictdetectie (persoon of voertuig dubbel ingepland).

### 5.9 Website en boekingsmodule (M1)
- Website opzetten of boekingsmodule inbedden in een bestaande site.
- Meertalig, mobielvriendelijk, online betaling.

### 5.10 Gastcommunicatie en chatbot (M14, M15)
- Automatische berichten in de taal van de gast.
- Centrale inbox voor e-mail, sms, WhatsApp en berichten van boekingsplatformen.
- Chatbot beantwoordt FAQ op basis van door de camping beheerde informatie; schakelt door naar een medewerker als hij het antwoord niet weet.

### 5.11 Externe kanalen / Airbnb (M3)
- Doel: maximale bezetting door vrije plaatsen/verblijven automatisch beschikbaar te stellen op Airbnb en andere platformen.
- Beschikbaarheid en prijzen in realtime gesynchroniseerd, boekingen automatisch geïmporteerd.
- Regels per kanaal: welke verblijven, welke periodes, welke prijsopslag (commissie).

### 5.12 Analyse en advies (M16)
- Winst en kosten per verblijf, per module, per periode, per kanaal.
- Financieel rapport (maand, kwartaal, jaar).
- Kerncijfers: bezettingsgraad, gemiddelde dagprijs (ADR), opbrengst per beschikbare eenheid (RevPAR), kanaalkosten, poetskost per verblijf.
- Advies voor optimalisatie: concrete, onderbouwde aanbevelingen (bv. "verblijf X heeft structureel lage bezetting in mei, prijs verlagen of openzetten op Airbnb").

## 6. Boekhoudexport

De boekhoudmodule moet exporteren in de formaten die boekhouders effectief gebruiken. Minimaal:

### 6.1 Generiek
- **CSV / Excel** met configureerbare kolommen en rekeningschema (vangnet voor elk pakket).
- **UBL-facturen** (XML) en **e-facturatie via Peppol** — in België is B2B e-facturatie via Peppol verplicht sinds 1 januari 2026; ook in andere EU-landen in invoering.
- **SEPA**-bestanden: CAMT.053 (bankafschriften inlezen), pain.001 (betalingen), pain.008 (domiciliëringen).
- **SAF-T** waar van toepassing.

### 6.2 Per land (prioriteit te bepalen op basis van doelmarkt)

| Land | Formaten / pakketten |
|---|---|
| België | Exact Online, Octopus, WinBooks, Yuki, Horus, BOB, Clearfacts (te valideren) |
| Nederland | XML Auditfile Financieel (XAF), Exact Online, Twinfield, AFAS, Moneybird, SnelStart, e-Boekhouden |
| Duitsland | DATEV-export (standaard bij Duitse belastingadviseurs) |
| Frankrijk | FEC (Fichier des Écritures Comptables, wettelijk verplicht formaat) |
| Spanje | SII-gerelateerde exports, A3, ContaPlus (te valideren) |

### 6.3 Inhoud van de export
- Verkoopdagboek (facturen, creditnota's), financieel dagboek (betalingen), kassadagboek.
- Debiteuren met klantgegevens.
- Btw-codes per lijn, analytische dimensies (per module/verblijf).
- Voorkomen van dubbele export (wat al geëxporteerd is, wordt gemarkeerd).

## 7. Niet-functionele eisen

### 7.1 Meertaligheid
- Geen enkele tekst hard-gecodeerd in de interface; alle teksten via vertaalbestanden met sleutels.
- Ondersteuning voor meervoudsvormen, variabelen in teksten, datum-, tijd-, getal- en valutaformaten per taal/regio.
- Onderscheid tussen **interfacetaal** (per gebruiker) en **inhoudstaal** (beschrijvingen van verblijven, activiteiten, e-mailsjablonen, FAQ — door de klant zelf in meerdere talen in te vullen).
- Communicatie met gasten in de taal van de gast.
- Eerste taal: Nederlands. Daarna: Engels, Frans, Duits, Spaans. Toevoegen van een taal mag geen codewijziging vereisen.
- Vertaalproces moet werkbaar zijn voor niet-ontwikkelaars (vertalers).

### 7.2 Multi-tenancy en multi-site
- Elke klant is volledig afgeschermd van andere klanten.
- Eén klant kan meerdere campings/parken beheren vanuit één account.

### 7.3 Beveiliging en privacy
- AVG/GDPR-conform: gegevensminimalisatie, bewaartermijnen, recht op inzage en verwijdering.
- Paspoort-/identiteitsgegevens (gastenregister) extra beschermd.
- Rollen en rechten tot op moduleniveau; volledige audit log.
- Tweestapsverificatie voor beheerders.

### 7.4 Gebruiksvriendelijkheid
- Werkt op desktop (receptie), tablet en smartphone (terrein).
- Bruikbaar voor seizoenspersoneel zonder lange opleiding.

### 7.5 Betrouwbaarheid
- Automatische back-ups, ook voor lokale installaties.
- Geen gegevensverlies bij internetonderbreking.

### 7.6 Integratie
- Open API zodat klanten of partners kunnen koppelen (slagbomen, kentekenherkenning, energiemeters, deursloten, kassasystemen).

## 8. Kritische kanttekeningen en openstaande vragen

### 8.1 Kanttekeningen

1. **De scope is enorm.** Dit is geen app, dit is een PMS + channel manager + kassasysteem + vlootbeheer + CMMS + HR-planning + CRM + BI-tool. Bestaande spelers (o.a. Booking Experts, Campman, Camping.care, Newbook, Campspot, Recras voor activiteiten) doen elk één of enkele van deze delen en hebben daar jaren over gedaan. Zonder scherpe MVP wordt dit nooit opgeleverd. Er moet een concurrentieanalyse komen: wat is de reden dat een camping overstapt?
2. **Bouw geen volledige boekhouding.** Dubbel boekhouden, jaarafsluiting en aangiftes zijn per land wettelijk geregeld en worden door boekhouders in hun eigen pakket gedaan. Het platform moet een sterke **facturatie- en debiteurenadministratie** zijn met uitstekende export — niet een boekhoudpakket. Dit document gaat daar al van uit.
3. **"Automatisch publiceren op Airbnb" klopt conceptueel niet.** Je publiceert niet ad hoc een vrije plaats; een verblijf moet als vaste advertentie op Airbnb bestaan (met foto's, reviews, regels), en het platform opent/sluit daarop beschikbaarheid en stuurt prijzen door. Bovendien geeft Airbnb API-toegang enkel aan goedgekeurde partners; iCal-synchronisatie is te traag en leidt tot dubbele boekingen. Realistische opties: zelf partner worden (lange weg) of koppelen via een bestaande channel manager. Ook: kampeerplaatsen passen slecht in het Airbnb-model; voor campings zijn Booking.com, Pitchup, ACSI e.d. vaak relevanter.
4. **Lokaal draaien is het duurste onderdeel van dit hele plan.** Twee uitrolmodellen betekent dubbele test-, update- en supportlast, plus een synchronisatieprobleem met conflictafhandeling. Dit is een strategische keuze die het hele ontwerp bepaalt en dus nu al beslist moet worden, niet later "erbij".
5. **Poetsen, reparaties, onderhoud (3×) en vervoer zijn hetzelfde concept.** Ze zijn in §4 samengebracht onder één taakmotor. Zes aparte planningssystemen bouwen is verspilling.
6. **"Koken" en "winkelen/boodschappen" zijn onduidelijk** en kunnen totaal verschillende producten zijn (zie vragen).
7. **"Advies voor optimalisatie" is vaag.** Zonder concrete definitie wordt dit een dashboard dat niemand gebruikt. Wat zijn de 5 beslissingen die een eigenaar wil nemen op basis van deze module?
8. **Chatbot** vraagt internet, kost per gesprek (bij gebruik van taalmodellen) en vereist goed onderhouden FAQ-inhoud; anders geeft hij foute antwoorden aan gasten. Laag op de prioriteitenlijst.
9. **Wettelijke verplichtingen ontbraken in de wensenlijst** (gastenregister, toeristenbelasting, statistieken, e-facturatie, kassaregels zoals het Belgische geregistreerd kassasysteem voor horeca). Deze zijn per land verschillend en bepalen mee in welk land je start.

### 8.2 Openstaande vragen

**Markt en strategie**
1. Wat is de eerste doelmarkt (België, Nederland, beide)? Dit bepaalt wettelijke modules en boekhoudexports.
2. Welk klantsegment eerst: minicampings, middelgrote campings of vakantieparken?
3. Wat is het onderscheidend vermogen ten opzichte van bestaande pakketten?

**Lokaal / offline**

4. Welke functies moeten **minimaal** offline werken? Volstaat "receptie + poets + kassa"?
5. Hoe lang moet een locatie offline kunnen werken: uren, dagen, weken?
6. Wie heeft bij een conflict voorrang: een online boeking of een offline toewijzing aan de receptie? Of worden bepaalde plaatsen exclusief aan één kanaal toegewezen?
7. Is "lokaal" een serverkastje bij de klant, een gewone pc aan de receptie, of moeten ook toestellen van poetspersoneel offline werken?

**Scope van modules**

8. **Koken** — gaat het om: (a) een restaurant/snackbar op de camping, (b) maaltijden/catering voor groepen, (c) keukenplanning voor personeel, of (d) iets anders?
9. **Winkelen/boodschappen** — gaat het om: (a) een campingwinkel met kassa voor gasten, (b) inkoop van voorraad voor de camping zelf, (c) een boodschappenservice voor gasten (pakket klaar bij aankomst), of combinaties?
10. **Vervoer** — eigen voertuigen en chauffeurs, externe taxibedrijven, of beide?
11. **Activiteiten** — enkel eigen activiteiten, of ook doorverkoop van externe aanbieders (commissie)?
12. Welke boekingsplatformen naast Airbnb: Booking.com, Expedia, Vrbo, Pitchup, ACSI, ANWB?
13. **Analyse & advies** — welke concrete beslissingen moet deze module ondersteunen?

**Commercieel**

14. Prijsmodel: per plaats/verblijf, per module, per gebruiker, of een combinatie?
15. Is de lokale installatie duurder dan SaaS (wat logisch zou zijn gezien de extra kosten)?

## 9. Volgende stappen

1. Openstaande vragen in §8.2 beantwoorden.
2. Strategische beslissing over het uitrolmodel (cloud-first met offline modus vs. volwaardige lokale installatie).
3. MVP afbakenen: welke modules in versie 1? (Voorstel ter discussie: K1–K10 + M2 + M4 + M5.)
4. Concurrentieanalyse.
5. Pas daarna: architectuur en technologiekeuze.
