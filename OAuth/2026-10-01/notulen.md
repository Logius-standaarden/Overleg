# Technisch Overleg OAuth

1 oktober 2026

## Aanwezigen

- Alexander Green
- André van den Nouweland
- Bauke Rietveld
- Erwin Reinhoud
- Hans Hendrikman
- Heiko Hudig
- Lizzy Wellink (secretaris)
- Martin van der Plas
- Nil Barua (voorzitter)
- Stas Mironov
- Tim van der Lippe
- Tristan Smits

## Mededelingen

Nil neemt vanaf dit overleg de voorzittersrol over van Stas.

Martin van der Plas is niet langer direct teamlid van Standaarden, maar werkt nu als system architect bij ART Toegang & Wallet. Hij blijft wel aangehaakt bij dit TO.

Bauke Rietveld is nieuwe collega. Hij heeft ervaring met afsprakenstelsels (DSGO/Digigo) en als solution architect.

Het TO van juni is geannuleerd geweest in afwachting van visievorming bij minBZK. Er is nu voldoende aanleiding om weer bij elkaar te komen.

Gebruikersonderzoek onder stakeholders loopt tot eind 2026. Resultaten worden begin 2027 gedeeld.

Het beheerteam heeft deelgenomen aan de Logius IAM-hackathon.

Discussie over de positionering van het NLgov OAuth-profiel binnen de GDI-domeinen. Het profiel ondersteunt zowel H2M (authorization code flow → domein Toegang) als M2M (client credentials → meer Gegevensuitwisseling). Een splitsing van het profiel langs deze lijn is als mogelijke oplossing genoemd. Nader uitzoeken en voorstel terugkoppelen.

Verslag van 9 april 2026 stilzwijgend goedgekeurd.

## Behandeling client-authenticatie / mTLS

Naar aanleiding van een issue van Tristan is de strategische keuze rond client-authenticatie besproken.

Momenteel is private key JWT verplicht (MUST) en mutual TLS (RFC 8705) optioneel (MAY). Publieke CA’s (o.a. DigiCert) stoppen of stoppen begin 2027 met clientAuth EKU. Daardoor gaan mTLS-verbindingen bij certificaatvernieuwing kapot.

Twee opties:
- **A**: `tls_client_auth` uit het profiel halen → alleen private key JWT. Voorkomt uitval, maar client-authenticatie op transportniveau valt weg.
- **B**: `tls_client_auth` behouden → Private CA (PKIo) nodig. Drempel voor kleinere organisaties (bijvoorbeeld door aanschaf- en onderhoudskosten).

Besloten om voorlopig `tls_client_auth` als optionele methode te behouden en af te wachten wat iGov doet. Private key JWT blijft de verplichte methode. In het profiel een notitie opnemen over het stoppen van clientAuth EKU bij publieke CA’s, met verwijzing naar Private CA’s. Ontwikkelingen rond DPoP binnen iGov volgen.

Issue is door Stas ingebracht bij iGov: [Deprecation of TLS client authentication on Public CA’s #99](https://github.com/openid/igov/issues/99).

## Thin Profile NLgov OAuth ([#141](https://github.com/Logius-standaarden/OAuth-NL-profiel/issues/141))

Discussie of het Nederlandse profiel beter als addendum op iGov kan, of dat de fork behouden moet worden. Een grote wijziging zou een major kunnen worden en dan via MIDO moeten.

Stas pleit ervoor vooral mee te liften met de modernisering van het OIDC-profiel vanuit iGov (OAuth als basis, daar bovenop OIDC).

**Actiepunt:** addendum op iGov-profiel maken (exercitie: wat is relevant en wat valt weg) en inbrengen in het volgende TO.

## FSC & NLgov OAuth samenhang

RINIS doet nog een review op de voorgestelde use-cases. FSC verwijst naar het OAuth-profiel alleen voor de authorization flow. Het FSC-team heeft andere prioriteiten (document-signing-service); structurele aansluiting is niet te verwachten.

In de toekomst meer passief volgen. Afhankelijkheid is er niet.

Wel aanhangig maken vanuit beleid / opdrachtgeverschap en onderzoeksresultaten delen op de programmeringstafel.

## Inleidend document profiel

Uit het gebruikersonderzoek en gesprekken met architecten blijkt dat het profiel technisch zwaar is en niet altijd makkelijk te begrijpen. Adoptie krijgt voorrang → een inleidend document is zinvol.

Document is nog work-in-progress, streven naar 1.0. Suggestie om het inleidend document van Logboek Dataverwerkingen (LDV) als voorbeeld te nemen en o.a. een beslisboom, scenario’s, relaties met NL API-strategie en internationale profielen toe te voegen.

Akkoord om op de backlog te zetten, wel een update doen.

## Rondvraag

Interesse in:
- DPoP / Proof of Possession in het profiel
- RAR voorstellen bij iGov
- Aandacht voor OIDC en Europese ontwikkelingen

Volgende vergadering: **14 januari 2027**, 10:00–11:15 uur.

## Actiepunten

- Resultaten gebruikersonderzoek delen in het TO van januari 2027.
- Positionering van het profiel (H2M vs M2M / domein Toegang of Gegevensuitwisseling) nader uitzoeken en voorstel terugkoppelen.
- In het profiel een notitie opnemen over het stoppen van clientAuth EKU bij publieke CA’s + verwijzing naar Private CA’s. Ontwikkelingen iGov/DPoP volgen.
- Addendum op iGov-profiel maken en inbrengen in het volgende TO.
- FSC & OAuth-samenhang aanhangig maken vanuit beleid / programmeringstafel.
- Inleidend document op de backlog zetten en een update doen (richting 1.0).
- :pushpin: **Huiswerk voor leden:** nadenken over de gewenste vorm van het profiel (addendum op iGov of fork behouden) zodat hier in januari een besluit over genomen kan worden.
