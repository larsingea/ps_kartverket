Datasettet er organisert rundt ett sentralt begrep: **stedet**. Et sted er det geografiske objektet som navnet viser til – for eksempel en gård, et fjell eller en innsjø – og er uavhengig av hvilket navn eller hvilken skrivemåte som brukes.

Strukturen er enkel:

1. **Sted** (objekttype) har en unik identifikator (`stedsnummer`), en representativ punktposisjon, en navneobjekttype, kommunetilhørighet og tidspunkt for siste oppdatering.
2. Hvert sted har **ett eller flere stedsnavn** (datatype `Stedsnavn`). Hvert navn har en prioritert skrivemåte, et språk, en navnestatus og en skrivemåtestatus.

Eksempel: Stedet *Tromsø* har det norske navnet «Tromsø» og det nordsamiske navnet «Romsa» – to stedsnavn knyttet til samme sted og samme stedsnummer.

Denne oppbyggingen gjør det mulig å presentere flerspråklige navn riktig og å holde stedets identitet stabil selv om navnet eller skrivemåten endres.