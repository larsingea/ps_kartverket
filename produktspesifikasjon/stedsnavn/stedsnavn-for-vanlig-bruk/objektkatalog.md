### Datamodell

**Kilde:** [SOSI UML XMI-fil](https://sosi.geonorge.no/svn/SOSI/SOSI%20Del%203/Statens%20kartverk/StedsnavnForVanligBruk-20210101.xml)

<a href="stedsnavn-for-vanlig-bruk_feature_catalogue.png" title="Klikk for stor visning"><img src="stedsnavn-for-vanlig-bruk_feature_catalogue.png" alt="Datamodell Stedsnavn for vanlig bruk" style="max-width: 100%; height: auto;" /></a>

#### Sted

Sted inneholder opplysninger som beskriver lokaliteten/objektet, blant annet navneobjekttype, beliggenhet og referanser.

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
      <td>kommune</td>
      <td>Stedets kommunetilknytning avhenger av stedets geografiske beligenhet og viser hvilke kommuner stedet ligger i.</td>
      <td>Kommune<br />(datatype)</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>- fylkesnavn</td>
      <td>Navnet på fylket, navnet vises på flere språk med riktig rekkefølge på språkene dersom fylket er flerspråklig.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- fylkesnummer</td>
      <td>Fylkesnummer er definerte identifikasjonskoder for norske fylker og to territorier (Svalbard og Jan Mayen).</td>
      <td><a href="#kodeliste-fylkesnummer">Fylkesnummer</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- kommunenavn</td>
      <td>Navnet på kommunen, navnet vises på flere språk i riktig rekkefølge dersom kommunen er flerspråklig.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- kommunenummer</td>
      <td>Kommunenummer er et firesifret nummer for å identifisere kommuner (eks.: 0101) som er unikt for hver kommune i Norge.</td>
      <td><a href="#kodeliste-kommunenummer">Kommunenummer</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>land</td>
      <td>Landet som stedet er i.</td>
      <td><a href="#kodeliste-landkode">Land<wbr />Kode</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>matrikkelenhetreferanse</td>
      <td>Referanse til matrikkelenhet i matrikkelen (eiendomsregisteret).</td>
      <td>Matrikkelenhetreferanse<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- bruksnummer</td>
      <td>Bruksnummer fra matrikkelen.</td>
      <td>Integer</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- festenummer</td>
      <td>Festenummer fra matrikkelen.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- gaardsnummer</td>
      <td>Gårdsnummer fra matrikkelen.</td>
      <td>Integer</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- kommunenummer</td>
      <td>Kommunenummer fra matrikkelen.</td>
      <td><a href="#kodeliste-kommunenummer">Kommunenummer</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- matrikkel<wbr />Id</td>
      <td>Unik matrikkelenhetId for matrikkelenhetreferanser.</td>
      <td>Integer</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- oppdateringsdato</td>
      <td>Dato for siste oppdatering av matrikkelreferanse.</td>
      <td>Date<wbr />Time</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- registreringsdato</td>
      <td>Dato for registrering av matrikkelreferanse.</td>
      <td>Date<wbr />Time</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- seksjonsnummer</td>
      <td>Seksjonsnummer fra matrikkelen.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>multikurve</td>
      <td>Stedets utstrekning representert som multikurve. Kun aktuell for steder som har navneobjekttypen Adressenavn.</td>
      <td>GM_<wbr />Multi<wbr />Curve</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>multipunkt</td>
      <td>Multipunktet består av posisjoner navnet til det aktuelle stedet har blitt presentert på offentlig-utgitte kart.<br /><br />Som regel representerer det første punkt i multipunktet stedets faktiske beliggenhet.</td>
      <td>GM_<wbr />Multi<wbr />Point</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>navneobjektgruppe</td>
      <td>Mellomnivå i navneobjekttype-hierarkiet.</td>
      <td><a href="#kodeliste-navneobjektgruppe">Navneobjektgruppe</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>navneobjekthovedgruppe</td>
      <td>Generelle navneobjekttypegrupper, øverste nivå i navneobjekttypehierarkiet.</td>
      <td><a href="#kodeliste-navneobjekthovedgruppe">Navneobjekthovedgruppe</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>navneobjekttype</td>
      <td>Stedets navneobjekttype. Det mest spesifikke nivået i navneobjekttypehierarkiet.</td>
      <td><a href="#kodeliste-navneobjekttype">Navneobjekttype</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>område</td>
      <td>Polygon som representerer stedets utstrekning.</td>
      <td>GM_<wbr />Surface</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>posisjon</td>
      <td>Punkt som representerer stedets beliggenhet.</td>
      <td>GM_<wbr />Point</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>senterlinje</td>
      <td>Kurve som representerer stedets utstrekning.</td>
      <td>GM_<wbr />Curve</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>sortering</td>
      <td>Sorteringskoden brukes til utvalg og presentasjon i SSR-klienten (internt saksbehandlingssystem). Skalaen går fra A til N, der steder med viktighetA er kun relevante innenfor et lite område og viktighetN er brukt på nasjonsnavn.</td>
      <td><a href="#kodeliste-sortering1kode">Sortering1<wbr />Kode</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>språkprioritering</td>
      <td>Rekkefølge for presentasjon av et steds stedsnavn når stedet har navn på flere språk.</td>
      <td><a href="#kodeliste-språkprioriteringkode">Språkprioritering<wbr />Kode</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>stedsnavn</td>
      <td>Stedets navn. Et sted kan ha ett eller flere navn på ett eller flere språk.</td>
      <td>Stedsnavn<br />(datatype)</td>
      <td>1..*</td>
    </tr>
    <tr>
      <td>- annen<wbr />Skrivemåte</td>
      <td>Skrivemåte(r) som er registrert på det aktuelle navnet, men som ikke er anbefalt å bruke i det offentlige.</td>
      <td>Skrivemåte<br />(datatype)</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>- - komplettskrivemåte</td>
      <td>Fullstendig skrivemåte.<br />Skrivemåter av samiske og kvenske navn kan ha registrert flere kasusformer i SSR, og i de tilfellene vil det være kasusene Genitiv eller Genitiv/Akkusativ som presenteres i dette datasettet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- - skrivemåtenummer</td>
      <td>Skrivemåtenummeret er unikt innenfor stedsnavnet skrivemåten er registrert på.<br />SSR-oppslagsnummeret består av Stedsnummer, Stedsnavnnummer og Skrivemåtenummer (eksempel: 1234/1/1).</td>
      <td>Integer</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- - skrivemåtestatus</td>
      <td>Gjeldende status for skrivemåten.</td>
      <td><a href="#kodeliste-skrivemåtestatuskode">Skrivemåtestatus<wbr />Kode</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- - statusdato</td>
      <td>Datoen den gjeldende skrivemåtestatusen gjelder fra.</td>
      <td>Date</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnesaksstatusdato</td>
      <td>Datoen som gjeldende navnesaksstatus gjelder fra.</td>
      <td>Date</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnesakstatus</td>
      <td>Gjeldende saksbehandlingsstatus for stedsnavnet og de tilhørende skrivemåtene.</td>
      <td><a href="#kodeliste-navnesakstatuskode">Navnesakstatus<wbr />Kode</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnestatus</td>
      <td>Gjeldende navnestatus for stedsnavnet.</td>
      <td><a href="#kodeliste-navnestatuskode">Navnestatuskode</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- offentlig<wbr />Bruk</td>
      <td>True = Stedsnavnet kan brukes i offentlig kommunikasjon.<br />False = Stedsnavnet skal ikke brukes i offentlig kommunikasjon.</td>
      <td>Boolean</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- skrivemåte</td>
      <td>Skrivemåten(e) som er anbefalt til offentlig bruk. Som regel er det bare én anbefalt skrivemåte, men det kan forekomme stedsnavn med to eller flere vedtatte skrivemåter.</td>
      <td>Skrivemåte<br />(datatype)</td>
      <td>1..*</td>
    </tr>
    <tr>
      <td>- - komplettskrivemåte</td>
      <td>Fullstendig skrivemåte.<br />Skrivemåter av samiske og kvenske navn kan ha registrert flere kasusformer i SSR, og i de tilfellene vil det være kasusene Genitiv eller Genitiv/Akkusativ som presenteres i dette datasettet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- - skrivemåtenummer</td>
      <td>Skrivemåtenummeret er unikt innenfor stedsnavnet skrivemåten er registrert på.<br />SSR-oppslagsnummeret består av Stedsnummer, Stedsnavnnummer og Skrivemåtenummer (eksempel: 1234/1/1).</td>
      <td>Integer</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- - skrivemåtestatus</td>
      <td>Gjeldende status for skrivemåten.</td>
      <td><a href="#kodeliste-skrivemåtestatuskode">Skrivemåtestatus<wbr />Kode</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- - statusdato</td>
      <td>Datoen den gjeldende skrivemåtestatusen gjelder fra.</td>
      <td>Date</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- språk</td>
      <td>Språk for det aktuelle stedsnavnet.</td>
      <td><a href="#kodeliste-språkkode">Språk<wbr />Kode</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- stedsnavnnummer</td>
      <td>Stedsnavnsnummeret er unikt innenfor stedet skrivemåten er registrert på.<br />SSR-oppslagsnummeret består av Stedsnummer, Stedsnavnnummer og Skrivemåtenummer (eksempel: 1234/1/1).</td>
      <td>Integer</td>
      <td>1</td>
    </tr>
    <tr>
      <td>stedsnummer</td>
      <td>Stedsnummeret er unikt i SSR.<br />SSR-oppslagsnummeret består av Stedsnummer, Stedsnavnnummer og Skrivemåtenummer (eks: 1234/1/1).</td>
      <td>Integer</td>
      <td>1</td>
    </tr>
    <tr>
      <td>vegreferanse</td>
      <td>Referanse til Veg i matrikkelen. Det er kun steder med navneobjekttypen Adressenavn som har denne typen referanse.</td>
      <td>Vegreferanse<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- adressekode</td>
      <td>Unik kode for vegen i matrikkelen i gjeldende kommune.</td>
      <td>Integer</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- kommunenummer</td>
      <td>4 sifret kommunenummer.</td>
      <td><a href="#kodeliste-kommunenummer">Kommunenummer</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- matrikkel<wbr />Id</td>
      <td>Unik vegId for vegreferanser og unik matrikkelenhetId for matrikkelenhetreferanser.</td>
      <td>Integer</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- oppdateringsdato</td>
      <td>Dato for siste oppdatering av matrikkelreferanse.</td>
      <td>Date<wbr />Time</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- registreringsdato</td>
      <td>Dato for registrering av matrikkelreferanse.</td>
      <td>Date<wbr />Time</td>
      <td>1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Fellesegenskaper</th>
    </tr>
    <tr>
      <td>datauttaksdato</td>
      <td>dato for uttak fra en database<br /><br />Merknad:<br />Skiller seg fra Kopidato ved at en ikke skiller på om det er uttak fra en originaldatabase eller en kopidatabase.</td>
      <td>Date<wbr />Time</td>
      <td>1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator av et objekt<br /><br />Merknad: Det er dataleverendørens ansvar å sørge for at den lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til et objekt, anbefales å være en http-URI<br /><br />Eksempel: <a href="http://data.geonorge.no/SentraltStedsnavnsregister/1.0">http://data.geonorge.no/SentraltStedsnavnsregister/1.0</a><br /><br />Merknad : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og må være registrert i data.geonorge.no eller data.norge.no</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans)</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>dato for siste endring på objektetdataene<br /><br />Merknad:<br />Oppdateringsdato kan være forskjellig fra Datafangsdato ved at data som er registrert kan bufres en kortere eller lengre periode før disse legges inn i datasystemet (databasen).</td>
      <td>Date<wbr />Time</td>
      <td>1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
Fellesegenskaper

#### Fellesegenskaper (abstrakt)

abstrakt objekttype som bærer sentrale egenskaper som er anbefalt for bruk i produktspesifikasjoner.<br /><br />Merknad: Disse egenskapene skal derfor ikke modelleres inn i fagområdemodeller.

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
      <td>datauttaksdato</td>
      <td>dato for uttak fra en database<br /><br />Merknad:<br />Skiller seg fra Kopidato ved at en ikke skiller på om det er uttak fra en originaldatabase eller en kopidatabase.</td>
      <td>Date<wbr />Time</td>
      <td>1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator av et objekt<br /><br />Merknad: Det er dataleverendørens ansvar å sørge for at den lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til et objekt, anbefales å være en http-URI<br /><br />Eksempel: <a href="http://data.geonorge.no/SentraltStedsnavnsregister/1.0">http://data.geonorge.no/SentraltStedsnavnsregister/1.0</a><br /><br />Merknad : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og må være registrert i data.geonorge.no eller data.norge.no</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans)</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>dato for siste endring på objektetdataene<br /><br />Merknad:<br />Oppdateringsdato kan være forskjellig fra Datafangsdato ved at data som er registrert kan bufres en kortere eller lengre periode før disse legges inn i datasystemet (databasen).</td>
      <td>Date<wbr />Time</td>
      <td>1</td>
    </tr>
  </tbody>
</table>

### Kodelister

#### <a id="kodeliste-fylkesnummer"></a>«CodeList» Fylkesnummer

**Definisjon:** Tosifret fylkesnummer. Merk at denne kodelista er spesifikk for stedsnavndata siden den inneholder både gjeldende og utgåtte fylker.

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
      <td><a href="https://register.geonorge.no/sosi-kodelister/inndelinger/inndelingsbase/fylkesnummer">https://register.geonorge.no/sosi-kodelister/inndelinger/inndelingsbase/fylkesnummer</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-kommunenummer"></a>«CodeList» Kommunenummer

**Definisjon:** Firesifret kommunenummer. Merk at denne kodelista er spesifikk for stedsnavndata siden den inneholder både gjeldende og utgåtte kommuner.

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
      <td><a href="https://register.geonorge.no/sosi-kodelister/inndelinger/inndelingsbase/kommunenummer">https://register.geonorge.no/sosi-kodelister/inndelinger/inndelingsbase/kommunenummer</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-landkode"></a>«CodeList» LandKode

**Definisjon:** Navn på land + «Internasjonalt farvann» og «Uspesifisert».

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
      <td><a href="https://register.geonorge.no/sosi-kodelister/stedsnavn/landkode">https://register.geonorge.no/sosi-kodelister/stedsnavn/landkode</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-navneobjektgruppe"></a>«CodeList» Navneobjektgruppe

**Definisjon:** Mellomnivå i navneobjekttype-hierarkiet.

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
      <td><a href="https://register.geonorge.no/sosi-kodelister/stedsnavn/navneobjektgruppe">https://register.geonorge.no/sosi-kodelister/stedsnavn/navneobjektgruppe</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-navneobjekthovedgruppe"></a>«CodeList» Navneobjekthovedgruppe

**Definisjon:** Øverste nivå i navneobjekttype-hierarkiet.
Hovedgruppene følger i hovedsak INSPIRE Geographical Names «Named Place Type», med følgende unntak:
1. Hovedgruppen «Bebyggelse» omfatter både INSPIREs «populatedPlace» og «building».
2. Hovedgruppene «sjø» og «ferskvann» kan betraktes som underkategorier av INSPIREs «hydrography».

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
      <td><a href="https://register.geonorge.no/sosi-kodelister/stedsnavn/navneobjekthovedgruppe">https://register.geonorge.no/sosi-kodelister/stedsnavn/navneobjekthovedgruppe</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-navneobjekttype"></a>«CodeList» Navneobjekttype

**Definisjon:** Sted-/lokalitetstyper.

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
      <td><a href="https://register.geonorge.no/sosi-kodelister/stedsnavn/navneobjekttype">https://register.geonorge.no/sosi-kodelister/stedsnavn/navneobjekttype</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-sortering1kode"></a>«CodeList» Sortering1Kode

**Definisjon:** Kode for sortering steder etter hvor viktig stedet/lokaliteten er. Koden brukes av saksbehandlingsklienten (SSR) til å vurdere om stedsnavnet skal vises i ulike målestokker og ved plasseringskonflikt under visning i kartbildet. Alle store bokstaver fra og med A til og med N, A er minst viktig og N er viktigst.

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
      <td><a href="https://register.geonorge.no/sosi-kodelister/stedsnavn/sortering1kode">https://register.geonorge.no/sosi-kodelister/stedsnavn/sortering1kode</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-språkprioriteringkode"></a>«CodeList» SpråkprioriteringKode

**Definisjon:** Prioriteringsrekkefølge som benyttes for presentasjon når et sted har navn på flere av de offisielle norske språkene, jf. forskriften § 7 annet ledd.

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
      <td><a href="https://register.geonorge.no/sosi-kodelister/stedsnavn/språkprioriteringkode">https://register.geonorge.no/sosi-kodelister/stedsnavn/språkprioriteringkode</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-skrivemåtestatuskode"></a>«CodeList» SkrivemåtestatusKode

**Definisjon:** Statuskodene beskriver skrivemåters autorisasjonsgrad. Statusene Vedtatt, Godkjent og Vedtatt navneledd tilsier at skrivemåten er autorisert til offentlig bruk. Statusen Privat brukes på navneobjekt som ikke skal behandles etter Lov om stadnamn.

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
      <td><a href="https://register.geonorge.no/sosi-kodelister/stedsnavn/skrivemåtestatuskode">https://register.geonorge.no/sosi-kodelister/stedsnavn/skrivemåtestatuskode</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-navnesakstatuskode"></a>«CodeList» NavnesakstatusKode

**Definisjon:** Saksbehandlingsstatuser for stedsnavn.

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
      <td><a href="https://register.geonorge.no/sosi-kodelister/stedsnavn/navnesakstatuskode">https://register.geonorge.no/sosi-kodelister/stedsnavn/navnesakstatuskode</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-navnestatuskode"></a>«CodeList» Navnestatuskode

**Definisjon:** Alle navn i SSR har en navnestatus. Navnestatus har mest relevans for steder som har to eller flere stedsnavn på samme språk. Blant stedsnavn som tilhører samme sted fungerer navnestatusene til stedsnavn på ett språk er uavhengige av navnestatusene til stedsnavn på andre språk.

Navnestatusene Hovednavn, Sidenavn og Undernavn er autoriserte for offentlig bruk dersom det aktuelle stedsnavnet har en skrivemåte som er autorisert for offentlig bruk. Navnestatusene gir føringer for presentasjon av et steds navn, men ellers er navna å regne som likestilte. Offentlige organ kan velge å bruke bare et hovednavn, ett sidenavn eller et undernavn ved presentasjon eller skilting, men i praksis vil det være mest praktisk for publikum å benytte hovednavn fremfor undernavn.

Navnestatusene Historisk, Feilført og Avslått navnevalg er ikke autoriserte for offentlig bruk.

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
      <td><a href="https://register.geonorge.no/sosi-kodelister/stedsnavn/navnestatuskode">https://register.geonorge.no/sosi-kodelister/stedsnavn/navnestatuskode</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-språkkode"></a>«CodeList» SpråkKode

**Definisjon:** Språk for stedsnavn.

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
      <td><a href="https://register.geonorge.no/sosi-kodelister/stedsnavn/SpråkKode">https://register.geonorge.no/sosi-kodelister/stedsnavn/SpråkKode</a></td>
    </tr>
  </tbody>
</table>
