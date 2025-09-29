# WIP – ikke ta i bruk før dokumentet er ferdigstilt
Dokumentasjonen for innsending av inntektsmeldinger som gjelder **foreldrepenger** og **svangerskapspenger**.

## Formål
I starten av 2026 fases Altinn 2 ut. Det innebærer at alle dagens tjenester for innsending av inntektsmelding – både maskinelt via LPS-systemer, og manuelt gjennom altinn 2 opphører.
Nav og Team Foreldrepenger har valgt å utvikle et nytt skjema på [nav.no](https://nav.no/arbeidsgiver). Nav vil i hovedsak gi arbeidsgivere beskjed om når Nav trenger inntektsmelding(heretter forespørsel). Nav trenger inntektsmelding for arbeidstakere, og frilansere som har søkt om Foreldrepenger eller Svangerskapspenger. Nav preutfyller inntektsmeldingsskjemaet med de data Nav har, og arbeidsgiver kan bekrefte eller endre. Ved endring av inntekt må årsak til endring oppgis.

## Interessenter
* Alle arbeidsgivere i Norge(sender inn inntektsmelding).
* LPS-leverandører, som vil integrere seg mot Altinn Dialogporten for å hente forespørsler maskinelt, og presentere disse videre til sine kunder(arbeidsgivere).

## Arbeidsflyt
Med innføringen av det nye skjemaet tar Nav et aktivt valg over når Nav trenger en inntektsmelding fra arbeidsgiveren og arbeidsgiverne må sende inn en ny inntektsmelding når denne forespørselen mottas. Dette var ikke praksis tidligere.

* TODO: skjema/tegning med flytt + forklaring på hvordan en forespørsel oppstår.

## Forespørsel om inntektsmelding
Når en arbeidstaker søker om foreldrepenger eller svangerskapspenger, sender Nav en forespørsel om inntektsmelding til arbeidsgiver.
Forespørslene vises både i arbeidsgivers saksoversikt på [nav.no/arbeidsgiver](https://www.nav.no/arbeidsgiver), og kan lese maskinelt gjennom dialogporten APIer. 
(De maskinelle forespørslene inneholder en unik lenke til et forhåndsutfylt skjema på nav.no, og denne lenken må benyttes ved innsending.)

Det er som hovedregel ikke mulig å sende inn en inntektsmelding uten en forespørsel. Det finnes et par unntak hvor arbeidsgiveren kan sende inn på nav.no uten å ha mottatt en forespørsel først. Dette gjelder kun for følgende tilfeller:
* nyansatte som mottar ytelse fra Nav
* arbeidstakere som ikke er registrert i Aa-registeret (for eksempel ambassadepersonell, fiskere og utenlandske arbeidstakere)

# Tilgangskontroll
TODO: Overfør fra sykepenger men ikke så detaljert.

# Dialogporten
Når Nav ber om inntektsmelding opprettes en melding på personen og organsiasjonen personen jobber i dialogporten. Meldingen har et  på organsiasjonen personen arbeider. Dialogens tittel vil være "Inntektsmelding for <navn og fødselesdato>. i dialogporten. Dialogen inneholder en kort beskrivelse av 
TODO: Beskriv hvordan vi bruker dialogporten - status endringer - transmissions - generel beskrivelse av flyt

# Abonnement på Altinn eventer
TODO: Kort beskrivelse av prosessen og at de må bruke nav_foreldrepenger_inntektsmelding ressurs + lenke til altinn doc.
Beskriv forskjellen mellom pull og push meldinger og begrensning av pull 

# Maskinell tilgang til Forespørsel gjennom Dialogporten for LPS leverandører
TODO: Beskrivs at det finnes en api-action med lenke til skjema.



 
