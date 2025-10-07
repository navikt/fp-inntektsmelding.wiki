# WIP – ikke ta i bruk før dokumentet er ferdigstilt
Dokumentasjonen beskriver innsending av inntektsmeldinger som gjelder **foreldrepenger** og **svangerskapspenger**.

## Formål
I starten av 2026 fases Altinn 2 ut. Det innebærer at alle dagens tjenester for innsending av inntektsmelding – både maskinelt via LPS-systemer, og manuelt gjennom altinn 2 opphører.
Nav og Team Foreldrepenger har derfor valgt å utvikle et nytt skjema som er tilgjengelig direkte på [nav.no](https://nav.no/arbeidsgiver). Nav vil i hovedsak gi arbeidsgivere beskjed om når Nav trenger inntektsmelding (heretter forespørsel). Nav trenger inntektsmelding for arbeidstakere, og frilansere som har søkt om Foreldrepenger eller Svangerskapspenger. Nav preutfyller inntektsmeldingsskjemaet med de data Nav har, og arbeidsgiver kan bekrefte eller endre. Ved endring av inntekt må årsak til endring oppgis.

## Interessenter
* Alle arbeidsgivere i Norge (sender inn inntektsmelding).
* LPS-leverandører, som vil integrere seg mot Altinn Dialogporten for å hente forespørsler maskinelt, og presentere disse videre til sine kunder (arbeidsgivere).

## Forespørsel om inntektsmelding
Når en arbeidstaker søker om foreldrepenger eller svangerskapspenger, sender Nav en forespørsel om inntektsmelding til arbeidsgiver. Arbeidsgiver får varsel på mail eller sms.
Forespørslene vises både i arbeidsgivers saksoversikt på [nav.no/arbeidsgiver](https://www.nav.no/arbeidsgiver), og kan også leses maskinelt gjennom Altinn dialogporten APIer (de maskinelle forespørslene inneholder en unik lenke til et forhåndsutfylt inntektsmeldingsskjema på nav.no som kan benyttes for innsending).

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
    
    Dialogporten-->>LPS: Varsle om ny dialog (Altinn event)
    
    LPS->>Dialogporten: Hent dialoger
    activate LPS
    Dialogporten-->>LPS: Liste med relevante dialoger
    LPS->>Dialogporten: Hent dialog med lenke til skjema
    Dialogporten-->>LPS: Dialog med lenke til skjema
    Arbeidsgiver->>SkjemaNavNo: Bruker lenken til å sende inntektsmelding på nav.no
    SkjemaNavNo->>Saksbehandling: Inntektsmelding mottatt
    activate Saksbehandling
    Saksbehandling->>SkjemaNavNo: Lukk førespørsel
    deactivate SkjemaNavNo
    Saksbehandling->>Dialogporten: Lukk førespørsel
    deactivate Dialogporten
    deactivate LPS
    Saksbehandling->>Saksbehandling: Saksbehandling starter
    deactivate Saksbehandling
```


## Tilgangskontroll

Ved innsending i Altinn 2 måtte brukeren ha delegert tilgang til tjenesten `4936:1`, samt være registrert som representant for virksomheten inntektsmeldingen ble sendt på vegne av.

Med innføringen av ressursbasert tilgangskontroll i Altinn 3 vil løsningen kontrollere om brukeren som sender inn inntektsmeldingen har tilgang til ressursen `nav_foreldrepenger_inntektsmelding`, og om vedkommende har nødvendige roller i virksomheten. Denne kontrollen utføres av NAV ved kall mot Altinns autorisasjons-API.

På et senere tidspunkt vil ressursen `nav_foreldrepenger_inntektsmelding` inngå i én eller flere såkalte tilgangspakker, men dette er foreløpig ikke avklart.

I en overgangsperiode vil NAV kontrollere både tilgang til den gamle tjenesten og til den nye ressursen for å sikre en smidig overgang. Tilgangsstyring i Altinn 2 vil avvikles når plattformen fases ut i 2026.

Forenklet flytdiagram som beskriver tilgangskontroll:
```mermaid
sequenceDiagram
    participant Arbeidsgiver as Arbeidsgiver
    box rgba(173,216,230,0.4) Altinn
        participant Autorisasjon
    end
    box rgba(255,192,203,0.4) Nav
        participant SkjemaNavNo as Min side - arbeidsgiver
    end

    Arbeidsgiver->>SkjemaNavNo: Bruker lenken til å sende inntektsmelding på nav.no
    activate Arbeidsgiver
    activate SkjemaNavNo
    
    SkjemaNavNo->>Autorisasjon: Sjekk om bruker er autorisert
    activate Autorisasjon
    Autorisasjon-->>Autorisasjon: Har tilgang for bedrift X og ressurs?
    Autorisasjon->>SkjemaNavNo: Bruker autorisert
    deactivate Autorisasjon
    SkjemaNavNo->>Arbeidsgiver: 200 - Vis forhåndutfylt skjema for inntektsmelding
    deactivate SkjemaNavNo
    
    Arbeidsgiver->>SkjemaNavNo: Send inntektsmelding
    activate SkjemaNavNo
    SkjemaNavNo->>Autorisasjon: Sjekk om bruker er autorisert
    activate Autorisasjon
    Autorisasjon-->>Autorisasjon: Har tilgang for bedrift X og ressurs?
    Autorisasjon->>SkjemaNavNo: Bruker ikke autorisert
    deactivate Autorisasjon
    
    SkjemaNavNo-->>Arbeidsgiver: 401 - Bruker ikke autorisert
    deactivate Arbeidsgiver
    deactivate SkjemaNavNo
```


## LPS integrasjon

### Dialogporten
Nav oppretter forespørsler i dialogporten for å tilby maskinell lesing av når nav trenger inntektsmeldinger. Dette gir LPS leverandørene en mulighet til gi oversikt over alle forespørsler fra Nav i sitt lønns og personalsystem, og komme direkte til innsendingsskjemaet for en preutfylt innteksmelding på Nav sine sider via lenken i forespørselen. 

Forespørslene som opprettes i dialogporten kan lese maskinelt via [Altinn dialogporten APIer](https://platform.tt02.altinn.no/dialogporten/swagger/index.html#/Enduser) eller ved å abonnere på events (se beskrivelse under eget kapittel).  

Kort forklart opprettes det en dialog på den organsiasjonen personen tilhører. Dialogen gir informasjon om at NAV trenger inntektsmelding for en person med navn og fødselsdato, og en status om at en handling kreves(RequiresAttention). Det opprettes en transmission(også kalt forsendelse) med en api action som informerer om at forespørselen gjelder foreldrepenger eller svangerskapspenger, og når ytelsen starter. I tillegg inneholder den en lenke(url) som ruter direkte til det preutfylte inntektsmeldingsskjemaet for personen det gjelder på nav.no/arbeidsgiver.  

Når arbeidsgiver har sendt inn inntektsmeldingen vil status på dialogen oppdateres til avsluttet(Completed), og beskrivelsen vil oppdateres til at inntektsmeldingen er mottatt hos Nav. Det vil opprettes en ny transmission om at Nav har mottatt inntektsmelding for ytelsen det gjelder, og stardato for ytelsen. Dersom arbeidsgiver ønsker å gjøre endringer kan det gjøres via urlen som fortsatt ligger i første den transmission som ble opprettet. Typisk endring kan være endring i refusjon, eller lønnsendring.

Det opprettes en ny dialog for hver forespørsel NAV trenger. Dersom Nav trenger en ny forespørsel for samme person og samme bedrift, men med ny startdato settes forrige forespørsel til utgått, og ny dialog opprettes.
Årsaker til av Nav ikke lenger trenger inntektsmelding kan være fordi søknaden trekkes, at startdato endres eller andre opplysninger som gjør at nye opplysninger kreves.

Eksempel svar fra dialogporten:
<details>
  <summary>Eksempel</summary> 

```json
{
    "id": "0199050b-ecb8-70cd-b008-d02951c7924b",
    "revision": "90db3ea5-f999-48cb-91e1-bd5d07b6ab9d",
    "org": "nav",
    "serviceResource": "urn:altinn:resource:nav_foreldrepenger_inntektsmelding",
    "serviceResourceType": "genericaccessresource",
    "party": "urn:altinn:organization:identifier-no:311592882",
    "createdAt": "2025-09-01T11:31:31.6399620Z",
    "updatedAt": "2025-09-01T11:31:31.6399620Z",
    "contentUpdatedAt": "2025-09-01T11:31:31.6399620Z",
    "status": "RequiresAttention",
    "systemLabel": "Archive",
    "isApiOnly": false,
    "hasUnopenedContent": true,
    "content": {
        "title": {
            "value": [
                {
                    "value": "Inntektsmelding for Vrien Dusj (02.05.03)",
                    "languageCode": "nb"
                }
            ],
            "mediaType": "text/plain"
        },
        "summary": {
            "value": [
                {
                    "value": "Nav trenger inntektsmelding for å behandle søknad om foreldrepenger med startdato 2025-09-01.",
                    "languageCode": "nb"
                }
            ],
            "mediaType": "text/plain"
        }
    },
    "dialogToken": "*******",
    "fromServiceOwnerTransmissionsCount": 1,
    "fromPartyTransmissionsCount": 0,
    "transmissions": [
        {
            "id": "0199050b-ecb6-759e-ae3d-9ec4e908820e",
            "createdAt": "2025-09-01T11:31:31.6399620Z",
            "isAuthorized": true,
            "extendedType": "INNTEKTSMELDING",
            "type": "Request",
            "sender": {
                "actorType": "ServiceOwner"
            },
            "isOpened": false,
            "content": {
                "title": {
                    "value": [
                        {
                            "value": "Send inn inntektsmelding",
                            "languageCode": "nb"
                        }
                    ],
                    "mediaType": "text/plain"
                }
            },
            "attachments": [
                {
                    "id": "0199050b-ecb8-70cd-b03b-c91b3c24456d",
                    "displayName": [
                        {
                            "value": "Innsending av inntektsmelding på min side - arbeidsgiver hos Nav",
                            "languageCode": "nb"
                        }
                    ],
                    "urls": [
                        {
                            "url": "https://arbeidsgiver.intern.dev.nav.no/fp-im-dialog/381016ed-1cc3-42d6-97e4-34702c96c19d",
                            "mediaType": "nb",
                            "consumerType": "Gui"
                        }
                    ]
                }
            ]
        }
    ],
    // api-action med lenke til skjema
    "apiActions": [
        {
            "id": "0199050b-ecb8-70cd-b00b-1839cb1c6f49",
            "action": "read",
            "isAuthorized": true,
            "name": "Innsending av inntektsmelding for foreldrepenger med startdato 01.09.25",
            "endpoints": [
                {
                    "id": "0199050b-ecb8-70cd-b00c-b49b31c9f34e",
                    "url": "https://arbeidsgiver.intern.dev.nav.no/fp-im-dialog/381016ed-1cc3-42d6-97e4-34702c96c19d",
                    "httpMethod": "GET",
                    "deprecated": false
                }
            ]
        }
    ],
    "seenSinceLastUpdate": [
        {
            "id": "01990512-c6f2-74c2-8176-78b8fa46c53f",
            "seenAt": "2025-09-01T11:39:00.7223220Z",
            "seenBy": {
                "actorType": "PartyRepresentative",
                "actorName": "FATTIGMANN MODIG",
                "actorId": "urn:altinn:person:identifier-ephemeral:682b8b5327"
            },
            "isViaServiceOwner": false,
            "isCurrentEndUser": false
        },
        {
            "id": "01993a41-ff44-7783-a0e2-4959048a00e2",
            "seenAt": "2025-09-11T19:30:27.7802360Z",
            "seenBy": {
                "actorType": "PartyRepresentative",
                "actorId": "urn:altinn:systemuser:uuid:5137ac3f-c402-47f0-ba25-6103f53c5fa7"
            },
            "isViaServiceOwner": false,
            "isCurrentEndUser": true
        }
    ],
    "seenSinceLastContentUpdate": [
        {
            "id": "01990512-c6f2-74c2-8176-78b8fa46c53f",
            "seenAt": "2025-09-01T11:39:00.7223220Z",
            "seenBy": {
                "actorType": "PartyRepresentative",
                "actorName": "FATTIGMANN MODIG",
                "actorId": "urn:altinn:person:identifier-ephemeral:682b8b5327"
            },
            "isViaServiceOwner": false,
            "isCurrentEndUser": false
        },
        {
            "id": "01993a41-ff44-7783-a0e2-4959048a00e2",
            "seenAt": "2025-09-11T19:30:27.7802360Z",
            "seenBy": {
                "actorType": "PartyRepresentative",
                "actorId": "urn:altinn:systemuser:uuid:5137ac3f-c402-47f0-ba25-6103f53c5fa7"
            },
            "isViaServiceOwner": false,
            "isCurrentEndUser": true
        }
    ],
    "endUserContext": {
        "revision": "9d05c954-602f-411b-b01c-1991bdde3d23"
    }
}
```
</details>

### Abonnement på Altinn-hendelser
Når man har opprettet en systembruker for en ny kunde, anbefaler vi at du oppretter et abonnement på Altinn-hendelser for kunden.
Etter hvert som en foreldrepengersak eller en svangerskapspengersak utvikler seg, vil Nav sende dialoger til arbeidsgiver gjennom Dialogporten. Nye dialoger, eller endringer i eksisterende dialoger, vil generere Altinn-hendelser som et lønns- og personalsystem kan motta varsler om — forutsatt at et abonnement er satt opp.

For å opprette et slikt abonnement må du autentisere deg med et `systembruker`-token med scopet `altinn:events.subscribe`, og sende en POST-forespørsel til: https://platform.tt02.altinn.no/events/api/v1/subscriptions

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

Her er et eksempel på hvordan et Altinn event fra Dialogporten kan se ut (hentet fra Altinn sin [Events-dokumentasjon](https://docs.altinn.studio/nb/events/subscribe-to-events/)):

<details>
  <summary>Eksempel</summary> 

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

</details>


 
