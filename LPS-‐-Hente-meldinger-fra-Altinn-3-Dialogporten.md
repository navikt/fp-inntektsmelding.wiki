## LPS - Hente meldinger fra Altinn 3 Dialogporten

For å hente inn meldinger for **`nav_foreldrepenger_inntektsmelding`**-tjeneste ressurs gjennom **Dialogporten API**, må virksomheten ha integrasjon mot Altinn 3 og nødvendige rettigheter og delegeringer i virksomheten.

### Fremgangsmåte

1. **Autentisering**

   * Bruk virksomhetssertifikat (maskinporten/OAuth2) for å hente en systembruker access token.
   * Tokenet må inneholde scope for Dialogporten.

2. **Kall mot Dialogporten API**

   * Hent meldinger for aktuell ressurs via:

     ```
     GET https://platform.altinn.no/dialogporten/api/v1/enduser/dialogs?serviceResource=urn:altinn:resource:nav_foreldrepenger_inntektsmelding
     Authorization: Bearer <token>
     ```
   * Svaret gir en liste med meldinger (metadata + status).

3. **Hente detaljene**

   * Bruk `id` fra listen til å hente selve meldingen/innholdet.
   * Payloaden inneholder en apiAction med et endepunkt som peker til Nav sitt nettskjema, hvor brukeren kan sende inn inntektsmeldingen.

