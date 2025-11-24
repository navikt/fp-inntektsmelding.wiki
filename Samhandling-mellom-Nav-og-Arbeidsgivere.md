## Formål
I starten av 2026 fases Altinn 2 ut. Det innebærer at alle dagens tjenester for innsending av inntektsmelding opphører, både maskinelt via LPS-systemer og manuelt gjennom Altinn 2.

Nav og Team Foreldrepenger har derfor valgt å utvikle et nytt skjema som er tilgjengelig direkte på [nav.no](https://nav.no/arbeidsgiver) (heretter kalt Min side - arbeidsgiver).

Nav vil i hovedsak gi arbeidsgivere beskjed om når det trengs inntektsmelding (heretter kalt forespørsel).

Nav trenger inntektsmelding for arbeidstakere som har søkt om Foreldrepenger eller Svangerskapspenger. 

Nav ferdigutfyller inntektsmeldingsskjemaet med de data Nav har, og arbeidsgiver kan bekrefte eller endre. Ved endring av inntekt må årsak til endring oppgis.

## Interessenter
* Alle arbeidsgivere i Norge (sender inn inntektsmelding).
* LPS-leverandører, som vil integrere seg mot Altinn Dialogporten for å hente forespørsler maskinelt, og presentere disse videre til sine kunder (arbeidsgivere).

## Forespørsel om inntektsmelding
Når en arbeidstaker søker om foreldrepenger eller svangerskapspenger, sender Nav en forespørsel om inntektsmelding til arbeidsgiver. Arbeidsgiver får varsel på mail eller sms.
Forespørslene vises både i arbeidsgivers saksoversikt på Min side - arbeidsgiver, og kan også leses maskinelt gjennom Altinns dialogporten APIer (de maskinelle forespørslene inneholder en unik lenke til et forhåndsutfylt inntektsmeldingsskjema på nav.no som kan benyttes for innsending).

Det er som hovedregel ikke mulig å sende inn en inntektsmelding uten en forespørsel. Det finnes et par unntak hvor arbeidsgiveren kan sende inn på nav.no uten å ha mottatt en forespørsel først. Dette gjelder kun for følgende tilfeller:
* nyansatte som mottar ytelse fra Nav
* arbeidstakere som ikke er registrert i Aa-registeret (for eksempel ambassadepersonell, fiskere og utenlandske arbeidstakere)

## Arbeidsflyt
Etter innføring av nytt skjema for inntektsmelding i oktober 2024 vil Nav informere arbeidsgiver gjennom varsler når inntektsmelding trengs. Dette var ikke praksis tidligere.

### Dagens flyt med Min side - arbeidsgiver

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
    Saksbehandling->>SkjemaNavNo: Førespørsel settes til ferdig
    deactivate SkjemaNavNo
    Saksbehandling->>Saksbehandling: Saksbehandling starter
    deactivate Saksbehandling
```

### Utvidet flyt med Altinn 3 Dialogporten
> [!WARNING]
> Løsningen er foreløpig ikke tilgjengelig i produksjon, men kan testes av leverandører i Navs testmiljø.

Ved innføringen av Altinn 3 Dialogporten blir det mulig for LPS-leverandørene å hente en liste over relevante forespørsler direkte fra Altinn.
Hver forespørsel vil inneholde en såkalt API action, med en lenke til skjemaet på nav.no som arbeidsgiveren kan benytte for å sende inn en inntektsmelding.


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
    Saksbehandling->>SkjemaNavNo: Førespørsel settes til ferdig
    deactivate SkjemaNavNo
    Saksbehandling->>Dialogporten: Førespørsel settes til ferdig
    deactivate Dialogporten
    deactivate LPS
    Saksbehandling->>Saksbehandling: Saksbehandling starter
    deactivate Saksbehandling
```


## Tilgangskontroll

Ved innsending i Altinn 2 må brukeren ha delegert tilgang til tjenesten `4936:1`, samt være registrert som representant for virksomheten inntektsmeldingen ble sendt på vegne av.

Med innføringen av ressursbasert tilgangskontroll i Altinn 3 vil løsningen kontrollere om brukeren som sender inn inntektsmeldingen har tilgang til ressursen `nav_foreldrepenger_inntektsmelding`, og om vedkommende har nødvendige roller i virksomheten. Denne kontrollen utføres av Nav ved kall mot Altinns autorisasjons-API.

På et senere tidspunkt vil ressursen `nav_foreldrepenger_inntektsmelding` inngå i én eller flere såkalte tilgangspakker, men dette er foreløpig ikke avklart.

I en overgangsperiode vil Nav kontrollere både tilgang til den gamle tjenesten og til den nye ressursen for å sikre en smidig overgang. Tilgangsstyring i Altinn 2 vil avvikles når plattformen fases ut i 2026.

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
> [!WARNING]
> Løsningen er foreløpig ikke tilgjengelig i produksjon, men kan testes av leverandører i Navs testmiljø.

### Dialogporten
Nav oppretter forespørsler i dialogporten for å tilby maskinell lesing av når Nav trenger inntektsmeldinger. Dette gir LPS leverandørene en mulighet til gi oversikt over alle forespørsler fra Nav i sitt lønns- og personalsystem, og komme direkte til innsendingsskjemaet for en ferdigutfylt innteksmelding på Nav sine sider via lenken i forespørselen. 

Forespørslene som opprettes i dialogporten kan leses maskinelt via [Altinn dialogporten APIer](https://platform.tt02.altinn.no/dialogporten/swagger/index.html#/Enduser) og/eller ved å abonnere på Altinn-hendelser (se beskrivelse under eget kapittel).  

Kort forklart opprettes det en dialog på den organsiasjonen personen tilhører. Dialogen gir informasjon om at Nav trenger inntektsmelding for en person med navn og fødselsdato, og en status om at en handling kreves (`RequiresAttention`). Dialogen inneholder også informasjon om fødselsenummer i feltet externalReference. Denne kan benyttes hvis man trenger å koble en dialog til en person i et annet system. Det opprettes en transmission (også kalt forsendelse) med en API action som informerer om at forespørselen gjelder foreldrepenger eller svangerskapspenger, og når ytelsen starter. I tillegg inneholder den en lenke (url) som ruter direkte til det ferdigutfylte inntektsmeldingsskjemaet for personen det gjelder på [Min side - arbeidsgiver](https://nav.no/arbeidsgiver).  

Når arbeidsgiver har sendt inn inntektsmeldingen vil status på dialogen oppdateres til avsluttet (`Completed`), og beskrivelsen vil oppdateres til at inntektsmeldingen er mottatt hos Nav. Det vil opprettes en ny såkalt transmission om at Nav har mottatt inntektsmelding for ytelsen det gjelder, og startdato for ytelsen. Dersom arbeidsgiver ønsker å gjøre endringer kan det gjøres via urlen som fortsatt ligger i den første transmission som ble opprettet. Typisk endring kan være endring i refusjon, eller lønnsendring.

Det opprettes en ny dialog for hver forespørsel Nav trenger. Dersom Nav trenger en ny forespørsel for samme person og samme bedrift, men med ny startdato settes forrige forespørsel til utgått, og ny dialog opprettes.
Årsaker til av Nav ikke lenger trenger inntektsmelding kan være fordi søknaden trekkes, at startdato endres eller andre opplysninger som gjør at nye opplysninger kreves.

### **Skjematisk oversikt over forespørsler i dialogporten**

En forespørsel om inntektsmelding representeres av entiteten Dialog.
En hendelse på en forespørsel representeres av entiteten transmission. Transmission inneholder attachements med url til skjemaer eller kvittering på innsendt inntektsmelding.
En transmission vil påvirke statusen på dialogen, og beskrivelsen på dialogen.
Dialogens status forteller om forespørselen krever oppmerksomhet, er fullført, eller er utgått.

Extended status settes i tilfeller der dialogens status ikke gir nok informasjon om tilstanden på forespørselen.

| Beskrivelse                             | Hva skjer                                         | Dialog                                                       | Transmission inneholder                                                |
|:----------------------------------------|:--------------------------------------------------|:-------------------------------------------------------------|------------------------------------------------------------------------|
| Nav trenger inntektsmelding             | Dialog og transmission opprettes                  | "status": "REQUIRES_ATTENTION"                               | Attachement - url til innsendingsskjema på nav.no.arbeidsgiverportalen |
|                                         |                                                   | "externalReference": "00000000000"                           | Fødselsnummer på ansatt som Nav trenger innntektsmelding av            |
| Nav har mottatt inntektsmelding         | Ny transmission opprettes                         | "status": "COMPLETED"                                        | Attachement - url til å hente innsendt inntektsmelding som pdf         |   
| Nav trenger ikke lenger inntektsmelding | Ny transmission opprettes                         | "status": "NOT_APPLICABLE"<br/>"extendedStatus": "Expired"   | Informasjon om at inntektsmeldingen ikke lenger er nødvendig           ||                                         |                                                   |                                                                        |

<details>
  <summary>Eksempel svar fra dialogporten:</summary> 

```json
**Nav trenger inntektsmelding:**
{
  "id": "019ab606-ad3c-72ab-97d6-ac602eed5227",
  "revision": "cc58d0f7-efd0-4b09-9301-5ab232886ee5",
  "org": "nav",
  "serviceResource": "urn:altinn:resource:nav_foreldrepenger_inntektsmelding",
  "serviceResourceType": "genericaccessresource",
  "party": "urn:altinn:organization:identifier-no:311536753",
  "externalReference": "30490686076", //Fødselsnummer til den personen Nav trenger inntektsmeldingen for
  "createdAt": "2025-11-24T13:21:22.2364010Z",
  "updatedAt": "2025-11-24T13:21:22.2364010Z",
  "contentUpdatedAt": "2025-11-24T13:21:22.2364010Z",
  "status": "RequiresAttention",
  "systemLabel": "Default",
  "isApiOnly": false,
  "hasUnopenedContent": true,
  "content": {
    "title": {
      "value": [
        {
          "value": "Inntektsmelding for Sein Råvare (30.09.06)",
          "languageCode": "nb"
        }
      ],
      "mediaType": "text/plain"
    },
    "summary": {
      "value": [
        {
          "value": "Nav trenger inntektsmelding for å behandle søknad om foreldrepenger med startdato 2025-11-26.",
          "languageCode": "nb"
        }
      ],
      "mediaType": "text/plain"
    }
  },
  "fromServiceOwnerTransmissionsCount": 1,
  "fromPartyTransmissionsCount": 0,
  "transmissions": [
    {
      "id": "019ab606-ad3b-7514-949c-70449c03c7af",
      "createdAt": "2025-11-24T13:21:22.2364010Z",
      "extendedType": "INNTEKTSMELDING",
      "type": "Request",
      "sender": {
        "actorType": "ServiceOwner"
      },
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
      "isOpened": false,
      "attachments": [
        {
          "id": "019ab606-ad3c-72ab-9801-b89b656311b9",
          "displayName": [
            {
              "value": "Innsending av inntektsmelding på min side - arbeidsgiver hos Nav",
              "languageCode": "nb"
            }
          ],
          "urls": [
            {
              "id": "019ab606-ad3c-72ab-9816-15bb34bccd18",
              "url": "https://arbeidsgiver.ekstern.dev.nav.no/fp-im-dialog/3b0c6449-5870-42bd-834b-bb833cc26048",
              "mediaType": "nb",
              "consumerType": "Gui"
            }
          ]
        }
      ]
    }
  ],
// API action med lenke til skjema
  "apiActions": [
    {
      "id": "019ab606-ad3c-72ab-97dc-d8942eaba4e0",
      "action": "read",
      "name": "Innsending av inntektsmelding for foreldrepenger med startdato 26.11.25",
      "endpoints": [
        {
          "id": "019ab606-ad3c-72ab-97e6-b4a384f9ad7e",
          "url": "https://arbeidsgiver.ekstern.dev.nav.no/fp-im-dialog/3b0c6449-5870-42bd-834b-bb833cc26048",
          "httpMethod": "GET",
          "deprecated": false
        }
      ]
    }
  ],
  "seenSinceLastUpdate": [
    {
      "id": "019ab607-f88c-7502-a65f-013333c1c809",
      "seenAt": "2025-11-24T13:22:47.0523380Z",
      "seenBy": {
        "actorType": "PartyRepresentative",
        "actorName": "GALLUPMÅLING UTØRST",
        "actorId": "urn:altinn:person:identifier-no:09810198874"
      },
      "isViaServiceOwner": false,
      "isCurrentEndUser": false
    }
  ],
  "seenSinceLastContentUpdate": [
    {
      "id": "019ab607-f88c-7502-a65f-013333c1c809",
      "seenAt": "2025-11-24T13:22:47.0523380Z",
      "seenBy": {
        "actorType": "PartyRepresentative",
        "actorName": "GALLUPMÅLING UTØRST",
        "actorId": "urn:altinn:person:identifier-no:09810198874"
      },
      "isViaServiceOwner": false,
      "isCurrentEndUser": false
    }
  ],
  "serviceOwnerContext": {
    "revision": "9ddecc44-a218-4a6c-bc39-635d8da78774"
  },
  "endUserContext": {
    "revision": "236e2a78-375f-436b-8797-8ac98a00aa00",
    "systemLabels": [
      "Default"
    ]
  }
}
**Inntektsmelding er sendt inn og mottatt med kvittering:**
{
    "data": {
        "dialogById": {
            "dialog": {
                "id": "0199e6cf-bb8b-7734-8090-79b433fff6a1",
                "dialogToken": "eyJhbGciOiJFZERTQSIsInR5cCI6IkpXVCIsImtpZCI6ImRwLXN0YWdpbmctMjQwMzIyLW81eW1uIn0.eyJqdGkiOiI3ZjdjNmZmNi05NTY0LTQ2ZWUtOGY4NC1iMmY5NWM1YjJmYTciLCJjIjoidXJuOmFsdGlubjpwZXJzb246aWRlbnRpZmllci1ubzoyMjgxMDY5OTY0MCIsImwiOjQsInAiOiJ1cm46YWx0aW5uOm9yZ2FuaXphdGlvbjppZGVudGlmaWVyLW5vOjMxNTYzMDMwNCIsInMiOiJ1cm46YWx0aW5uOnJlc291cmNlOm5hdl9mb3JlbGRyZXBlbmdlcl9pbm50ZWt0c21lbGRpbmciLCJpIjoiMDE5OWU2Y2YtYmI4Yi03NzM0LTgwOTAtNzliNDMzZmZmNmExIiwiYSI6InJlYWQiLCJpc3MiOiJodHRwczovL3BsYXRmb3JtLnR0MDIuYWx0aW5uLm5vL2RpYWxvZ3BvcnRlbi9hcGkvdjEiLCJpYXQiOjE3NjEyMDc4OTYsIm5iZiI6MTc2MTIwNzg5NiwiZXhwIjoxNzYxMjA4NDk2fQ.qcjOBvgACwhwqgKYDpzA_E695hYDde95GiLNOCELvImqejM2OHlqML33j-yLpYINSD4Ed2GsBVZC1Ev1wUuVAQ",
                "party": "urn:altinn:organization:identifier-no:315630304",
                "org": "nav",
                "progress": null,
                "fromServiceOwnerTransmissionsCount": 3,
                "fromPartyTransmissionsCount": 0,
                "attachments": [],
                "activities": [],
                "guiActions": [],
                "seenSinceLastContentUpdate": [
                    {
                        "id": "0199e6d7-ba78-7385-b81f-c0cbb4a71e7c",
                        "seenAt": "2025-10-15T07:48:41.720Z",
                        "seenBy": {
                            "actorType": "PARTY_REPRESENTATIVE",
                            "actorId": "urn:altinn:person:identifier-ephemeral:b2ff841303",
                            "actorName": "LAMPE FANTASILØS"
                        },
                        "isCurrentEndUser": true
                    }
                ],
                "transmissions": [
                    {
                        "id": "0199e6cf-bb8a-7421-8464-76817dadb81f",
                        "isAuthorized": true,
                        "createdAt": "2025-10-15T07:39:57.707Z",
                        "type": "REQUEST",
                        "sender": {
                            "actorType": "SERVICE_OWNER",
                            "actorId": null,
                            "actorName": null
                        },
                        "relatedTransmissionId": null,
                        "content": {
                            "title": {
                                "value": [
                                    {
                                        "value": "Send inn inntektsmelding",
                                        "languageCode": "nb"
                                    }
                                ],
                                "mediaType": "text/plain"
                            },
                            "summary": null,
                            "contentReference": null
                        },
                        "attachments": [
                            {
                                "id": "0199e6cf-bb8b-7734-80d9-966de404e24e",
                                "displayName": [
                                    {
                                        "value": "Innsending av inntektsmelding på min side - arbeidsgiver hos Nav",
                                        "languageCode": "nb"
                                    }
                                ],
                                "urls": [
                                    {
                                        "id": "0199e6cf-bb8b-7734-80e2-749860f06594",
                                        "url": "https://arbeidsgiver.intern.dev.nav.no/fp-im-dialog/af8754b9-6f93-4cdc-ac7f-41d48234c9fd",
                                        "consumerType": "GUI",
                                        "mediaType": "nb"
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "id": "0199e6d5-e552-76ef-beaa-a5a8bb137584",
                        "isAuthorized": true,
                        "createdAt": "2025-10-15T07:46:41.620Z",
                        "type": "ACCEPTANCE",
                        "sender": {
                            "actorType": "SERVICE_OWNER",
                            "actorId": null,
                            "actorName": null
                        },
                        "relatedTransmissionId": null,
                        "content": {
                            "title": {
                                "value": [
                                    {
                                        "value": "Inntektsmelding mottatt",
                                        "languageCode": "nb"
                                    }
                                ],
                                "mediaType": "text/plain"
                            },
                            "summary": null,
                            "contentReference": null
                        },
                        "attachments": [
                            {
                                "id": "0199e6d5-e554-73f5-b254-e22b6fe30b20",
                                "displayName": [
                                    {
                                        "value": "Kvittering for inntektsmelding",
                                        "languageCode": "nb"
                                    }
                                ],
                                "urls": [
                                    {
                                        "id": "0199e6d5-e554-73f5-b269-e93b415be761",
                                        "url": "https://arbeidsgiver.intern.dev.nav.no/fp-im-dialog/server/api/ekstern/kvittering/af8754b9-6f93-4cdc-ac7f-41d48234c9fd",
                                        "consumerType": "API",
                                        "mediaType": "text/plain"
                                    }
                                ]
                            },
                            {
                                "id": "0199e6d5-e554-73f5-b272-19b1c6d3426d",
                                "displayName": [
                                    {
                                        "value": "Kvittering for inntektsmelding",
                                        "languageCode": "nb"
                                    }
                                ],
                                "urls": [
                                    {
                                        "id": "0199e6d5-e554-73f5-b284-82bea1e24120",
                                        "url": "https://arbeidsgiver.intern.dev.nav.no/fp-im-dialog/server/api/ekstern/kvittering/af8754b9-6f93-4cdc-ac7f-41d48234c9fd",
                                        "consumerType": "GUI",
                                        "mediaType": "text/plain"
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "id": "0199e6d7-b9c4-7384-9f9b-b62f52ced5c9",
                        "isAuthorized": true,
                        "createdAt": "2025-10-15T07:48:41.541Z",
                        "type": "ACCEPTANCE",
                        "sender": {
                            "actorType": "SERVICE_OWNER",
                            "actorId": null,
                            "actorName": null
                        },
                        "relatedTransmissionId": null,
                        "content": {
                            "title": {
                                "value": [
                                    {
                                        "value": "Inntektsmelding mottatt",
                                        "languageCode": "nb"
                                    }
                                ],
                                "mediaType": "text/plain"
                            },
                            "summary": null,
                            "contentReference": null
                        },
                        "attachments": [
                            {
                                "id": "0199e6d7-b9c6-75b9-bdfb-f29454ae838c",
                                "displayName": [
                                    {
                                        "value": "Kvittering for inntektsmelding",
                                        "languageCode": "nb"
                                    }
                                ],
                                "urls": [
                                    {
                                        "id": "0199e6d7-b9c6-75b9-be0f-589770785cd2",
                                        "url": "https://arbeidsgiver.intern.dev.nav.no/fp-im-dialog/server/api/ekstern/kvittering/af8754b9-6f93-4cdc-ac7f-41d48234c9fd",
                                        "consumerType": "API",
                                        "mediaType": "text/plain"
                                    }
                                ]
                            },
                            {
                                "id": "0199e6d7-b9c6-75b9-be19-6b5a083c6c5a",
                                "displayName": [
                                    {
                                        "value": "Kvittering for inntektsmelding",
                                        "languageCode": "nb"
                                    }
                                ],
                                "urls": [
                                    {
                                        "id": "0199e6d7-b9c6-75b9-be2b-2ef88710b102",
                                        "url": "https://arbeidsgiver.intern.dev.nav.no/fp-im-dialog/server/api/ekstern/kvittering/af8754b9-6f93-4cdc-ac7f-41d48234c9fd",
                                        "consumerType": "GUI",
                                        "mediaType": "text/plain"
                                    }
                                ]
                            }
                        ]
                    }
                ],
                "status": "COMPLETED",
                "dueAt": null,
                "createdAt": "2025-10-15T07:39:57.707Z",
                "contentUpdatedAt": "2025-10-15T07:48:41.541Z",
                "extendedStatus": null,
                "endUserContext": {
                    "systemLabels": [
                        "DEFAULT"
                    ]
                },
                "content": {
                    "title": {
                        "mediaType": "text/plain",
                        "value": [
                            {
                                "value": "Inntektsmelding for Iherdig Asterisk (13.09.01)",
                                "languageCode": "nb"
                            }
                        ]
                    },
                    "summary": {
                        "mediaType": "text/plain",
                        "value": [
                            {
                                "value": "Nav har mottatt inntektsmelding for søknad om foreldrepenger med startdato 10.10.25",
                                "languageCode": "nb"
                            }
                        ]
                    },
                    "senderName": null,
                    "additionalInfo": null,
                    "extendedStatus": null,
                    "mainContentReference": null
                }
            },
            "errors": []
        }
    }
}

**Nav trenger ikke lenger inntektsmelding:**
{
    "data": {
        "dialogById": {
            "dialog": {
                "id": "019a1543-be41-735d-94a3-f04c449ea43e",
                "dialogToken": "eyJhbGciOiJFZERTQSIsInR5cCI6IkpXVCIsImtpZCI6ImRwLXN0YWdpbmctMjQwMzIyLW81eW1uIn0.eyJqdGkiOiIxN2UwZDJjYi01OTg4LTRmYzItYmRkOS0xODI3MTAxZThiNzQiLCJjIjoidXJuOmFsdGlubjpwZXJzb246aWRlbnRpZmllci1ubzoyMjgxMDY5OTY0MCIsImwiOjQsInAiOiJ1cm46YWx0aW5uOm9yZ2FuaXphdGlvbjppZGVudGlmaWVyLW5vOjMxNTYzMDMwNCIsInMiOiJ1cm46YWx0aW5uOnJlc291cmNlOm5hdl9mb3JlbGRyZXBlbmdlcl9pbm50ZWt0c21lbGRpbmciLCJpIjoiMDE5YTE1NDMtYmU0MS03MzVkLTk0YTMtZjA0YzQ0OWVhNDNlIiwiYSI6InJlYWQiLCJpc3MiOiJodHRwczovL3BsYXRmb3JtLnR0MDIuYWx0aW5uLm5vL2RpYWxvZ3BvcnRlbi9hcGkvdjEiLCJpYXQiOjE3NjEyOTM2MDgsIm5iZiI6MTc2MTI5MzYwOCwiZXhwIjoxNzYxMjk0MjA4fQ.VtRMiNBh7GuRU_eJwho0ezCpVBp-T6dtsd_7S_mJVcTCR-YmOV1Z8_MZEo6ytg5npPEqbhmTJ_iqZC3Hz2CJAg",
                "party": "urn:altinn:organization:identifier-no:315630304",
                "org": "nav",
                "progress": null,
                "fromServiceOwnerTransmissionsCount": 1,
                "fromPartyTransmissionsCount": 1,
                "attachments": [],
                "activities": [],
                "guiActions": [],
                "seenSinceLastContentUpdate": [
                    {
                        "id": "019a1547-12a7-710e-b57e-44cd76d9cb02",
                        "seenAt": "2025-10-24T08:12:50.727Z",
                        "seenBy": {
                            "actorType": "PARTY_REPRESENTATIVE",
                            "actorId": "urn:altinn:person:identifier-ephemeral:b2ff841303",
                            "actorName": "LAMPE FANTASILØS"
                        },
                        "isCurrentEndUser": true
                    }
                ],
                "transmissions": [
                    {
                        "id": "019a1543-be40-7095-bece-4c927fa693ee",
                        "isAuthorized": true,
                        "createdAt": "2025-10-24T08:09:12.513Z",
                        "type": "REQUEST",
                        "sender": {
                            "actorType": "SERVICE_OWNER",
                            "actorId": null,
                            "actorName": null
                        },
                        "relatedTransmissionId": null,
                        "content": {
                            "title": {
                                "value": [
                                    {
                                        "value": "Send inn inntektsmelding",
                                        "languageCode": "nb"
                                    }
                                ],
                                "mediaType": "text/plain"
                            },
                            "summary": null,
                            "contentReference": null
                        },
                        "attachments": [
                            {
                                "id": "019a1543-be41-735d-9500-dd49601027a6",
                                "displayName": [
                                    {
                                        "value": "Innsending av inntektsmelding på min side - arbeidsgiver hos Nav",
                                        "languageCode": "nb"
                                    }
                                ],
                                "urls": [
                                    {
                                        "id": "019a1543-be41-735d-9510-2a1eb6c320e9",
                                        "url": "https://arbeidsgiver.ekstern.dev.nav.no/fp-im-dialog/43d45dca-ff08-4996-a73f-05fd698a1f1c",
                                        "consumerType": "GUI",
                                        "mediaType": "nb"
                                    }
                                ]
                            }
                        ]
                    },
                    {
                        "id": "019a1545-586b-7063-9986-0939cfec5a5e",
                        "isAuthorized": true,
                        "createdAt": "2025-10-24T08:10:57.517Z",
                        "type": "CORRECTION",
                        "sender": {
                            "actorType": "SERVICE_OWNER",
                            "actorId": null,
                            "actorName": null
                        },
                        "relatedTransmissionId": null,
                        "content": {
                            "title": {
                                "value": [
                                    {
                                        "value": "Inntektsmeldingen er ikke lenger påkrevd",
                                        "languageCode": "nb"
                                    }
                                ],
                                "mediaType": "text/plain"
                            },
                            "summary": null,
                            "contentReference": null
                        },
                        "attachments": []
                    }
                ],
                "status": "NOT_APPLICABLE",
                "dueAt": null,
                "createdAt": "2025-10-24T08:09:12.513Z",
                "contentUpdatedAt": "2025-10-24T08:10:57.517Z",
                "extendedStatus": "Expired",
                "endUserContext": {
                    "systemLabels": [
                        "DEFAULT",
                        "SENT"
                    ]
                },
                "content": {
                    "title": {
                        "mediaType": "text/plain",
                        "value": [
                            {
                                "value": "Inntektsmelding for Verdifull Panter (07.08.01)",
                                "languageCode": "nb"
                            }
                        ]
                    },
                    "summary": {
                        "mediaType": "text/plain",
                        "value": [
                            {
                                "value": "Nav trenger ikke lenger denne inntektsmeldingen",
                                "languageCode": "nb"
                            }
                        ]
                    },
                    "senderName": null,
                    "additionalInfo": null,
                    "extendedStatus": {
                        "mediaType": "text/plain",
                        "value": [
                            {
                                "value": "Utgått",
                                "languageCode": "nb"
                            }
                        ]
                    },
                    "mainContentReference": null
                }
            },
            "errors": []
        }
    }
}
```
</details>

### Abonnement på Altinn-hendelser
> [!WARNING]
> Løsningen er foreløpig ikke tilgjengelig i produksjon, men kan testes av leverandører i Navs testmiljø.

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


 
