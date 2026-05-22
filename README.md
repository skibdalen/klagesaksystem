# Klagesaksystem - SpareBank 1 Sør-Norge

Et komplett klagesaksystem bygget for SpareBank 1 Sør-Norge. Systemet tillater:

- **Opprett klagesaker** med kategori, underkategori og ansvarlig
- **Spor status** på saker (Ny, Under arbeid, Venter på kunde, etc.)
- **Administrer ansatte** og tildel saker
- **Mentioner** andre ansatte i kommentarer
- **Autofølge saker** hvor du er involvert
- **Dashboard** med metrics og oversikt

## Bruk

Åpne `index.html` i nettleseren din for å komme i gang. All data lagres lokalt i nettleseren (localStorage).

### Standardbruker
Logget inn som: **Hanne Berge**

### Funksjoner
- Opprett nye klagesaker
- Legg til og fjern ansatte
- Endre status, eier og involverte
- Skrive kommentarer med @mentions
- Automatisk tracking av hvem som venter svar
- Logg over alle endringer

## Teknologi

- HTML5 + CSS3 (SpareBank 1 design system)
- Vanilla JavaScript
- localStorage for datapersistering
