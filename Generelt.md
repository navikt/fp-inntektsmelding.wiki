# WIP – ikke ta i bruk før dokumentet er ferdigstilt
Dokumentasjonen for innsending av inntektsmeldinger som gjelder **foreldrepenger** og **svangerskapspenger**.

## Formål
I starten av 2026 fases Altinn 2 ut. Det innebærer at alle dagens tjenester for innsending av inntektsmelding – både maskinelt via LPS-systemer, og manuelt gjennom altinn 2 opphører.
Nav og Team Foreldrepenger har valgt å utvikle et nytt skjema på [nav.no](https://nav.no/arbeidsgiver). Nav vil i hovedsak gi arbeidsgivere beskjed om når Nav trenger inntektsmelding(heretter forespørsel). Nav trenger inntektsmelding for arbeidstakere, og frilansere som har søkt om Foreldrepenger eller Svangerskapspenger. Nav preutfyller inntektsmeldingsskjemaet med de data Nav har, og arbeidsgiver kan bekrefte eller endre. Ved endring av inntekt må årsak til endring oppgis.

## Interessenter
* Alle arbeidsgivere i Norge(sender inn inntektsmelding).
* LPS-leverandører, som vil integrere seg mot Altinn Dialogporten for å hente forespørsler maskinelt, og presentere disse videre til sine kunder(arbeidsgivere).

## Forespørsel om inntektsmelding
Når en arbeidstaker søker om foreldrepenger eller svangerskapspenger, sender Nav en forespørsel om inntektsmelding til arbeidsgiver. Arbeidsgiv er får varsel på mail eller sms.
Forespørslene vises både i arbeidsgivers saksoversikt på [nav.no/arbeidsgiver](https://www.nav.no/arbeidsgiver), og kan også leses maskinelt gjennom dialogporten APIer. 
(De maskinelle forespørslene inneholder en unik lenke til et forhåndsutfylt inntektsmeldingsskjema på nav.no som kan benyttes for innsending.)

Det er som hovedregel ikke mulig å sende inn en inntektsmelding uten en forespørsel. Det finnes et par unntak hvor arbeidsgiveren kan sende inn på nav.no uten å ha mottatt en forespørsel først. Dette gjelder kun for følgende tilfeller:
* nyansatte som mottar ytelse fra Nav
* arbeidstakere som ikke er registrert i Aa-registeret (for eksempel ambassadepersonell, fiskere og utenlandske arbeidstakere)

## Arbeidsflyt
Med innføringen av det nye skjemaet tar Nav et aktivt valg over når Nav trenger en inntektsmelding fra arbeidsgiveren og arbeidsgiverne må sende inn en ny inntektsmelding når denne forespørselen mottas. Dette var ikke praksis tidligere.

### Dagens flyt med min side - arbeidsgiver

```mermaid
sequenceDiagram
    participant Arbeidsgiver
    
    box rgba(255,192,203,0.4) Nav
        participant SkjemaNavNo as Min side - arbeidsgiver
        participant Saksbehandling as Saksbehandlingssystem
    end

    Saksbehandling->>SkjemaNavNo: Ny forespørsel om inntektsmelding
    activate SkjemaNavNo
    
    SkjemaNavNo-->>Arbeidsgiver: Varsel om ny forespørsel (e-post/SMS)
    
    Arbeidsgiver->>SkjemaNavNo: Send inntektsmelding
    SkjemaNavNo->>Saksbehandling: Inntektsmelding mottatt
    activate Saksbehandling
    Saksbehandling->>SkjemaNavNo: Lukk førespørsel
    deactivate SkjemaNavNo
    Saksbehandling->>Saksbehandling: Saksbehandling starter
    deactivate Saksbehandling
```

### Utvidet flyt med Altinn 3 Dialogporten
Ved innføringen av Altinn 3 Dialogporten blir det mulig for LPS-leverandørene å hente en liste over relevante forespørsler direkte fra Altinn.
Hver forespørsel vil inneholde en såkalt apiAction, med en lenke til skjemaet på nav.no som sluttbrukeren kan benytte for å sende inn en inntektsmelding.


```mermaid
sequenceDiagram
    box rgba(200,200,200,0.4) Arbeidsgiversystem
        participant Arbeidsgiver as Arbeidsgiver
        participant LPS
    end

    box rgba(173,216,230,0.4) Altinn 3
        participant Dialogporten
    end
    
    box rgba(255,192,203,0.4) Nav
        participant SkjemaNavNo as Min side - arbeidsgiver
        participant Saksbehandling as Saksbehandlingssystem
    end

    Saksbehandling->>SkjemaNavNo: Ny forespørsel om inntektsmelding
    activate SkjemaNavNo

    Saksbehandling->>Dialogporten: Ny forespørsel om inntektsmelding
    activate Dialogporten
    
    Dialogporten-->>LPS: Varsle om ny forespørsel (Altinn event)
    
    LPS->>Dialogporten: Hent forespørsler
    Dialogporten-->>LPS: Liste over forespørsler med lenke til skjema
        
    Arbeidsgiver->>SkjemaNavNo: Send inntektsmelding
    SkjemaNavNo->>Saksbehandling: Inntektsmelding mottatt
    activate Saksbehandling
    Saksbehandling->>SkjemaNavNo: Lukk førespørsel
    deactivate SkjemaNavNo
    Saksbehandling->>Dialogporten: Lukk førespørsel
    deactivate Dialogporten
    Saksbehandling->>Saksbehandling: Saksbehandling starter
    deactivate Saksbehandling
```

## Tilgangskontroll
TODO: Overfør fra sykepenger men ikke så detaljert.

## Dialogporten
Nav oppretter forespørsler i dialogporten for å tilby maskinell lesing av når nav trenger inntektsmeldinger. Dette gir LPS leverandørene en mulighet til gi oversikt over alle forespørsler fra Nav i sitt lønns og personalsystem, og komme direkte til innsendingsskjemaet for en preutfylt innteksmelding på Nav sine sider via lenken i forespørselen. 

Forespørslene som opprettes i dialogporten kan lese maskinelt via [Altinn dialogporten APIer](https://platform.tt02.altinn.no/dialogporten/swagger/index.html#/Enduser) eller ved å abonnere på events (se beskrivelse under eget kapittel).  

Kort forklart opprettes det en dialog på den organsiasjonen personen tilhører. Dialogen gir informasjon om at NAV trenger inntektsmelding for en person med navn og fødselsdato, og en status om at en handling kreves(RequiresAttention). Det opprettes en transmission(også kalt forsendelse) med en api action som informerer om at forespørselen gjelder foreldrepenger eller svangerskapspenger, og når ytelsen starter. I tillegg inneholder den en lenke(url) som ruter direkte til det preutfylte inntektsmeldingsskjemaet for personen det gjelder på nav.no/arbeidsgiver.  

Når arbeidsgiver har sendt inn inntektsmeldingen vil status på dialogen oppdateres til avsluttet(Completed), og beskrivelsen vil oppdateres til at inntektsmeldingen er mottatt hos Nav. Det vil opprettes en ny transmission om at Nav har mottatt inntektsmelding for ytelsen det gjelder, og stardato for ytelsen. Dersom arbeidsgiver ønsker å gjøre endringer kan det gjøres via urlen som fortsatt ligger i første den transmission som ble opprettet. Typisk endring kan være endring i refusjon, eller lønnsendring.

Det opprettes en ny dialog for hver forespørsel NAV trenger. Dersom Nav trenger en ny forespørsel for samme person og samme bedrift, men med ny startdato settes forrige forespørsel til utgått, og ny dialog opprettes.
Årsaker til av Nav ikke lenger trenger inntektsmelding kan være fordi søknaden trekkes, at startdato endres eller andre opplysninger som gjør at nye opplysninger kreves.

//Todo: skal vi legge inn et eksempel på en dialog?

## Abonnement på Altinn eventer
Når man har opprettet en systembruker for en ny kunde (se Tilgangskontroll), anbefaler vi at du oppretter et abonnement på Altinn-hendelser for kunden.
Etter hvert som en foreldrepengersak eller en svangerskapspengersak utvikler seg, vil Nav sende dialoger til arbeidsgiver gjennom Dialogporten. Nye dialoger, eller endringer i eksisterende dialoger, vil generere Altinn-hendelser som et lønns- og personalsystem kan motta varsler om — forutsatt at et abonnement er satt opp.

For å opprette et slikt abonnement må du autentisere deg med et systembruker-token med scopet altinn:events.subscribe, og sende en POST-forespørsel til: https://platform.tt02.altinn.no/events/api/v1/subscriptions

I forespørselen angir du:
- hvilket endepunkt du ønsker å motta hendelser på
- hvilken Altinn-ressurs du skal motta hendelser fra
- hvilken organisasjon abonnementet gjelder for

Mer informasjon finner du i Altinns API-dokumentasjon [her](https://docs.altinn.studio/nb/events/api/openapi/).

Her er et eksempel på hvordan en slik abonnement-request kan se ut:

```json
{
  "endPoint": "https://lps-system.no/endepunkt-for-mottak-av-altinn-eventer",
  "resourceFilter": "urn:altinn:resource:nav_foreldrepenger_inntektsmelding",
  "subjectFilter": "/organisation/{{kundens orgnr}}"
}
```

Her er et eksempel på hvordan et Altinn event fra Dialogporten kan se ut (hentet fra Altinn sin [Events-dokumentasjon](https://docs.altinn.studio/dialogporten/reference/events/)):

```json
{
    "specversion": "1.0",
    // Unique event id
    "id": "91f2388f-bd8c-4647-8684-fd9f68af5b15",
    // See tables above for possible types
    "type": "dialogporten.dialog.created.v1",
    // Timestamp for when the event occured in Dialogporten
    "time": "2025-02-19T08:00:06.4014168Z",
    // urn:altinn:resource:{serviceResource}
    "resource": "urn:altinn:resource:nav_foreldrepenger_inntektsmelding", 
    // Dialog-ID
    "resourceinstance": "f4e6df3c-7434-44c3-875e-8dca1cdf0b20",
    // Party
    "subject": "urn:altinn:organization:identifier-no::991825827",
    // URL to activity in Dialogporten
    "source": "https://platform.altinn.no/dialogporten/api/v1/enduser/dialogs/f4e6df3c-7434-44c3-875e-8dca1cdf0b20",
    // These are additional fields, if present in the dialog (all are optional).
    "data": { 
        "process": "urn:some:process:id",
        "precedingProcess": "urn:some:preceding:process:id"
    }
} 
```

## Maskinell tilgang til Forespørsel gjennom Dialogporten for LPS leverandører
TODO: Beskrivs at det finnes en api-action med lenke til skjema.



 
