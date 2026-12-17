### Datamodell

**Kilde:** [SOSI UML XMI-fil](https://sosi.geonorge.no/svn/SOSI/SOSI%20Del%203/Statens%20kartverk/NRL-rapportering-1.0.1.xml)

<a href="fra-datamodell-uml_feature_catalogue.png" title="Klikk for stor visning"><img src="fra-datamodell-uml_feature_catalogue.png" alt="Datamodell Fra datamodell UML" style="max-width: 100%; height: auto;" /></a>

#### NrlLinje

Objekt som er representert som ei linje i NRL.<br />Luftspenn registreres ikke som NrlLinje, men som NrlLuftspenn.

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>linje<wbr />Type</td>
      <td>Type linje</td>
      <td><a href="#kodeliste-linjetype">Linje<wbr />Type</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>beliggenhet</td>
      <td>Geometri, linje/kurve</td>
      <td>GM_<wbr />Curve</td>
      <td>1</td>
    </tr>
    <tr>
      <td>anleggsbredde</td>
      <td>Luftfartshinderets maksimale bredde</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Fellesegenskaper</th>
    </tr>
    <tr>
      <td>status</td>
      <td>Objektets tilstand</td>
      <td><a href="#kodeliste-status">Status</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>verifisert<wbr />Rapporteringsnøyaktighet</td>
      <td>Verifikasjon av at objektet som er meldt inn til NRL oppfyller kravene til rapporteringsnøyaktighet angitt i luftfartshinderforskriften.</td>
      <td><a href="#kodeliste-verifisertrapporteringsnøyaktighet">Verifisert<wbr />Rapporteringsnøyaktighet</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>komponentident</td>
      <td>Universell Unik Identifikasjon (UUID/GUID) for fysisk objekt, skal følge objektet i hele objektets "levetid".<br /><br />Dersom komponentident ikke angis ved rapportering vil den bli automatisk generert og påført objektet. Ved endring av et objekt som allerede er rapportert til NRL må komponentident angis.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>referanse</td>
      <td>Referanse til ID i eiers forvaltningssystem, evt. annet register.</td>
      <td>Komponentreferanse<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- kodesystemversjon</td>
      <td>Angir versjon av system.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- komponentkodesystem</td>
      <td>Angir hvilket system/register referansen er registrert i.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- komponentkodeverdi</td>
      <td>Ekstern id av samme objekt i et annet register/system.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>navn</td>
      <td>Navn på objekt i de tilfeller hvor dette har relevans, f.eks. Tryvannstårnet, Gullfaks C, Stolheis Hafjell 360, Hardangerbrua, osv.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>vertikal<wbr />Avstand</td>
      <td>Maksimal avstand i vertikalplanet fra objektet til underliggende terreng eller vannoverflate.<br /><br />Må angis dersom vertikal avstand er større enn 15 meter.<br /><br />Enhet: meter</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>luftfartshindermerking</td>
      <td>Visuell merking benyttet ved merking av luftfartshinder</td>
      <td><a href="#kodeliste-luftfartshindermerking">Luftfartshindermerking</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>luftfartshinderlyssetting</td>
      <td>Hinderlys benyttet ved merking av luftfartshinder.</td>
      <td><a href="#kodeliste-luftfartshinderlyssetting">Luftfartshinderlyssetting</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>materiale</td>
      <td>Dominerende overflatemateriale for luftfartshinder</td>
      <td><a href="#kodeliste-materiale">Materiale</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>datafangstdato</td>
      <td>Dato sist gang objektet ble stedfestet.</td>
      <td>Date</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kvalitet</td>
      <td>Beskrivelse av kvaliteten på stedfestingen.</td>
      <td>Posisjonskvalitet<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- datafangstmetode</td>
      <td>Metode for datafangst.<br /><br />Egenskapen beskriver datafangstmetode for grunnrisskoordinater (x,y), eller for både grunnriss og høyde (x,y,z) dersom det ikke er oppgitt noen verdi for datafangstmetodeHøyde.</td>
      <td><a href="#kodeliste-datafangstmetode">Datafangstmetode</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet</td>
      <td>Standardavviket til posisjoneringa av objektet oppgitt i cm.<br /><br />I de aller fleste sammenhenger benyttes en anslått eller forventet verdi for standardavvik, men dersom man har en beregnet verdi skal denne benyttes.<br /><br />For objekter med punktgeometri benyttes verdi for punktstandardavvik. For objekter med kurvegeometri benyttes standardavviket for tverravviket fra kurva. For objekter med overflate- eller volumgeometri er forståelsen at standardavviket beregnes ut fra (3D) avvikene mellom sann posisjon og nærmeste punkt på overflata.<br /><br />Merknad:<br />Verdien er ment å beskrive nøyaktigheten til objektet sammenlignet med sann verdi. Standardavvik er i utgangspunktet et mål på det tilfeldige avviket og det innebærer at vi forutsetter at det systematiske avviket i liten grad påvirker nøyaktigheten til posisjoneringa. For fotogrammetriske data settes som hovedregel verdien lik kravet til standardavvik ved datafangst. Se standarden Geodatakvalitet for nærmere definisjon av standardavvik og hvordan dette defineres, beregnes og kontrolleres.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- datafangstmetode<wbr />Høyde</td>
      <td>Metoden brukt for høyderegistrering av posisjon.<br /><br />Det er bare nødvending å angi en verdi for egenskapen dersom datafangstmetode for høyde avviker fra datafangstmetode for grunnriss.</td>
      <td><a href="#kodeliste-datafangstmetode">Datafangstmetode</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet<wbr />Høyde</td>
      <td>Standardavviket til posisjoneringa av objektet oppgitt i cm.<br /><br />I de aller fleste sammenhenger benyttes en anslått eller forventet verdi for standardavviket, men dersom man faktisk har standardavviket til posisjoneringa av objektet oppgitt i cm.<br /><br />I de aller fleste sammenhenger benyttes en anslått eller forventet verdi for standardavvik, men dersom man har en beregnet verdi skal denne benyttes.<br /><br />Merknad:<br />Verdien er ment å beskrive nøyaktigheten til objektet sammenlignet med sann verdi. Standardavvik er i utgangspunktet et mål på det tilfeldige avviket og det innebærer at vi forutsetter at det systematiske avviket i liten grad påvirker nøyaktigheten til posisjoneringa. For fotogrammetriske data settes som hovedregel verdien lik kravet til standardavvik ved datafangst. Se standarden Geodatakvalitet for nærmere definisjon av standardavvik og hvordan dette defineres, beregnes og kontrolleres.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>høydereferanse</td>
      <td>Angir hvilken del av objektet høydeverdien refererer til.<br /><br />Må angis dersom objektet har høydeverdi ("høyde over havet")</td>
      <td><a href="#kodeliste-høydereferanse">Høydereferanse</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>informasjon</td>
      <td>Utfyllende tekst</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
Fellesegenskaper

#### NrlLuftspenn

Objekt som er representert som et luftspenn i NRL

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>luftspenn<wbr />Type</td>
      <td>Type luftspenn</td>
      <td><a href="#kodeliste-luftspenntype">Luftspenn<wbr />Type</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>beliggenhet</td>
      <td>Geometri, linje/kurve</td>
      <td>GM_<wbr />Curve</td>
      <td>1</td>
    </tr>
    <tr>
      <td>anleggsbredde</td>
      <td>Luftfartshinderets maksimale bredde</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>friseilingshøyde</td>
      <td>Minste seilingshøyde under luftspenn fra et gitt referansenivå<br /><br />Merknad:<br />Fra 1. januar 2000 er høyeste astronomiske tidevann (HAT) referansenivå for friseilingshøyde</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Fellesegenskaper</th>
    </tr>
    <tr>
      <td>status</td>
      <td>Objektets tilstand</td>
      <td><a href="#kodeliste-status">Status</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>verifisert<wbr />Rapporteringsnøyaktighet</td>
      <td>Verifikasjon av at objektet som er meldt inn til NRL oppfyller kravene til rapporteringsnøyaktighet angitt i luftfartshinderforskriften.</td>
      <td><a href="#kodeliste-verifisertrapporteringsnøyaktighet">Verifisert<wbr />Rapporteringsnøyaktighet</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>komponentident</td>
      <td>Universell Unik Identifikasjon (UUID/GUID) for fysisk objekt, skal følge objektet i hele objektets "levetid".<br /><br />Dersom komponentident ikke angis ved rapportering vil den bli automatisk generert og påført objektet. Ved endring av et objekt som allerede er rapportert til NRL må komponentident angis.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>referanse</td>
      <td>Referanse til ID i eiers forvaltningssystem, evt. annet register.</td>
      <td>Komponentreferanse<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- kodesystemversjon</td>
      <td>Angir versjon av system.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- komponentkodesystem</td>
      <td>Angir hvilket system/register referansen er registrert i.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- komponentkodeverdi</td>
      <td>Ekstern id av samme objekt i et annet register/system.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>navn</td>
      <td>Navn på objekt i de tilfeller hvor dette har relevans, f.eks. Tryvannstårnet, Gullfaks C, Stolheis Hafjell 360, Hardangerbrua, osv.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>vertikal<wbr />Avstand</td>
      <td>Maksimal avstand i vertikalplanet fra objektet til underliggende terreng eller vannoverflate.<br /><br />Må angis dersom vertikal avstand er større enn 15 meter.<br /><br />Enhet: meter</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>luftfartshindermerking</td>
      <td>Visuell merking benyttet ved merking av luftfartshinder</td>
      <td><a href="#kodeliste-luftfartshindermerking">Luftfartshindermerking</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>luftfartshinderlyssetting</td>
      <td>Hinderlys benyttet ved merking av luftfartshinder.</td>
      <td><a href="#kodeliste-luftfartshinderlyssetting">Luftfartshinderlyssetting</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>materiale</td>
      <td>Dominerende overflatemateriale for luftfartshinder</td>
      <td><a href="#kodeliste-materiale">Materiale</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>datafangstdato</td>
      <td>Dato sist gang objektet ble stedfestet.</td>
      <td>Date</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kvalitet</td>
      <td>Beskrivelse av kvaliteten på stedfestingen.</td>
      <td>Posisjonskvalitet<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- datafangstmetode</td>
      <td>Metode for datafangst.<br /><br />Egenskapen beskriver datafangstmetode for grunnrisskoordinater (x,y), eller for både grunnriss og høyde (x,y,z) dersom det ikke er oppgitt noen verdi for datafangstmetodeHøyde.</td>
      <td><a href="#kodeliste-datafangstmetode">Datafangstmetode</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet</td>
      <td>Standardavviket til posisjoneringa av objektet oppgitt i cm.<br /><br />I de aller fleste sammenhenger benyttes en anslått eller forventet verdi for standardavvik, men dersom man har en beregnet verdi skal denne benyttes.<br /><br />For objekter med punktgeometri benyttes verdi for punktstandardavvik. For objekter med kurvegeometri benyttes standardavviket for tverravviket fra kurva. For objekter med overflate- eller volumgeometri er forståelsen at standardavviket beregnes ut fra (3D) avvikene mellom sann posisjon og nærmeste punkt på overflata.<br /><br />Merknad:<br />Verdien er ment å beskrive nøyaktigheten til objektet sammenlignet med sann verdi. Standardavvik er i utgangspunktet et mål på det tilfeldige avviket og det innebærer at vi forutsetter at det systematiske avviket i liten grad påvirker nøyaktigheten til posisjoneringa. For fotogrammetriske data settes som hovedregel verdien lik kravet til standardavvik ved datafangst. Se standarden Geodatakvalitet for nærmere definisjon av standardavvik og hvordan dette defineres, beregnes og kontrolleres.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- datafangstmetode<wbr />Høyde</td>
      <td>Metoden brukt for høyderegistrering av posisjon.<br /><br />Det er bare nødvending å angi en verdi for egenskapen dersom datafangstmetode for høyde avviker fra datafangstmetode for grunnriss.</td>
      <td><a href="#kodeliste-datafangstmetode">Datafangstmetode</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet<wbr />Høyde</td>
      <td>Standardavviket til posisjoneringa av objektet oppgitt i cm.<br /><br />I de aller fleste sammenhenger benyttes en anslått eller forventet verdi for standardavviket, men dersom man faktisk har standardavviket til posisjoneringa av objektet oppgitt i cm.<br /><br />I de aller fleste sammenhenger benyttes en anslått eller forventet verdi for standardavvik, men dersom man har en beregnet verdi skal denne benyttes.<br /><br />Merknad:<br />Verdien er ment å beskrive nøyaktigheten til objektet sammenlignet med sann verdi. Standardavvik er i utgangspunktet et mål på det tilfeldige avviket og det innebærer at vi forutsetter at det systematiske avviket i liten grad påvirker nøyaktigheten til posisjoneringa. For fotogrammetriske data settes som hovedregel verdien lik kravet til standardavvik ved datafangst. Se standarden Geodatakvalitet for nærmere definisjon av standardavvik og hvordan dette defineres, beregnes og kontrolleres.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>høydereferanse</td>
      <td>Angir hvilken del av objektet høydeverdien refererer til.<br /><br />Må angis dersom objektet har høydeverdi ("høyde over havet")</td>
      <td><a href="#kodeliste-høydereferanse">Høydereferanse</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>informasjon</td>
      <td>Utfyllende tekst</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
Fellesegenskaper

**Assosiasjoner**
NrlMast – rolle: nrlMast – kardinalitet: 0..2

#### Fellesegenskaper (abstrakt)

Abstrakt objekttype (ikke instansierbar, dvs. ikke mulig å rapportere et objekt med objektnavn "Fellesegenskaper"), fungerer som et konteinerobjekt i UML-modellen. Denne objekttypen samler egenskaper som er felles for alle realiserbare objekttyper i NRL<br /><br />Egenskapene "status", "datafangstdato", "kvalitet" og "informasjon" er en hentet fra SOSI del 1 - Generelle typer 5.1 og SOSI_Fellesegenskaper og SOSI_Objekt.

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>status</td>
      <td>Objektets tilstand</td>
      <td><a href="#kodeliste-status">Status</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>verifisert<wbr />Rapporteringsnøyaktighet</td>
      <td>Verifikasjon av at objektet som er meldt inn til NRL oppfyller kravene til rapporteringsnøyaktighet angitt i luftfartshinderforskriften.</td>
      <td><a href="#kodeliste-verifisertrapporteringsnøyaktighet">Verifisert<wbr />Rapporteringsnøyaktighet</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>komponentident</td>
      <td>Universell Unik Identifikasjon (UUID/GUID) for fysisk objekt, skal følge objektet i hele objektets "levetid".<br /><br />Dersom komponentident ikke angis ved rapportering vil den bli automatisk generert og påført objektet. Ved endring av et objekt som allerede er rapportert til NRL må komponentident angis.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>referanse</td>
      <td>Referanse til ID i eiers forvaltningssystem, evt. annet register.</td>
      <td>Komponentreferanse<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- kodesystemversjon</td>
      <td>Angir versjon av system.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- komponentkodesystem</td>
      <td>Angir hvilket system/register referansen er registrert i.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- komponentkodeverdi</td>
      <td>Ekstern id av samme objekt i et annet register/system.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>navn</td>
      <td>Navn på objekt i de tilfeller hvor dette har relevans, f.eks. Tryvannstårnet, Gullfaks C, Stolheis Hafjell 360, Hardangerbrua, osv.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>vertikal<wbr />Avstand</td>
      <td>Maksimal avstand i vertikalplanet fra objektet til underliggende terreng eller vannoverflate.<br /><br />Må angis dersom vertikal avstand er større enn 15 meter.<br /><br />Enhet: meter</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>luftfartshindermerking</td>
      <td>Visuell merking benyttet ved merking av luftfartshinder</td>
      <td><a href="#kodeliste-luftfartshindermerking">Luftfartshindermerking</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>luftfartshinderlyssetting</td>
      <td>Hinderlys benyttet ved merking av luftfartshinder.</td>
      <td><a href="#kodeliste-luftfartshinderlyssetting">Luftfartshinderlyssetting</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>materiale</td>
      <td>Dominerende overflatemateriale for luftfartshinder</td>
      <td><a href="#kodeliste-materiale">Materiale</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>datafangstdato</td>
      <td>Dato sist gang objektet ble stedfestet.</td>
      <td>Date</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kvalitet</td>
      <td>Beskrivelse av kvaliteten på stedfestingen.</td>
      <td>Posisjonskvalitet<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- datafangstmetode</td>
      <td>Metode for datafangst.<br /><br />Egenskapen beskriver datafangstmetode for grunnrisskoordinater (x,y), eller for både grunnriss og høyde (x,y,z) dersom det ikke er oppgitt noen verdi for datafangstmetodeHøyde.</td>
      <td><a href="#kodeliste-datafangstmetode">Datafangstmetode</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet</td>
      <td>Standardavviket til posisjoneringa av objektet oppgitt i cm.<br /><br />I de aller fleste sammenhenger benyttes en anslått eller forventet verdi for standardavvik, men dersom man har en beregnet verdi skal denne benyttes.<br /><br />For objekter med punktgeometri benyttes verdi for punktstandardavvik. For objekter med kurvegeometri benyttes standardavviket for tverravviket fra kurva. For objekter med overflate- eller volumgeometri er forståelsen at standardavviket beregnes ut fra (3D) avvikene mellom sann posisjon og nærmeste punkt på overflata.<br /><br />Merknad:<br />Verdien er ment å beskrive nøyaktigheten til objektet sammenlignet med sann verdi. Standardavvik er i utgangspunktet et mål på det tilfeldige avviket og det innebærer at vi forutsetter at det systematiske avviket i liten grad påvirker nøyaktigheten til posisjoneringa. For fotogrammetriske data settes som hovedregel verdien lik kravet til standardavvik ved datafangst. Se standarden Geodatakvalitet for nærmere definisjon av standardavvik og hvordan dette defineres, beregnes og kontrolleres.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- datafangstmetode<wbr />Høyde</td>
      <td>Metoden brukt for høyderegistrering av posisjon.<br /><br />Det er bare nødvending å angi en verdi for egenskapen dersom datafangstmetode for høyde avviker fra datafangstmetode for grunnriss.</td>
      <td><a href="#kodeliste-datafangstmetode">Datafangstmetode</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet<wbr />Høyde</td>
      <td>Standardavviket til posisjoneringa av objektet oppgitt i cm.<br /><br />I de aller fleste sammenhenger benyttes en anslått eller forventet verdi for standardavviket, men dersom man faktisk har standardavviket til posisjoneringa av objektet oppgitt i cm.<br /><br />I de aller fleste sammenhenger benyttes en anslått eller forventet verdi for standardavvik, men dersom man har en beregnet verdi skal denne benyttes.<br /><br />Merknad:<br />Verdien er ment å beskrive nøyaktigheten til objektet sammenlignet med sann verdi. Standardavvik er i utgangspunktet et mål på det tilfeldige avviket og det innebærer at vi forutsetter at det systematiske avviket i liten grad påvirker nøyaktigheten til posisjoneringa. For fotogrammetriske data settes som hovedregel verdien lik kravet til standardavvik ved datafangst. Se standarden Geodatakvalitet for nærmere definisjon av standardavvik og hvordan dette defineres, beregnes og kontrolleres.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>høydereferanse</td>
      <td>Angir hvilken del av objektet høydeverdien refererer til.<br /><br />Må angis dersom objektet har høydeverdi ("høyde over havet")</td>
      <td><a href="#kodeliste-høydereferanse">Høydereferanse</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>informasjon</td>
      <td>Utfyllende tekst</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### NrlPunkt

Objekt som er representert som et punkt i NRL.<br />Mast registreres ikke som NrlPunkt, men som NrlMast.

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>punkt<wbr />Type</td>
      <td>Type punkt</td>
      <td><a href="#kodeliste-punkttype">Punkt<wbr />Type</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>posisjon</td>
      <td>Geometri, punkt</td>
      <td>GM_<wbr />Point</td>
      <td>1</td>
    </tr>
    <tr>
      <td>horisontal<wbr />Avstand</td>
      <td>Maksimal avstand i horisontalplanet fra punkt til luftfartshinderets avgrensning</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Fellesegenskaper</th>
    </tr>
    <tr>
      <td>status</td>
      <td>Objektets tilstand</td>
      <td><a href="#kodeliste-status">Status</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>verifisert<wbr />Rapporteringsnøyaktighet</td>
      <td>Verifikasjon av at objektet som er meldt inn til NRL oppfyller kravene til rapporteringsnøyaktighet angitt i luftfartshinderforskriften.</td>
      <td><a href="#kodeliste-verifisertrapporteringsnøyaktighet">Verifisert<wbr />Rapporteringsnøyaktighet</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>komponentident</td>
      <td>Universell Unik Identifikasjon (UUID/GUID) for fysisk objekt, skal følge objektet i hele objektets "levetid".<br /><br />Dersom komponentident ikke angis ved rapportering vil den bli automatisk generert og påført objektet. Ved endring av et objekt som allerede er rapportert til NRL må komponentident angis.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>referanse</td>
      <td>Referanse til ID i eiers forvaltningssystem, evt. annet register.</td>
      <td>Komponentreferanse<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- kodesystemversjon</td>
      <td>Angir versjon av system.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- komponentkodesystem</td>
      <td>Angir hvilket system/register referansen er registrert i.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- komponentkodeverdi</td>
      <td>Ekstern id av samme objekt i et annet register/system.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>navn</td>
      <td>Navn på objekt i de tilfeller hvor dette har relevans, f.eks. Tryvannstårnet, Gullfaks C, Stolheis Hafjell 360, Hardangerbrua, osv.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>vertikal<wbr />Avstand</td>
      <td>Maksimal avstand i vertikalplanet fra objektet til underliggende terreng eller vannoverflate.<br /><br />Må angis dersom vertikal avstand er større enn 15 meter.<br /><br />Enhet: meter</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>luftfartshindermerking</td>
      <td>Visuell merking benyttet ved merking av luftfartshinder</td>
      <td><a href="#kodeliste-luftfartshindermerking">Luftfartshindermerking</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>luftfartshinderlyssetting</td>
      <td>Hinderlys benyttet ved merking av luftfartshinder.</td>
      <td><a href="#kodeliste-luftfartshinderlyssetting">Luftfartshinderlyssetting</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>materiale</td>
      <td>Dominerende overflatemateriale for luftfartshinder</td>
      <td><a href="#kodeliste-materiale">Materiale</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>datafangstdato</td>
      <td>Dato sist gang objektet ble stedfestet.</td>
      <td>Date</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kvalitet</td>
      <td>Beskrivelse av kvaliteten på stedfestingen.</td>
      <td>Posisjonskvalitet<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- datafangstmetode</td>
      <td>Metode for datafangst.<br /><br />Egenskapen beskriver datafangstmetode for grunnrisskoordinater (x,y), eller for både grunnriss og høyde (x,y,z) dersom det ikke er oppgitt noen verdi for datafangstmetodeHøyde.</td>
      <td><a href="#kodeliste-datafangstmetode">Datafangstmetode</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet</td>
      <td>Standardavviket til posisjoneringa av objektet oppgitt i cm.<br /><br />I de aller fleste sammenhenger benyttes en anslått eller forventet verdi for standardavvik, men dersom man har en beregnet verdi skal denne benyttes.<br /><br />For objekter med punktgeometri benyttes verdi for punktstandardavvik. For objekter med kurvegeometri benyttes standardavviket for tverravviket fra kurva. For objekter med overflate- eller volumgeometri er forståelsen at standardavviket beregnes ut fra (3D) avvikene mellom sann posisjon og nærmeste punkt på overflata.<br /><br />Merknad:<br />Verdien er ment å beskrive nøyaktigheten til objektet sammenlignet med sann verdi. Standardavvik er i utgangspunktet et mål på det tilfeldige avviket og det innebærer at vi forutsetter at det systematiske avviket i liten grad påvirker nøyaktigheten til posisjoneringa. For fotogrammetriske data settes som hovedregel verdien lik kravet til standardavvik ved datafangst. Se standarden Geodatakvalitet for nærmere definisjon av standardavvik og hvordan dette defineres, beregnes og kontrolleres.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- datafangstmetode<wbr />Høyde</td>
      <td>Metoden brukt for høyderegistrering av posisjon.<br /><br />Det er bare nødvending å angi en verdi for egenskapen dersom datafangstmetode for høyde avviker fra datafangstmetode for grunnriss.</td>
      <td><a href="#kodeliste-datafangstmetode">Datafangstmetode</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet<wbr />Høyde</td>
      <td>Standardavviket til posisjoneringa av objektet oppgitt i cm.<br /><br />I de aller fleste sammenhenger benyttes en anslått eller forventet verdi for standardavviket, men dersom man faktisk har standardavviket til posisjoneringa av objektet oppgitt i cm.<br /><br />I de aller fleste sammenhenger benyttes en anslått eller forventet verdi for standardavvik, men dersom man har en beregnet verdi skal denne benyttes.<br /><br />Merknad:<br />Verdien er ment å beskrive nøyaktigheten til objektet sammenlignet med sann verdi. Standardavvik er i utgangspunktet et mål på det tilfeldige avviket og det innebærer at vi forutsetter at det systematiske avviket i liten grad påvirker nøyaktigheten til posisjoneringa. For fotogrammetriske data settes som hovedregel verdien lik kravet til standardavvik ved datafangst. Se standarden Geodatakvalitet for nærmere definisjon av standardavvik og hvordan dette defineres, beregnes og kontrolleres.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>høydereferanse</td>
      <td>Angir hvilken del av objektet høydeverdien refererer til.<br /><br />Må angis dersom objektet har høydeverdi ("høyde over havet")</td>
      <td><a href="#kodeliste-høydereferanse">Høydereferanse</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>informasjon</td>
      <td>Utfyllende tekst</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
Fellesegenskaper

#### NrlFlate

Objekt som er representert som en flate i NRL

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>flate<wbr />Type</td>
      <td>Type, flate</td>
      <td><a href="#kodeliste-flatetype">Flate<wbr />Type</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>område</td>
      <td>Geometri, flate</td>
      <td>GM_<wbr />Surface</td>
      <td>1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Fellesegenskaper</th>
    </tr>
    <tr>
      <td>status</td>
      <td>Objektets tilstand</td>
      <td><a href="#kodeliste-status">Status</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>verifisert<wbr />Rapporteringsnøyaktighet</td>
      <td>Verifikasjon av at objektet som er meldt inn til NRL oppfyller kravene til rapporteringsnøyaktighet angitt i luftfartshinderforskriften.</td>
      <td><a href="#kodeliste-verifisertrapporteringsnøyaktighet">Verifisert<wbr />Rapporteringsnøyaktighet</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>komponentident</td>
      <td>Universell Unik Identifikasjon (UUID/GUID) for fysisk objekt, skal følge objektet i hele objektets "levetid".<br /><br />Dersom komponentident ikke angis ved rapportering vil den bli automatisk generert og påført objektet. Ved endring av et objekt som allerede er rapportert til NRL må komponentident angis.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>referanse</td>
      <td>Referanse til ID i eiers forvaltningssystem, evt. annet register.</td>
      <td>Komponentreferanse<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- kodesystemversjon</td>
      <td>Angir versjon av system.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- komponentkodesystem</td>
      <td>Angir hvilket system/register referansen er registrert i.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- komponentkodeverdi</td>
      <td>Ekstern id av samme objekt i et annet register/system.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>navn</td>
      <td>Navn på objekt i de tilfeller hvor dette har relevans, f.eks. Tryvannstårnet, Gullfaks C, Stolheis Hafjell 360, Hardangerbrua, osv.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>vertikal<wbr />Avstand</td>
      <td>Maksimal avstand i vertikalplanet fra objektet til underliggende terreng eller vannoverflate.<br /><br />Må angis dersom vertikal avstand er større enn 15 meter.<br /><br />Enhet: meter</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>luftfartshindermerking</td>
      <td>Visuell merking benyttet ved merking av luftfartshinder</td>
      <td><a href="#kodeliste-luftfartshindermerking">Luftfartshindermerking</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>luftfartshinderlyssetting</td>
      <td>Hinderlys benyttet ved merking av luftfartshinder.</td>
      <td><a href="#kodeliste-luftfartshinderlyssetting">Luftfartshinderlyssetting</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>materiale</td>
      <td>Dominerende overflatemateriale for luftfartshinder</td>
      <td><a href="#kodeliste-materiale">Materiale</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>datafangstdato</td>
      <td>Dato sist gang objektet ble stedfestet.</td>
      <td>Date</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kvalitet</td>
      <td>Beskrivelse av kvaliteten på stedfestingen.</td>
      <td>Posisjonskvalitet<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- datafangstmetode</td>
      <td>Metode for datafangst.<br /><br />Egenskapen beskriver datafangstmetode for grunnrisskoordinater (x,y), eller for både grunnriss og høyde (x,y,z) dersom det ikke er oppgitt noen verdi for datafangstmetodeHøyde.</td>
      <td><a href="#kodeliste-datafangstmetode">Datafangstmetode</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet</td>
      <td>Standardavviket til posisjoneringa av objektet oppgitt i cm.<br /><br />I de aller fleste sammenhenger benyttes en anslått eller forventet verdi for standardavvik, men dersom man har en beregnet verdi skal denne benyttes.<br /><br />For objekter med punktgeometri benyttes verdi for punktstandardavvik. For objekter med kurvegeometri benyttes standardavviket for tverravviket fra kurva. For objekter med overflate- eller volumgeometri er forståelsen at standardavviket beregnes ut fra (3D) avvikene mellom sann posisjon og nærmeste punkt på overflata.<br /><br />Merknad:<br />Verdien er ment å beskrive nøyaktigheten til objektet sammenlignet med sann verdi. Standardavvik er i utgangspunktet et mål på det tilfeldige avviket og det innebærer at vi forutsetter at det systematiske avviket i liten grad påvirker nøyaktigheten til posisjoneringa. For fotogrammetriske data settes som hovedregel verdien lik kravet til standardavvik ved datafangst. Se standarden Geodatakvalitet for nærmere definisjon av standardavvik og hvordan dette defineres, beregnes og kontrolleres.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- datafangstmetode<wbr />Høyde</td>
      <td>Metoden brukt for høyderegistrering av posisjon.<br /><br />Det er bare nødvending å angi en verdi for egenskapen dersom datafangstmetode for høyde avviker fra datafangstmetode for grunnriss.</td>
      <td><a href="#kodeliste-datafangstmetode">Datafangstmetode</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet<wbr />Høyde</td>
      <td>Standardavviket til posisjoneringa av objektet oppgitt i cm.<br /><br />I de aller fleste sammenhenger benyttes en anslått eller forventet verdi for standardavviket, men dersom man faktisk har standardavviket til posisjoneringa av objektet oppgitt i cm.<br /><br />I de aller fleste sammenhenger benyttes en anslått eller forventet verdi for standardavvik, men dersom man har en beregnet verdi skal denne benyttes.<br /><br />Merknad:<br />Verdien er ment å beskrive nøyaktigheten til objektet sammenlignet med sann verdi. Standardavvik er i utgangspunktet et mål på det tilfeldige avviket og det innebærer at vi forutsetter at det systematiske avviket i liten grad påvirker nøyaktigheten til posisjoneringa. For fotogrammetriske data settes som hovedregel verdien lik kravet til standardavvik ved datafangst. Se standarden Geodatakvalitet for nærmere definisjon av standardavvik og hvordan dette defineres, beregnes og kontrolleres.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>høydereferanse</td>
      <td>Angir hvilken del av objektet høydeverdien refererer til.<br /><br />Må angis dersom objektet har høydeverdi ("høyde over havet")</td>
      <td><a href="#kodeliste-høydereferanse">Høydereferanse</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>informasjon</td>
      <td>Utfyllende tekst</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
Fellesegenskaper

#### NrlMast

Objekt som er representert som ei mast i NRL

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>mast<wbr />Type</td>
      <td>Type mast</td>
      <td><a href="#kodeliste-masttype">Mast<wbr />Type</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>posisjon</td>
      <td>Geometri, punkt</td>
      <td>GM_<wbr />Point</td>
      <td>1</td>
    </tr>
    <tr>
      <td>horisontal<wbr />Avstand</td>
      <td>Maksimal avstand i horisontalplanet fra punkt til luftfartshinderets avgrensning</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Fellesegenskaper</th>
    </tr>
    <tr>
      <td>status</td>
      <td>Objektets tilstand</td>
      <td><a href="#kodeliste-status">Status</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>verifisert<wbr />Rapporteringsnøyaktighet</td>
      <td>Verifikasjon av at objektet som er meldt inn til NRL oppfyller kravene til rapporteringsnøyaktighet angitt i luftfartshinderforskriften.</td>
      <td><a href="#kodeliste-verifisertrapporteringsnøyaktighet">Verifisert<wbr />Rapporteringsnøyaktighet</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>komponentident</td>
      <td>Universell Unik Identifikasjon (UUID/GUID) for fysisk objekt, skal følge objektet i hele objektets "levetid".<br /><br />Dersom komponentident ikke angis ved rapportering vil den bli automatisk generert og påført objektet. Ved endring av et objekt som allerede er rapportert til NRL må komponentident angis.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>referanse</td>
      <td>Referanse til ID i eiers forvaltningssystem, evt. annet register.</td>
      <td>Komponentreferanse<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- kodesystemversjon</td>
      <td>Angir versjon av system.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- komponentkodesystem</td>
      <td>Angir hvilket system/register referansen er registrert i.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- komponentkodeverdi</td>
      <td>Ekstern id av samme objekt i et annet register/system.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>navn</td>
      <td>Navn på objekt i de tilfeller hvor dette har relevans, f.eks. Tryvannstårnet, Gullfaks C, Stolheis Hafjell 360, Hardangerbrua, osv.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>vertikal<wbr />Avstand</td>
      <td>Maksimal avstand i vertikalplanet fra objektet til underliggende terreng eller vannoverflate.<br /><br />Må angis dersom vertikal avstand er større enn 15 meter.<br /><br />Enhet: meter</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>luftfartshindermerking</td>
      <td>Visuell merking benyttet ved merking av luftfartshinder</td>
      <td><a href="#kodeliste-luftfartshindermerking">Luftfartshindermerking</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>luftfartshinderlyssetting</td>
      <td>Hinderlys benyttet ved merking av luftfartshinder.</td>
      <td><a href="#kodeliste-luftfartshinderlyssetting">Luftfartshinderlyssetting</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>materiale</td>
      <td>Dominerende overflatemateriale for luftfartshinder</td>
      <td><a href="#kodeliste-materiale">Materiale</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>datafangstdato</td>
      <td>Dato sist gang objektet ble stedfestet.</td>
      <td>Date</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kvalitet</td>
      <td>Beskrivelse av kvaliteten på stedfestingen.</td>
      <td>Posisjonskvalitet<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- datafangstmetode</td>
      <td>Metode for datafangst.<br /><br />Egenskapen beskriver datafangstmetode for grunnrisskoordinater (x,y), eller for både grunnriss og høyde (x,y,z) dersom det ikke er oppgitt noen verdi for datafangstmetodeHøyde.</td>
      <td><a href="#kodeliste-datafangstmetode">Datafangstmetode</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet</td>
      <td>Standardavviket til posisjoneringa av objektet oppgitt i cm.<br /><br />I de aller fleste sammenhenger benyttes en anslått eller forventet verdi for standardavvik, men dersom man har en beregnet verdi skal denne benyttes.<br /><br />For objekter med punktgeometri benyttes verdi for punktstandardavvik. For objekter med kurvegeometri benyttes standardavviket for tverravviket fra kurva. For objekter med overflate- eller volumgeometri er forståelsen at standardavviket beregnes ut fra (3D) avvikene mellom sann posisjon og nærmeste punkt på overflata.<br /><br />Merknad:<br />Verdien er ment å beskrive nøyaktigheten til objektet sammenlignet med sann verdi. Standardavvik er i utgangspunktet et mål på det tilfeldige avviket og det innebærer at vi forutsetter at det systematiske avviket i liten grad påvirker nøyaktigheten til posisjoneringa. For fotogrammetriske data settes som hovedregel verdien lik kravet til standardavvik ved datafangst. Se standarden Geodatakvalitet for nærmere definisjon av standardavvik og hvordan dette defineres, beregnes og kontrolleres.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- datafangstmetode<wbr />Høyde</td>
      <td>Metoden brukt for høyderegistrering av posisjon.<br /><br />Det er bare nødvending å angi en verdi for egenskapen dersom datafangstmetode for høyde avviker fra datafangstmetode for grunnriss.</td>
      <td><a href="#kodeliste-datafangstmetode">Datafangstmetode</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet<wbr />Høyde</td>
      <td>Standardavviket til posisjoneringa av objektet oppgitt i cm.<br /><br />I de aller fleste sammenhenger benyttes en anslått eller forventet verdi for standardavviket, men dersom man faktisk har standardavviket til posisjoneringa av objektet oppgitt i cm.<br /><br />I de aller fleste sammenhenger benyttes en anslått eller forventet verdi for standardavvik, men dersom man har en beregnet verdi skal denne benyttes.<br /><br />Merknad:<br />Verdien er ment å beskrive nøyaktigheten til objektet sammenlignet med sann verdi. Standardavvik er i utgangspunktet et mål på det tilfeldige avviket og det innebærer at vi forutsetter at det systematiske avviket i liten grad påvirker nøyaktigheten til posisjoneringa. For fotogrammetriske data settes som hovedregel verdien lik kravet til standardavvik ved datafangst. Se standarden Geodatakvalitet for nærmere definisjon av standardavvik og hvordan dette defineres, beregnes og kontrolleres.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>høydereferanse</td>
      <td>Angir hvilken del av objektet høydeverdien refererer til.<br /><br />Må angis dersom objektet har høydeverdi ("høyde over havet")</td>
      <td><a href="#kodeliste-høydereferanse">Høydereferanse</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>informasjon</td>
      <td>Utfyllende tekst</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
Fellesegenskaper

**Assosiasjoner**
NrlLuftspenn – rolle: nrlLuftspenn – kardinalitet: 0..*

### Kodelister

#### <a id="kodeliste-linjetype"></a>«CodeList» LinjeType

**Definisjon:** Kodeliste for NRL linjetyper.

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>true</td>
    </tr>
    <tr>
      <th scope="row">codeList</th>
      <td><a href="https://register.geonorge.no/sosi-kodelister/luftfartshinder/nrl-rapportering/1.0/linjetype">https://register.geonorge.no/sosi-kodelister/luftfartshinder/nrl-rapportering/1.0/linjetype</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-luftspenntype"></a>«CodeList» LuftspennType

**Definisjon:** Kodeliste for NRL luftspenn.

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>true</td>
    </tr>
    <tr>
      <th scope="row">codeList</th>
      <td><a href="https://register.geonorge.no/sosi-kodelister/luftfartshinder/nrl-rapportering/1.0/luftspenntype">https://register.geonorge.no/sosi-kodelister/luftfartshinder/nrl-rapportering/1.0/luftspenntype</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-status"></a>«CodeList» Status

**Definisjon:** Objektets tilstand.

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>true</td>
    </tr>
    <tr>
      <th scope="row">codeList</th>
      <td><a href="https://register.geonorge.no/sosi-kodelister/luftfartshinder/nrl-rapportering/1.0/status">https://register.geonorge.no/sosi-kodelister/luftfartshinder/nrl-rapportering/1.0/status</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-verifisertrapporteringsnøyaktighet"></a>«CodeList» VerifisertRapporteringsnøyaktighet

**Definisjon:** Verifikasjon av at objektet som er meldt inn til NRL oppfyller kravene til rapporteringsnøyaktighet angitt i luftfartshinderforskriften. Kravene til rapporteringsnøyaktighet kan endre seg fra en versjon av forskriften til neste. Hvilken versjon av luftfartshinderforskriften, med tilhørende §§, som rapporteringen er iht. må angis.
Merknad: Med rapporteringsnøyaktighet menes her innenfor hvilke nøyaktighetskrav i grunnriss og høyde (x, y, z), samt maksimal vertikal avstand (h) som gjelder ved rapportering til NRL.

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>true</td>
    </tr>
    <tr>
      <th scope="row">codeList</th>
      <td><a href="https://register.geonorge.no/sosi-kodelister/luftfartshinder/nrl-rapportering/1.0/verifisertrapporteringsn%C3%B8yaktighet">https://register.geonorge.no/sosi-kodelister/luftfartshinder/nrl-rapportering/1.0/verifisertrapporteringsn%C3%B8yaktighet</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-luftfartshindermerking"></a>«CodeList» Luftfartshindermerking

**Definisjon:** Visuell merking benyttet ved merking av luftfartshinder. Gjelder ikke hinderlys. For informasjon om krav til merking, se forskrift om rapportering, registrering og merking av luftfartshinder.

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>true</td>
    </tr>
    <tr>
      <th scope="row">codeList</th>
      <td><a href="https://register.geonorge.no/sosi-kodelister/luftfartshinder/nrl-rapportering/1.0/luftfartshindermerking">https://register.geonorge.no/sosi-kodelister/luftfartshinder/nrl-rapportering/1.0/luftfartshindermerking</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-luftfartshinderlyssetting"></a>«CodeList» Luftfartshinderlyssetting

**Definisjon:** Hinderlys benyttet ved merking av luftfartshinder. For informasjon om krav til merking, se forskrift om rapportering, registrering og merking av luftfartshinder.

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>true</td>
    </tr>
    <tr>
      <th scope="row">codeList</th>
      <td><a href="https://register.geonorge.no/sosi-kodelister/luftfartshinder/nrl-rapportering/1.0/luftfartshinderlyssetting">https://register.geonorge.no/sosi-kodelister/luftfartshinder/nrl-rapportering/1.0/luftfartshinderlyssetting</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-materiale"></a>«CodeList» Materiale

**Definisjon:** Dominerende overflatemateriale for luftfartshinder

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">codeList</th>
      <td><a href="https://register.geonorge.no/sosi-kodelister/luftfartshinder/nrl-rapportering/1.0/materiale">https://register.geonorge.no/sosi-kodelister/luftfartshinder/nrl-rapportering/1.0/materiale</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-datafangstmetode"></a>«CodeList» Datafangstmetode

**Definisjon:** metode som ligger til grunn for registrering av posisjon

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>true</td>
    </tr>
    <tr>
      <th scope="row">codeList</th>
      <td><a href="https://register.geonorge.no/sosi-kodelister/fkb/generell/5.0/datafangstmetode">https://register.geonorge.no/sosi-kodelister/fkb/generell/5.0/datafangstmetode</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-høydereferanse"></a>«CodeList» Høydereferanse

**Definisjon:** Angir hvilken del av objektet høydeverdien refererer til.

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">codeList</th>
      <td><a href="https://register.geonorge.no/sosi-kodelister/luftfartshinder/nrl-rapportering/1.0/h%C3%B8ydereferanse">https://register.geonorge.no/sosi-kodelister/luftfartshinder/nrl-rapportering/1.0/h%C3%B8ydereferanse</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-punkttype"></a>«CodeList» PunktType

**Definisjon:** Kodeliste for NRL punkttyper.

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>true</td>
    </tr>
    <tr>
      <th scope="row">codeList</th>
      <td><a href="https://register.geonorge.no/sosi-kodelister/luftfartshinder/nrl-rapportering/1.0/punkttype">https://register.geonorge.no/sosi-kodelister/luftfartshinder/nrl-rapportering/1.0/punkttype</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-flatetype"></a>«CodeList» FlateType

**Definisjon:** Kodeliste for NRL flatetyper.

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>true</td>
    </tr>
    <tr>
      <th scope="row">codeList</th>
      <td><a href="https://register.geonorge.no/sosi-kodelister/luftfartshinder/nrl-rapportering/1.0/flatetype">https://register.geonorge.no/sosi-kodelister/luftfartshinder/nrl-rapportering/1.0/flatetype</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-masttype"></a>«CodeList» MastType

**Definisjon:** Kodeliste for NRL mast.

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>true</td>
    </tr>
    <tr>
      <th scope="row">codeList</th>
      <td><a href="https://register.geonorge.no/sosi-kodelister/luftfartshinder/nrl-rapportering/1.0/masttype">https://register.geonorge.no/sosi-kodelister/luftfartshinder/nrl-rapportering/1.0/masttype</a></td>
    </tr>
  </tbody>
</table>
