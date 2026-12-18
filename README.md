# Klagesaksystem – SpareBank 1 Sør-Norge

En lokal prototype for klagesaksbehandling. Systemet lar deg:

- Opprette klagesaker med kategori, ansvarlig, frist og prioritet
- Følge status, involverte, kommentarer og endringslogg
- Lage oppgaver med ansvarlig, frist, status og sakskobling
- Bruke @mentions og følge opp saker som venter på deg
- Se en arbeidsliste og filtrere saker etter frist og prioritet

## Bruk

Åpne `index.html` i nettleseren. Data lagres kun lokalt i nettleserens `localStorage`.

### Standardbruker
Prototypen starter med **Kari Holm** valgt. Brukerlisten er kun en lokal demo-velger.

## Viktig sikkerhetsadvarsel

Dette er bare en lokal prototype for demo og testing. Bruk kun oppdiktede demo-/testdata i den; legg aldri inn reelle kundeopplysninger eller andre sensitive data. Prototypen har ingen reell autentisering, tilgangskontroll, serverlagring eller varsling. @mentions oppdaterer kun lokal visning og status.

## Manuell testplan

1. Opprett en sak med frist i dag og prioritet «Høy». Bekreft at sakens frist og prioritet vises og at begge filtrene finner saken.
2. Endre sakseier, avdeling, frist og prioritet. Bekreft at hver endring føres i sakens logg.
3. Opprett en oppgave med ansvarlig, frist og tilknyttet sak. Endre oppgavestatus og ansvarlig, bruk «Fullfør», og bekreft at oppgaveendringene loggføres på saken.
4. Skriv `@` i et kommentar- eller oppgavefelt, velg en ansatt fra forslagene, og bekreft at «Venter på meg» bruker den valgte ansatt-ID-en. Prøv også ansatte med like fornavn; fritekst skal ikke gjette mellom dem.
5. Filtrer arbeidslisten, åpne en sak, lagre et notat eller en kommentar, gå tilbake og bekreft at filteret beholdes.
6. Skriv inn tekst som `<img src=x onerror=alert(1)>` i tittel, avdeling, notat og kommentar. Bekreft at den vises som tekst og at ingen bildefeil-/script-handler kjøres.
7. Test gammel lagring med `sb1_saker` som mangler `frist`, `prioritet`, ansatt-ID-er og mention-ID-er. Last siden på nytt, og bekreft at dataene migreres og lagres med standardprioritet «Normal».
8. Test navigasjon, skjemaer og fokusmarkeringer med tastatur, og kontroller at tabeller og oppgavelisten kan brukes ved smal mobilbredde.

## Teknologi

- HTML5 + CSS3 (SpareBank 1-fargetokens)
- Vanilla JavaScript
- localStorage for lokal demopersistens
- Ingen eksterne avhengigheter
