Datamodellen er en forenklet modell av stedsnavn, utformet etter SOSI-reglene for UML-modellering. Den består av én objekttype, én datatype og fire kodelister:

- **Sted** – objekttype med punktgeometri (`posisjon`), `stedsnummer`, `navneobjekttype`, `kommunenummer` og `oppdateringsdato`.
- **Stedsnavn** – datatype som beskriver ett navn på stedet, med `komplettskrivemåte`, `språk`, `navnestatus` og `skrivemåtestatus`.
- Kodelistene **Navneobjekttype**, **Språk**, **Navnestatus** og **Skrivemåtestatus**.

`kommunenummer` bruker standardegenskapen fra SOSI Generelle typer og den eksterne kodelisten for kommunenummer i Geonorges register.

Kodelisten for navneobjekttype er en åpen kodeliste. Modellen viser et representativt utvalg av typer; den fullstendige listen i SSR inneholder langt flere navneobjekttyper, gruppert i hovedgrupper som bebyggelse, terreng, ferskvann, sjø og infrastruktur.

UML-diagram og objektkatalog med alle egenskaper og kodeverdier genereres automatisk nedenfor.