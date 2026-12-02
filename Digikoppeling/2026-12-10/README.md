<!-----------------------------







   :warning: Dit bestand wordt automatisch gegenereerd.
   :warning: Handmatige toevoegingen worden overschreven.







----------------------------->
# Technisch Overleg Digikoppeling

donderdag 10 december 2026

# Concept

## Agenda 

| Betreft                | Technisch Overleg Digikoppeling |
| ---------------------- | ------------------------------- |
| Vergaderdatum en -tijd | 10-12-2026, 10:00-12:00        |
| Vergaderplaats         | online                          |

| Tijd | Onderwerp |Spreker|
| --- | --- | --- |  
| 10:00| Welkom & Mededelingen <BR>   | Peter Haasnoot (Logius) |
| 10:05| [Verslag vorige vergadering](https://github.com/Logius-standaarden/Overleg/blob/main/Digikoppeling/2026-12-10/2026-9-24%20%20Verslag%20TO%20Digikoppeling%20v1.0.pdf)       |    Peter Haasnoot (Logius) |
|10:10 | [Digikoppeling Toekomstvisie](#digikoppeling-toekomstvisie--uitwerking-nav-themadag)| Peter Haasnoot (Logius) | 
|10:35 | [Update werkgroep Versiebeheer Digikoppeling/FSC standaard & implementaties](#versiebeheer-fsc)| Bas van Hengstum (Rechtspraak)  |
|10:55 | [Start KPAPI WG GraphQL](#graphql) |  Tim van der Lippe (Logius)  | 
|11:00 | Pauze |
|11:05 | [Releaseplanning Digikoppeling](#releaseplanning) |Peter Haasnoot (Logius)  |
|11:10 | [FSC Stand van zaken & Beheer](#fsc-signing-service-v100-concept)| Stas Mironov (Logius)|
|11:55 | Rondvraag / Afsluiting | Allen | 


## Aanmelden

Dit overleg is openbaar. Aanmelden kan door te mailen naar digikoppeling@logius.nl

## Onderwerpen

### Kleine wijzigingen
* fsc-logging [issue #14] [fix delegation claim and several misspellings](https://github.com/Logius-standaarden/fsc-logging/pull/14) (16 november 2026), _Status: Ter goedkeuring_
* fsc-core [issue #75] [Update figure titles and captions](https://github.com/Logius-standaarden/fsc-core/pull/75) (20 oktober 2026), _Status: Ter goedkeuring_
* fsc-logging [issue #6] [Voeg `trace_id` toe aan log record](https://github.com/Logius-standaarden/fsc-logging/issues/6) (19 februari 2026), _Status: Ter goedkeuring_

### Overige punten
* fsc-core [issue #76] [werk README bij](https://github.com/Logius-standaarden/fsc-core/pull/76) (2 december 2026), _Status: In bewerking_
* Digikoppeling-Koppelvlakstandaard-REST-API [issue #68] [Fsc signing service verduidelijken voor DK](https://github.com/Logius-standaarden/Digikoppeling-Koppelvlakstandaard-REST-API/pull/68) (1 december 2026), _Status: Ter goedkeuring_
* fsc-core [issue #74] [Add delegator type](https://github.com/Logius-standaarden/fsc-core/pull/74) (6 oktober 2026), _Status: In bewerking_
* OIN-Stelsel [issue #52] [SubOIN niet onder externe numer reeksen](https://github.com/Logius-standaarden/OIN-Stelsel/pull/52) (15 september 2026), _Status: Gereed_
* OIN-Stelsel [issue #51] [Verwijder geldigheidsduur SubOIN](https://github.com/Logius-standaarden/OIN-Stelsel/pull/51) (10 september 2026), _Status: Gereed_
* OIN-Stelsel [issue #49] [RFC ... Aanpassen term brinnummer](https://github.com/Logius-standaarden/OIN-Stelsel/issues/49) (3 september 2026), _Status: Gereed_
* fsc-logging [issue #11] [Voeg `trace_id` en `span_id` optioneel toe aan log records](https://github.com/Logius-standaarden/fsc-logging/pull/11) (15 juli 2026), _Status: Ter goedkeuring_

## Toelichting


## Digikoppeling Toekomstvisie : Uitwerking nav Themadag 

Zie Notitie [Toekomstbeeld Digikoppeling](https://github.com/Logius-standaarden/Digikoppeling-Toekomstvisie/blob/main/Toekomstvisie_Digikoppeling.md)

In het vorige Technisch Overleg 24/9 is de eerste versie van de notitie besproken en konden de deelnemers zich vinden in de geschetste invulling en richting. De werkgroep toekomstvisie heeft de tekst aangevuld / aangescherpt.

_De TO leden wordt gevraagd in te stemmen met het Toekomstbeeld, bij goedkeuring zal deze publiek worden geconsulteerd en voorgelegd aan de MIDO programmeringstafel Gegevensuitwisseling_



## GraphQL

Onderzoek GraphQL is opgenomen op de Digikoppeling Roadmap voor kwartaal 2026-4 : [Onderzoek GraphQL](https://gitdocumentatie.logius.nl/publicatie/dk/roadmap/2026-2027/#onderzoek-uitbreiding-digikoppeling-met-graphql)

Vanuit programma [Gemeenschappelijke Bronontsluiting (GBO)](https://ictu.github.io/GBO/latest/) is specifiek gevraagd naar de mogelijkheden om GraphQL ook status te geven binnen de GDI standaarden;

Omdat GraphQL een waardevolle standaard is voor data resource georiënteerde architectuur is deze ook in de voorgestelde toekomstvisie opgenomen als een kandidaat voor opname onder Digikoppeling;
Er zijn ook al ideeën over wat waardevol is om in een GraphQL profiel op te nemen : bv het standaardiseren van error afhandeling;

Vorig TO hebben de leden ingestemd met het voorstel om na te gaan of binnen het Kennisplatform API's  hiervoor een Werkgroep kan worden opgezet;

 In de laatste bijeenkomst van het Kennisplatform API's is een sessie gewijd aan GraphQL,  er was belangstelling om een werkgroep te starten om inzet en mogelijkheden voor profilering verder te onderzoeken. 

_De leden van het TO worden opgeroepen om deel te nemen aan de WG GraphQL - of hiervoor binnen de eigen organisatie na te gaan of een collega kan deelnemen_ 

Ter informatie:
Op developer.overheid heeft Joost Farla een aantal artikelen geschreven over GraphQL

- https://developer.overheid.nl/blog/2026/07/30/graphql-1-introductie
- https://developer.overheid.nl/blog/2026/08/18/graphql-2-flexibiliteit-en-limieten
- https://developer.overheid.nl/blog/2026/08/26/graphql-3-schema-ontwerp
- https://developer.overheid.nl/blog/2026/09/02/graphql-4-afwegingskader


## Versiebeheer FSC

De werkgroep versiebeheer stelt voor de volgende formulering te gebruiken:

### Operationele afspraken voor FSC 

#### FSC standaard

Tussen opeenvolgende major releases van de FSC standaard wordt minimaal een termijn van 1 jaar aangehouden. 
(Hier kan van worden afgeweken om zwaarwegende redenen,  bijvoorbeeld aanpassingen in het kader van beveiliging)  

#### FSC implementaties

Implementaties van FSC volgen de standaard volgens een N, N-1 systematiek:

Als een nieuwe FSC standaard versie N uitkomt dienen partijen binnen 1 jaar over te stappen in hun implementatie naar de nieuwe versie N.
De vorige versie van de standaard (versie N-1) wordt in implementaties dus alleen in het overgangsjaar nog ondersteund/toegestaan.

Toelichting:
Bij het uitbrengen van nieuwe versies van de FSC standaard neemt het aantal implementaties van verschillende versies in gebruik bij partijen veelal toe. Het probleem hierbij is:
- Aanbieders kunnen implementaties van oude versies niet uitschakelen zolang afnemers nog niet over zijn;
- Afnemers zijn doorgaans afhankelijk van meerdere aanbieders, zolang deze nog niet allemaal over zijn op een nieuwe versie moeten meerdere implementaties van (verouderde) versies worden onderhouden;

De N,N-1 afspraak lost dit probleem op en zorgt ervoor dat partijen bijblijven met de laatste versie van de standaard;

NB In het Technisch overleg Digikoppeling 24/9/2026 is dit onderwerp besproken en was men het eens met een N, N-1 aanpak. Hoe de afspraak verder kan worden
geformaliseerd wordt nog onderzocht;

_De leden van het TO wordt gevraagd in te stemmen met deze formulering en hun mening te geven over de operationalisering en formalisering in de discussie_

## Releaseplanning

Zie [Releaseplanning Digikoppeling](https://github.com/orgs/Logius-standaarden/projects/4/views/1
Hierin opgenomen : [Nieuwe versie DK Grote berichten standaard incl. POLL functionaliteit](https://logius-standaarden.github.io/Publicatie-Preview/Digikoppeling-Koppelvlakstandaard-GB/consultatie/poll/)

_De leden van het TO wordt gevraagd in te stemmen met de releaseplanning, de volgende versie van Digikoppeling zal dan met deze onderdelen daarin opgenomen publiek worden geconsulteerd_

## FSC Signing Service (v1.0.0, concept)

__[aktualiseren[__
FSC Signing Service is een extensie op FSC Core waarmee organisaties zonder eigen FSC Manager toch als Delegator kunnen deelnemen aan een FSC Group. Een Signing Service is zelf een Peer die een multi-tenant Manager exploiteert en namens Managed Peers Contracten aanmaakt, ontvangt en ondertekent. 
Ondertekenen kan pas nadat een bevoegd vertegenwoordiger zich heeft geauthenticeerd via een vertrouwde authenticatiedienst (bv eHerkenning of eIDAS); de handtekening bevat een authentication proof zonder persoonsgegevens, dat andere Peers via de audit trail API kunnen verifiëren. 
De scope is beperkt - de Delegatee en de niet-gedelegeerde provider houden een eigen Manager. De extensie vervangt `External Contract Reference` door cryptografisch verifieerbare delegatie.

- [het conceptdocument](https://gitlab.com/rinis-oss/fsc/signing-service/-/blob/main/docs/fsc-signing-service-extension-v1.0.0.md?ref_type=heads&plain=0)
- [Notulen FSC sub-WG](https://github.com/Logius-standaarden/Overleg/blob/main/FSC/notulen/20260716.md#3-demonstratie-proof-of-concept-signing-service)
- [Presentatie](https://github.com/Logius-standaarden/Overleg/blob/main/FSC/presentaties/hld.pdf)
