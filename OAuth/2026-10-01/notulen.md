# Verslag Technisch Overleg OAuth

**Datum:** 27-10-2026

## Aanwezigen
 
- Alexander Green
- André van den Nouweland
- Bauke Rietveld
- Erwin Reinhoud
- Hans Hendrikman
- Heiko Hudig
- Lizzy Wellink
- Martin van der Plas
- Nil Barua
- Stas Mironov
- Tim van der Lippe
- Tristan Smits
 
## Afwezigen
 
- Arnoud Quanjer
- Bas Kooij
- Erwin Willemsen
- Frank Terpstra
- Frank van Es
- Hans Oostrom
- Jacob-Jan van Harten
- John Zwart
- Koos Boersma
- Martin Borgman
- Paul Dam
- Peter Haasnoot
- Rob Ulrich
- Ronald Coenen

## 1. Opening & mededelingen (vz)

Hartelijk welkom namens de voorzitter Nil Barua – Logius Standaarden, bij het Technisch Overleg NLgov OAuth. Nil zal het TO OAuth voortaan overnemen van Stas Mironov als voorzitter.

Mededelingen van de voorzitter:

- Personele mededeling vanuit Logius, Gegevensuitwisselingsteam Standaarden:
  - In herinnering brengend dat Martin van der Plas geen direct teamlid meer is maar ondertussen in dienst is getreden bij Logius als system architect bij ART Toegang en Wallet (T&W), Productiehuis. In die hoedanigheid en door betrokkenheid op de standaarden blijft hij bij dit Technisch overleg aangehaakt;
  - Bauke Rietveld nieuwe collega, heeft ervaring opgedaan op het gebied van afsprakenstelsels DSGO (Digigo) en INNOPAY als consultant, en meer dan 10 jaar ervaring als solution architect. Zijn onderwerpen zullen tzt bekend worden;
- Het vorige TO OAuth was d.d. 9-4-2026. Tussentijds is TO OAuth van juni jl. in afwachting van visievorming bij minBZK geannuleerd geweest om nu na genoeg nieuwe ontwikkelingen weer in oktober 2026 bij elkaar te komen;
- Gebruikersonderzoek loopt tot eind 2026 onder stakeholders die actief gebruik maken of gebruik willen maken van het profiel. De behandeling van de feedback komen we vandaag later op de agenda op terug. Begin 2027 zullen resultaten gedeeld worden.

  > **Aktiepunt:** TO in jan 2027

- Om inhoudelijke verbeteringen te kunnen doen heeft het beheerteam deelgenomen aan de Logius identity & access management hackathon om te kijken naar autorisatie en authenticatie standaarden;
- De voorzitter licht aan de hand van een sheet van de GDI (Generieke Digitale Infrastructuur) de domeinindeling toe: vier bestaande domeinen en een nieuw vijfde domein Publicatie. Het NLGov OAuth-profiel valt binnen het beheer van Logius onder het domein Toegang. De voorzitter deelt de ambitie om deze positionering te bestendigen en inhoudelijk verder uit te werken.
- Discussie TO-leden: de positionering is niet eenduidig, omdat het profiel zowel H2M- als M2M-toepassingen ondersteunt. Bij de authorization code flow, waarbij een gebruiker betrokken is (H2M), past het profiel bij Toegang. Bij de client credentials grant (M2M) ligt een relatie met Gegevensuitwisseling voor de hand, mede omdat OAuth in dat domein samen met Digikoppeling wordt toegepast. Een splitsing van het profiel langs deze lijn is als mogelijke oplossing genoemd.

> **Actiepunt:** nader uitzoeken en een voorstel terugkoppelen in het TO.

### Agenda

Agenda wordt gevolgd zoals voorgesteld [Overleg/OAuth/2026-10-01 at main · Logius-standaarden/Overleg · GitHub](https://github.com/Logius-standaarden/Overleg/tree/main/OAuth/2026-10-01)

Verslag van de vorige keer, d.d. 9-4-2026 is stilzwijgend zonder verdere aanpassingen goedgekeurd. Het tussenliggend TO-OAuth medio juni 2026 was geannuleerd.

## 2. Behandeling bespreekpunten OAuth [#135](https://github.com/Logius-standaarden/OAuth-NL-profiel/issues/135) (vz)

N.a.v. een ingebracht issue door Tristan Smits, en dank daarvoor, is een opmerking opgepakt op de strategische keuze hoe we omgaan met Client-authenticatie situatie in het profiel. Op dit moment verplichten we private key JWT binnen het profiel (MUST), maar we staan ook mutual TLS (TLS client OAuth RFC 8705) optioneel toe (MAY). Want als public Certificate Authority bv DigiCERT definitief stopt met client OAuth optie, met publieke authenticatie alleen server authenticatie en niet client authenticatie mag aanvragen. Public PKI wordt enkel nog voor serverauthenticatie gebruikt (EKU).

Verschillende marktpartijen bekeken en die zijn gestopt (of stoppen begin 2027) met als gevolg dat bij vernieuwing certificaten dan de mTLS verbindingen worden afgebroken omdat EKU enkel toegestaan is. Als de publieke Certificate Authorities (CA's) de optionele mTLS optie niet meer uitgeven straks dan krijg je dus de verplichte JWT.

**Samengevat:**

- **Optie A\*:** tls_client_auth halen uit het profiel, dus dat we leunen op de private key JWT als enige methode. Voorkomt dat je een uitval krijgt van de mTLS koppelingen, kanttekening Client authenticatie verlies je op transportniveau;
- **Optie B\*:** willen TLS Client behouden maar dan moeten we dus ook een Private Certificate Authority (PKIo), je moet wel al je ketenpartners 'dwingen' om in een private CA structuur aan te gaan. Voor de overheid is geen financiële beslissing, maar voor kleinere organisaties kan het een drempel opwerpen.

Beslissing die we willen nemen, A\*) willen we dit behouden binnen het profiel NLgov OAuth 2.0, of B\*) of uit het profiel halen, en specifiek specificeren, mTLS variant. DPOP variant sterker laten voorkomen in het profiel dan de RFC 8705.

Nieuwe versie iGov versie, kijken ze naar of RFC 8705 een optie is en houden DPOP (Proof of Possession tokens) als nieuwe richting. Als je een Client OAuth gebruikt, dan staat er niks over public of private.

Discussie in de groep TO-leden: op basis van de reacties uit het vorige TO is de wens het profiel in het algemeen meer gelijk te trekken met het iGov-profiel. Binnen iGov is over tls_client_auth (RFC 8705) nog geen definitieve keuze gemaakt. Daarom wordt gekozen om af te wachten wat iGov hiermee doet, en tls_client_auth voorlopig als optionele methode in het profiel te behouden. Private key JWT blijft de verplichte methode.

Daarnaast is opgemerkt dat overheden de voorkeur geven aan aansluiting bij internationale en Europese standaarden, vooral m.b.t. NLgov OIDC.

> **Actiepunt:** in het profiel een notitie opnemen dat publieke CA's de ondersteuning voor client-authenticatie (clientAuth EKU) in hun TLS-certificaten beëindigen, met een verwijzing naar Private CA's voor afnemers die deze vorm van client-authenticatie willen blijven gebruiken. De ontwikkelingen binnen iGov, waaronder Proof of Possession (DPoP), volgen.

Issue is inmiddels door Stas ingebracht bij iGov en wordt volgende bijeenkomst opgepakt: [Deprecation of TLS client authentication on Public CA's · Issue #99 · openid/igov](https://github.com/openid/igov/issues/99)

## 3. Thin Profile NLgov OAuth Preview [Thin profile #141](https://github.com/Logius-standaarden/OAuth-NL-profiel/pull/141) (vz)

Waar ligt de voorkeur voor de vorm van het profiel: addendum op iGov of fork behouden?

Ontwikkelingen van iGov of het profiel zo houden als het nu is? Zou ook een grote wijziging kunnen impliceren en dan zou het een 'major' worden en dus door de governance (MIDO) moeten. I.v.m. deze vraag 'addendum of de fork te behouden', misschien in de vorm van een werkgroep over nadenken?

Relaties getrokken met OIDC profiel. Stas houdt een betoog om vooral mee te liften met de modernisering van het OIDC profiel vanuit iGov. Uitgangspunt OAuth als basis en daar bovenop het OIDC profiel. Er zijn vooral op het OAuth profiel werkzaamheden geweest de afgelopen tijd.

> **Actiepunt:** addendum op iGov profiel plaatsen zodat een exercitie plaatsvindt, door analyse zie je wat er relevant is en wat wegvalt. Addendum inbrengen in het volgend TO.

## 4. FSC & NLgov OAuth samenhang (vz)

De status van de werkgroep is dat er nog een review wordt gedaan door RINIS over de voorgestelde use-cases m.b.t. gebruik van FSC en OAuth. Wat is de mening van het TO, is het verstandig om de twee te koppelen/combineren? Hoe wordt er gestaan in het Digikoppeling REST profiel FSC, daar waar het voorstel is afgeschoten met een beslisboom erin (Politie) om de kaders duidelijk te maken. FSC verwijst naar OAuth profiel slechts om de autorisation flow. Het FSC team en werkgroep heeft andere prioriteiten, momenteel focus op document-signing-service. Daar is geen aansluiting in te verwachten.

In de toekomst meer passief erin gaan zitten, de afhankelijkheid is er niet.

> **Actiepunt:** Wel kunnen we het aanhangig maken vanuit beleid (en houden tegen het opdrachtgeverschap), onderzoeksresultaten delen vanuit Logius. Op de programmeringstafel inbrengen.

## 5. Inleidend document profiel [#142](https://github.com/Logius-standaarden/OAuth-NL-profiel/issues/142) (vz)

Aangaande het inleidende document het NLgov OAuth profiel de vraag of daar behoefte aan is gezien het gebruikersonderzoek en de gesprekken die we hebben gevoerd met o.a. experts (Architecten) is ondervonden dat er veel technisch details bevat en niet altijd eenvoudig te begrijpen.

Aan het onderzoek willen we vooral overhouden dat we adoptie voorrang geven en daarmee is een inleidend document zinvol. Het document bevindt zich in 'work in progress' fase en kan nog altijd verbetering gebruiken. We streven naar een 1.0. versie en daarmee zou jullie commentaar/reviews van belang zijn.

We willen het inleidend document LDV (Logboek Dataverwerking) als voorbeeld willen volgen. En TO-lid voegt toe om een beslisboom op te nemen om te onderbouwen waarom dit een belangrijke standaard is en scenario's toelichten, samenvatten wat er speelt, profilering in PT GU of PT Toegang, etc. Aanvullend, lijntje leggen met NL API strategie, status op KP-API, internationale profielen. Zou verrijkt kunnen worden met use-cases.

Prioritering binnen het Logius team verder te bepalen.

> **Akkoord:** om op de backlog te zetten, maar wel een 'update' doen

## 6. Rondvraag en afsluiting

Overige onderwerpen waar interesse voor is:

- Zou ook DPOP/ Proof of Possession in het profiel opgenomen kunnen worden;
- Ook RAR voorstellen bij een iGov;
- Aandacht voor OIDC en volgen van Europese ontwikkelingen.

OpenID Connect (OIDC) is publiek, een volledig open standaard die vrij beschikbaar is voor het publiek. Iedereen kan de specificaties inzien, gebruiken en implementeren zonder licentiekosten - Open ID Foundation.

Mochten er nog personen geïnteresseerd zijn om deel uit te maken van het Technisch Overleg OAuth blijven van harte welkom via een aanmelding op [api@logius.nl](mailto:api@logius.nl).

Hartelijk dank voor uw aanwezigheid en bijdragen namens de voorzitter.

Sluiting van de vergadering 11:10 uur.

**Volgende vergadering staat gepland voor 14 januari 2027 van 10:00-11:15 uur**

## Actiepunten

G = gesloten / O = openstaand

| Datum/nr | Omschrijving | Verantwoordelijk | |
|---|---|---|---|
| 110424/02 | Toetsing of er sprake is van Excellent beheer bij het Forum Standaardisatie. Navraag doen. | Martin van der Plas | G |
| 090724/07 | Open ID Connect en iGOV wat het zijn en hoe het bij iGOV zit plus de relaties leggen. Ergo samenhangende set voor nieuwe versie 1.2. schrijven. | Martin vd P | O |
| 101024/10 | Use case token exchange rfc 8693 - Behoefte aan procesbeschrijvingen, over meerdere organisaties heen over API token exchange. Genoeg aanknopingspunten om deze binnen versie 1.2 op te pakken. | Heiko | |
| 090125/28 | Inleidend document, graag feedback/input.<br>NB. Is ook issue aangemaakt voor segmentering. | Alle TO-leden | G |
| 091025/29 | Domein architect Toegang, verouderde koppelvlakken punt, team GU Standaarden die een bijdrage leveren aan de strategie wat in een memo komt als discussiedocument | Logius 2026/2027? | O |
| 091025/30 | Update Beslisboom (van Politie) wordt beschikbaar gesteld, handig voor intern gebruik. | Stas | G |
| 091025/31 | Op functioneel toepassingsgebied de verduidelijking zoeken. 1) Vraag aan stakeholders om hun idee te delen? 2) Hoe zou je je het moeten verduidelijken (zonder beïnvloeding FSC) | Logius | G |
| 091025/32 | Functioneel toepassingsgebied. Afstemming met FSC m.b.t. conflicterend aspect machine-to-machine, verduidelijking/uitbreiding naar zowel users als machines (standaarden zoveel mogelijk op elkaar laten lijken) | Logius/Stas | G |
| 011026/33 | Resultaten gebruikersonderzoek delen in het TO. | Logius | O |
| 011026/34 | Positionering van het profiel (domein Toegang of Gegevensuitwisseling) nader uitzoeken en een voorstel terugkoppelen in het TO. | Logius | O |
| 011026/35 | In het profiel een notitie opnemen dat publieke CA's de ondersteuning voor client-authenticatie (clientAuth EKU) in hun TLS-certificaten beëindigen, met een verwijzing naar Private CA's| Logius | O |
| 011026/36 | Addendum op het iGov-profiel opstellen en inbrengen in het TO. | Logius | O |
| 011026/37 | Samenhang FSC en OAuth aanhangig maken vanuit beleid, onderzoeksresultaten delen en inbrengen op de Programmeringstafel. | Logius | O |
| 011026/38 | Inleidend document op de backlog zetten. | Logius | O |
