## Digikoppeling Toekomstvisie : Uitwerking nav Themadag 

Zie Notitie [Toekomstbeeld Digikoppeling](https://github.com/Logius-standaarden/Digikoppeling-Toekomstvisie/blob/main/Toekomstvisie_Digikoppeling.md)

In het vorige Technisch Overleg 24/9 is de eerste versie van de notitie besproken en konden de deelnemers zich vinden in de geschetste invulling en richting. De werkgroep toekomstvisie heeft de tekst aangevuld / aangescherpt.

Een specifiek bespreekpunt is : Datum Einde Ondersteuning in [Life cycle management op huidige koppelvlak standaarden](https://github.com/Logius-standaarden/Digikoppeling-Toekomstvisie/blob/main/Toekomstvisie_Digikoppeling.md#61-life-cycle-management-op-huidige-koppelvlak-standaarden) 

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

Zie [Releaseplanning Digikoppeling](https://github.com/orgs/Logius-standaarden/projects/4/views/1)

Hierin opgenomen : [Nieuwe versie DK Grote berichten standaard incl. POLL functionaliteit](https://logius-standaarden.github.io/Publicatie-Preview/Digikoppeling-Koppelvlakstandaard-GB/consultatie/poll/)

_De leden van het TO wordt gevraagd in te stemmen met de releaseplanning, de volgende versie van Digikoppeling zal dan met deze onderdelen daarin opgenomen publiek worden geconsulteerd_

## FSC Core & Logging: Kleine beheer patches

- De readmes van alle documenten rondom FSC zijn vernieuwd.
- De titels en bijschriften van de diagrammen in FSC Core zijn bijgewerkt, zodat ze aansluiten bij de huidige terminologie van de standaard (bv. "Create a Contract with a ServiceConnectionGrant" in plaats van "Create an authorization to connect"). 
- FSC Logging had nog steeds referenties naar oude `cdi claim`, deze is vervangen met `act` en`sub` om beter aan te sluiten bij de conventionele begrippen rondom delegatie.
- Wat referenties naar concept documenten zijn ook verwijderd.
- Het concept `Profile` is samengevoegd met `Group`.
- Verouderde foutcodes zijn ook verwijderd van de Outway
- Spelfouten verbeterd

## FSC Core: Delegator type
Wijzigingsvoorstel: [Add delegator type](https://github.com/Logius-standaarden/fsc-core/pull/74)

De Delegator krijgt een type (`delegator.type`), welke standaard de `DELEGATOR_TYPE_DELEGATOR` blijft. Extensies kunnen hiermee eigen Delegator types (en Grant types) toevoegen; dit is primair nodig voor de FSC Signing Service extensie. Contracten met een niet ondersteund type worden afgewezen met een nieuwe foutcode. Dit is om backwards-compatibility te waarborgen.

## FSC Signing Service (v1.0.0, concept)
FSC Signing Service is een extensie op FSC Core waarmee organisaties zonder eigen FSC Manager toch als Delegator kunnen deelnemen aan een FSC Group. Een Signing Service is zelf een Peer die een multi-tenant Manager exploiteert en namens Managed Peers Contracten aanmaakt, ontvangt en ondertekent. 
Ondertekenen kan pas nadat een bevoegd vertegenwoordiger zich heeft geauthenticeerd via een vertrouwde authenticatiedienst (bv eHerkenning of eIDAS); de handtekening bevat een authentication proof zonder persoonsgegevens, dat andere Peers via de audit trail API kunnen verifiëren. 
De scope is beperkt - de Delegatee en de niet-gedelegeerde provider houden een eigen Manager. De extensie vervangt `External Contract Reference` door cryptografisch verifieerbare delegatie.

- [het conceptdocument](https://gitlab.com/rinis-oss/fsc/signing-service/-/blob/main/docs/fsc-signing-service-extension-v1.0.0.md?ref_type=heads&plain=0)
- [Notulen FSC sub-WG](https://github.com/Logius-standaarden/Overleg/blob/main/FSC/notulen/20260716.md#3-demonstratie-proof-of-concept-signing-service)
- [Presentatie](https://github.com/Logius-standaarden/Overleg/blob/main/FSC/presentaties/hld.pdf)

## FSC Logging: standaardisatie met andere logging standaarden
Wijzigingsvoorstel: [Voeg `trace_id` en `span_id` optioneel toe aan log records](https://github.com/Logius-standaarden/fsc-logging/pull/11)

Vorig TO zijn er meerdere vragen binnengekomen over het feit dat FSC Logging nog niet compatibel zou zijn met andere logging standaarden binnen de GDI en FDS (LDV en ADL).
De integratie met `trace_id` miste - deze hebben we nu toegevoegd. Verder was het voorstel om de `parent-id` over te nemen als `span-id` voor de logregel. Daarmee is het mogelijk voor FSC logging om in te toekomst hier naar te verwijzen met eigenlijk logregels die als `parent-span-id` het `span-id` hebben van het request.

Deze changes zijn alleen nog niet geimplementeerd in openFSC. De verwachting is dat het niet heel lastig zou moeten zijn en wij gaan proberen om dit voor de start van de mogelijke publieke consultatie af te hebben.

⁠

