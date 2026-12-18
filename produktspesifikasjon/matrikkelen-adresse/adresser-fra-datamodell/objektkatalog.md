### Datamodell

**Kilde:** [SOSI UML XMI-fil](https://sosi.geonorge.no/svn/SOSI/SOSI%20Del%203/Statens%20kartverk/Matrikkelen-Adresse_20200501.xml)

<a href="adresser-fra-datamodell_feature_catalogue.png" title="Klikk for stor visning"><img src="adresser-fra-datamodell_feature_catalogue.png" alt="Datamodell Adresser fra datamodell" style="max-width: 100%; height: auto;" /></a>

#### Matrikkeladresse

offisiell adresse i form av et gårds- og bruksnummer og eventuelt et festenummer, eventuelt også et undernummer (Matrikkelforskriften § 2j)<br /><br />Merknad:<br />Matrikkeladresse er adresseidentifikasjon i et område der det ikke er tildelt vegadresse.<br /><br />Merknad2: Eventuelle bruksenhetsnummer som del av offisiell adresse kan ligge som egenskaper til matrikkeladressen<br /><br />Merknad3: Seksjonsnummer er ikke en del av den logiske identen for matrikkeladresse, - se egenskapen adressetekst.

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
      <td>undernummer</td>
      <td>Fortløpende nummerering av matrikkeladresser med samme gårds-, bruks- og festenummer.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Adresse</th>
    </tr>
    <tr>
      <td>adresse<wbr />Tekst</td>
      <td>Del av offisiell adresse, men uten bruksenhetsnummer for adresser som ligger til bruksenheter/boliger<br /><br />Vegadresse:<br />,<br />ev= hvis fins. Hvis ikke skal formateringstegn utgå foran/bak.<br /><br />Matrikkeladresse:<br />, //-<br />ev= hvis fins. Hvis ikke skal formateringstegn utgå foran/bak.<br /><br />Eksempel:<br />"Storgata 2B" eller "123/4-2"<br />Der det i tillegg er adressetilleggsnavn:<br />"Haugen, Storgata 2B" eller "Midtgard, 123/4-2"<br /><br />Merknad:<br />Adressene er unike innenfor en kommune.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>adresse<wbr />Tekst<wbr />Uten<wbr />Adressetilleggsnavn</td>
      <td>Del av offisiell adresse, men uten bruksenhetsnummer for adresser som ligger til bruksenheter/boliger, - og uten eventuelle adressetilleggsnavn<br /><br />Vegadresse:<br /><br />ev= hvis fins. Hvis ikke skal formateringstegn utgå foran/bak.<br /><br />Matrikkeladresse:<br />//-<br />ev= hvis fins. Hvis ikke skal formateringstegn utgå foran/bak.<br /><br />Eksempel:<br />"Fjellvegen 2B" eller "12/4"<br />"Storgata 3" eller "12/5/3-2"</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>adressetilleggsnavn</td>
      <td>Nedarvet bruksnavn, navn på en institusjon eller bygning eller grend brukt som del av den offisielle adressen<br /><br />Merknad:<br />Eier kan kreve og kommunen kan tildele adressetilleggsnavn til en offisiell adresse etter vilkår i matrikkelforskriften § 54  og § 55. Hvilken regel den er tildelt etter skal registreres i matrikkelen (adressetilleggsnavnkilde)</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>adressetilleggsnavn<wbr />Kilde</td>
      <td>opprinnelsen til adressetilleggsnavnet (§§ 54 og 55 i matrikkelforskriften)</td>
      <td><a href="#kodeliste-adressetilleggsnavnkildekode">Adressetilleggsnavn<wbr />Kilde<wbr />Kode</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>atkomst<wbr />Id</td>
      <td>Kobling til atkomst i Matrikkelen (Atkomstens lokalId i matrikkelsystemet)</td>
      <td>Character<wbr />String</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>bruksenhetsnummer<wbr />Tekst</td>
      <td>Del av offisiell adresse (bruksenhetsnummer) til en bruksenhet, f.eks en leilighet i flerboligbygg.<br /><br />Merknad:<br />Bokstaven og de to første tallene angir hvilken etasje leiligheten ligger i, og de to siste angir leilighetens nummer i etasjen, regnet fra venstre mot høyre.<br /><br />Eksempel: "H0102", "K0101"</td>
      <td>Character<wbr />String</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>grunnkrets</td>
      <td>adressens knytning til grunnkrets. Grunnkrets er den minste geografiske enhet det blir beregnet statistikk på<br /><br />Merknad:<br />En kommune er delt inn i flere grunnkretser.</td>
      <td>Grunnkrets<wbr />Id<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- grunnkretsnummer</td>
      <td>består av 8 siffer, hvor de fire første er kommunenummer, de to neste er delområdenummer og de to siste angir grunnkrets<br /><br />Merknad:<br />Det skal benyttes ledende nuller.<br /><br />Grunnkretskatalogen utgis og ajourføres av SSB, og er den offisielle listen over grunnkretser.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- grunnkretsnavn</td>
      <td>offisielt navn fra grunnkretskatalogen til SSB</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kommunenavn</td>
      <td>navn (norsk) på en kommune</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>kommunenummer</td>
      <td>nummerering av kommunen i henhold til Statistisk sentralbyrå sin offisielle liste<br /><br />Merknad: Det presiseres at kommunenummer alltid skal ha 4 siffer, dvs. eventuelt med ledende null.</td>
      <td><a href="#kodeliste-kommunenummer">Kommunenummer</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>matrikkelnummer<wbr />Adresse</td>
      <td>entydig identifisering av matrikkelenhet innen kommune, definert i matrikkelforskrift § 7e<br /><br />Merknad (teknisk): Hentes fra adresse (link til matrikkelenhet fra adresse i matrikkelen)</td>
      <td>Matrikkelnummer<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- kommunenummer</td>
      <td>nummerering av kommuner i henhold til Statistisk sentralbyrå sin offisielle liste<br /><br />Merknad: Det presiseres at kommune alltid skal ha 4 siffer, dvs. eventuelt med ledende null. Kommune benyttes for kopling mot en rekke andre registre som også benytter 4 siffer.</td>
      <td><a href="#kodeliste-kommunenummer">Kommunenummer</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- gardsnummer</td>
      <td>En kommune er delt inn i flere gårder, og alle matrikkelenheter ligger på en gårdsenhet. Gårdsnummer er nummeret på en gårdsenhet i matrikkelen og er unikt innenfor hver kommune. Forkortelsen er gnr</td>
      <td>Integer</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- bruksnummer</td>
      <td>Hver gård er delt opp i et eller flere bruk. Neste ledige bruksnummer innen et gårdsnummer tildeles automatisk. Forkortelsen er bnr</td>
      <td>Integer</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- festenummer</td>
      <td>Fortløpende nummerering av fester under gårdsnummer/bruksnummer. Forkortelsen er fnr</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- seksjonsnummer</td>
      <td>Fortløpende nummerering av seksjoner under gårdsnummer/bruksnummer og eventuelt festenummer.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>postnummerområde</td>
      <td>adressens knytning til postnummerområde, geografisk område med felles postnummer, og en underinndeling av postområde</td>
      <td>Postnummerområde<wbr />Id<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- postnummer</td>
      <td>firesifret kode som identifiserer et postnummerområde<br /><br />Merknad: Det første sifferet angir postsone, de to første sifrene angir postregion, de tre første sifrene angir postområde og alle fire sifrene angir postnummerområde/poststed.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- poststed</td>
      <td>navn på poststed i henhold til Postens egne lister</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>representasjonspunkt</td>
      <td>Representasjonspunkt for adressen. Angir normalt atkomsten til en bygning, bolig eller andre objekter og steder.<br /><br />Merknad:<br />Dersom en adresse kun gjelder en bygning med en adresse, plasseres punktet innenfor bygningens omriss like ved inngang /atkomst.<br />Det samme gjelder dersom det er knyttet flere adresser til flere innganger/atkomster til en bygning. Adressepunktene plasseres like ved de respektive innganger/atkomster innenfor bygningens omriss. For bygg med altangang eller svalgang med atkomst til den enkelte bolig via utvendig atkomsttrapp, plasseres adressepunktet i trapp nærmest terrengnivå<br /><br />For ubebygde eiendommer verifiseres det at punktet er innenfor teigen og ved atkomst.</td>
      <td>Punkt</td>
      <td>1</td>
    </tr>
    <tr>
      <td>sokn</td>
      <td>adressens kobling til sokn, den minste geistlige enheten og bestyres av en sokneprest<br /><br />Merknad:<br />Folket som er medlem i Den norske kirke og bosatt innenfor et sokn betegnes som menighet.</td>
      <td>Sokne<wbr />Id<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- soknenummer</td>
      <td>unik identifikasjon av et sokn i form av 8-sifre<br /><br />Merknad:<br />De to første siffer står for bispedømme, to neste for prosti, to neste for prestegjeld (utgått, men inngår i nummerering) og to siste for sokn.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- organisasjonsnummer</td>
      <td>entydig identifisering av foretak i Brønnøysundregisteret</td>
      <td>Integer</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- soknenavn</td>
      <td>navn på soknet</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tettsted</td>
      <td>adressens tilknytning til tettsted, område hvor det bor minst 200 personer, og avstanden mellom husene normalt ikke overstiger 50 meter (SSB)<br /><br />Merknad:<br />Hussamlinger som naturlig  hører med til tettstedet, tas med inntil en avstand på 400 meter fra tettstedskjernen.</td>
      <td>Tettsted<wbr />Id<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- tettstednummer</td>
      <td>består av en 4-sifret kode<br /><br />Merknad: Det skal benyttes ledende nuller.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- tettstednavn</td>
      <td>navn på tettsted bestemt av SSB</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>uuid<wbr />Adresse</td>
      <td>Objektidentifikator realisert som UUID forvaltet av matrikkelsystemet</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>valgkrets</td>
      <td>adressens knytning til valgkrets, valgkretsene har som formål å være en hensiktsmessig inndeling av kommuner ved valg, bl.a. for at velgerne ikke skal få for stor avstand til valglokalet<br /><br />Merknad: Inndelingen skal ivareta administrative formål, men har også i en viss grad blitt nyttet til å samle inn statistikk for planleggingsformål.</td>
      <td>Valgkrets<wbr />Id<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- valgkretsnummer</td>
      <td>løpenummer innenfor valgkretsens kommune</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- valgkretsnavn</td>
      <td>navn til valgkrets</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>uuid<wbr />Atkomst</td>
      <td>Kobling til atkomst i Matrikkelen (Atkomstens id realisert som UUID i matrikkelsystemet)<br /><br />Merknad:<br />UUID på Atkomst er ikke innført i Matrikkelen, men vil komme</td>
      <td>Character<wbr />String</td>
      <td>0..*</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra SOSI_Objekt-Adresse</th>
    </tr>
    <tr>
      <td>identifikasjon<wbr />Adresse</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<wbr />Adresse<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- adresse<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data-leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>dato for siste endring på objektetdataene<br /><br />Merknad:<br />Oppdateringsdato kan være forskjellig fra Datafangsdato ved at data som er registrert kan bufres en kortere eller lengre periode før disse legges inn i datasystemet (databasen).<br /><br />-Definition-<br />Date and time at which this version of the spatial object was inserted or changed in the spatial data set.</td>
      <td>Date<wbr />Time</td>
      <td>1</td>
    </tr>
    <tr>
      <td>datauttaksdato</td>
      <td>dato for uttak fra en database<br /><br />Merknad:<br />Skiller seg fra Kopidato ved at en ikke skiller på om det er uttak fra en originaldatabase eller en kopidatabase.</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>stedfesting<wbr />Verifisert</td>
      <td>angivelse om stedfestingen (koordinatene) er  kontrollert  og funnet i orden (verifisert)</td>
      <td>Boolean</td>
      <td>1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
Adresse

#### Atkomst

punkt som angir atkomst fra vegnett til en adresse.<br />Kommunen skal tillegge atkomstpunkt (koordinater) til adressen når det er nødvendig for å få klarere og mer entydige adresser.<br />Det er 3 lovlige alternativer for registrering av atkomst(er) på adresse:<br />1. Ingen atkomst registrert<br />2. Atkomst<br />3. AtkomstSommer og AtkomstVinter (hvis AtkomstSommer er registrert må også AtkomstVinter registreres og omvendt)<br /><br />Merknad: Atkomstpunktene kan ligge i en annen kommune enn adressepunktet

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
      <td>posisjon</td>
      <td>punkt i nærheten av vegnett som angir atkomst fra vegnett til en adresse.</td>
      <td>Punkt</td>
      <td>1</td>
    </tr>
    <tr>
      <td>type<wbr />Atkomst</td>
      <td>om atkomstpunktet er en generell atkomst uavhengig av årstid eller om det er en sommeratkomst eller vinteratkomst</td>
      <td><a href="#kodeliste-typeatkomst">Type<wbr />Atkomst</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>adresse<wbr />Id</td>
      <td>Kobling til adresse i Matrikkelen (Adressens lokalId i matrikkelsystemet)</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>uuid<wbr />Atkomst</td>
      <td>Objektidentifikator realisert som UUID, forvaltet av matrikkelsystemet<br /><br />Merknad:<br />UUID på Atkomst er ikke innført i Matrikkelen, men vil komme</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>uuid<wbr />Adresse</td>
      <td>Kobling til adresse i Matrikkelen (Adressens id i matrikkelsystemet realisert som UUID)</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra SOSI_Objekt-AdresseAtkomst</th>
    </tr>
    <tr>
      <td>identifikasjon<wbr />Atkomst</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<wbr />Atkomst<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- atkomst<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>dato for siste endring på objektetdataene<br /><br />Merknad:<br />Oppdateringsdato kan være forskjellig fra Datafangsdato ved at data som er registrert kan bufres en kortere eller lengre periode før disse legges inn i datasystemet (databasen).<br /><br />-Definition-<br />Date and time at which this version of the spatial object was inserted or changed in the spatial data set.</td>
      <td>Date<wbr />Time</td>
      <td>1</td>
    </tr>
    <tr>
      <td>datauttaksdato</td>
      <td>dato for uttak fra en database<br /><br />Merknad:<br />Skiller seg fra Kopidato ved at en ikke skiller på om det er uttak fra en originaldatabase eller en kopidatabase.</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opphav</td>
      <td>referanse til opphavsmaterialet, kildematerialet, organisasjons/publiseringskilde<br /><br />Merknad:<br />Kan også beskrive navn på person og årsak til oppdatering</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
SOSI_Objekt-AdresseAtkomst

#### SOSI_Objekt-AdresseAtkomst (abstrakt)

abstrakt objekt som bærer en rekke egenskaper som er fagområde-uavhengige og kan benyttes for alle objekttyper<br /><br />Merknad:<br />Spesielt i produktspesifikasjonsarbeid vil en velge egenskaper og av grensningslinjer fra denne klassen.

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
      <td>identifikasjon<wbr />Atkomst</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<wbr />Atkomst<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- atkomst<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>dato for siste endring på objektetdataene<br /><br />Merknad:<br />Oppdateringsdato kan være forskjellig fra Datafangsdato ved at data som er registrert kan bufres en kortere eller lengre periode før disse legges inn i datasystemet (databasen).<br /><br />-Definition-<br />Date and time at which this version of the spatial object was inserted or changed in the spatial data set.</td>
      <td>Date<wbr />Time</td>
      <td>1</td>
    </tr>
    <tr>
      <td>datauttaksdato</td>
      <td>dato for uttak fra en database<br /><br />Merknad:<br />Skiller seg fra Kopidato ved at en ikke skiller på om det er uttak fra en originaldatabase eller en kopidatabase.</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opphav</td>
      <td>referanse til opphavsmaterialet, kildematerialet, organisasjons/publiseringskilde<br /><br />Merknad:<br />Kan også beskrive navn på person og årsak til oppdatering</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
  </tbody>
</table>

#### Vegadresse

Offisiell adresse i form av et adressenavn og et adressenummer (matrikkelforskriften § 2i).<br /><br />Merknad:<br />Vegadresser er enkeltadresser innen en "veg" (adresseområde) i en kommune. Vegadresse identifiseres innen kommunen ved adressekode, husnummer (nummer) og eventuelt bokstav<br /><br />Merknad2: Eventuelle bruksenhetsnummer som del av offisiell adresse kan ligge som egenskaper til Vegadressen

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
      <td>adressekode</td>
      <td>Et nummer som entydig identifiserer adresserbare gater, veger, stier, plasser og områder som er ført i matrikkelen. For hvert adressenavn skal det således foreligge en adressekode, jf. matrikkelforskriften § 51.2.<br />Merknad: Adressekode er unik innenfor kommunen<br /><br />Merknad (teknisk): Avledet fra Veg-objektet i matrikkelsystemet</td>
      <td>Integer</td>
      <td>1</td>
    </tr>
    <tr>
      <td>adressenavn</td>
      <td>Navn på gate, veg, sti, plass eller område som er ført i matrikkelen. (matrikkelforskriften § 2e)<br /><br />Merknad (teknisk): Avledet fra Veg-objektet</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>bokstav</td>
      <td>del av adressenummer (jfr Matrikkelforskrift § 2f).<br /><br />Ved behov kan det i tillegg til tallet brukes en etterfølgende bokstav. Bokstav skal bare brukes for å unngå omnummerering i tidligere tildelte adresser. Bokstav skal gis i alfabetisk rekkefølge. (matrikkelforskrift § 52 tredje ledd).<br /><br />Merknad: Høyst en bokstav</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>nummer</td>
      <td>Del av adressenummer som er definert slik i matrikkelforskrift:<br /><br />et nummer og en eventuell bokstav (husnummer) som entydig identifiserer eiendommer, anlegg, bygninger eller innganger til bygninger innenfor en adresserbar gate, veg, sti, plass eller område (Forskrift § 2f).</td>
      <td>Integer</td>
      <td>1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Adresse</th>
    </tr>
    <tr>
      <td>adresse<wbr />Tekst</td>
      <td>Del av offisiell adresse, men uten bruksenhetsnummer for adresser som ligger til bruksenheter/boliger<br /><br />Vegadresse:<br />,<br />ev= hvis fins. Hvis ikke skal formateringstegn utgå foran/bak.<br /><br />Matrikkeladresse:<br />, //-<br />ev= hvis fins. Hvis ikke skal formateringstegn utgå foran/bak.<br /><br />Eksempel:<br />"Storgata 2B" eller "123/4-2"<br />Der det i tillegg er adressetilleggsnavn:<br />"Haugen, Storgata 2B" eller "Midtgard, 123/4-2"<br /><br />Merknad:<br />Adressene er unike innenfor en kommune.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>adresse<wbr />Tekst<wbr />Uten<wbr />Adressetilleggsnavn</td>
      <td>Del av offisiell adresse, men uten bruksenhetsnummer for adresser som ligger til bruksenheter/boliger, - og uten eventuelle adressetilleggsnavn<br /><br />Vegadresse:<br /><br />ev= hvis fins. Hvis ikke skal formateringstegn utgå foran/bak.<br /><br />Matrikkeladresse:<br />//-<br />ev= hvis fins. Hvis ikke skal formateringstegn utgå foran/bak.<br /><br />Eksempel:<br />"Fjellvegen 2B" eller "12/4"<br />"Storgata 3" eller "12/5/3-2"</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>adressetilleggsnavn</td>
      <td>Nedarvet bruksnavn, navn på en institusjon eller bygning eller grend brukt som del av den offisielle adressen<br /><br />Merknad:<br />Eier kan kreve og kommunen kan tildele adressetilleggsnavn til en offisiell adresse etter vilkår i matrikkelforskriften § 54  og § 55. Hvilken regel den er tildelt etter skal registreres i matrikkelen (adressetilleggsnavnkilde)</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>adressetilleggsnavn<wbr />Kilde</td>
      <td>opprinnelsen til adressetilleggsnavnet (§§ 54 og 55 i matrikkelforskriften)</td>
      <td><a href="#kodeliste-adressetilleggsnavnkildekode">Adressetilleggsnavn<wbr />Kilde<wbr />Kode</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>atkomst<wbr />Id</td>
      <td>Kobling til atkomst i Matrikkelen (Atkomstens lokalId i matrikkelsystemet)</td>
      <td>Character<wbr />String</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>bruksenhetsnummer<wbr />Tekst</td>
      <td>Del av offisiell adresse (bruksenhetsnummer) til en bruksenhet, f.eks en leilighet i flerboligbygg.<br /><br />Merknad:<br />Bokstaven og de to første tallene angir hvilken etasje leiligheten ligger i, og de to siste angir leilighetens nummer i etasjen, regnet fra venstre mot høyre.<br /><br />Eksempel: "H0102", "K0101"</td>
      <td>Character<wbr />String</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>grunnkrets</td>
      <td>adressens knytning til grunnkrets. Grunnkrets er den minste geografiske enhet det blir beregnet statistikk på<br /><br />Merknad:<br />En kommune er delt inn i flere grunnkretser.</td>
      <td>Grunnkrets<wbr />Id<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- grunnkretsnummer</td>
      <td>består av 8 siffer, hvor de fire første er kommunenummer, de to neste er delområdenummer og de to siste angir grunnkrets<br /><br />Merknad:<br />Det skal benyttes ledende nuller.<br /><br />Grunnkretskatalogen utgis og ajourføres av SSB, og er den offisielle listen over grunnkretser.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- grunnkretsnavn</td>
      <td>offisielt navn fra grunnkretskatalogen til SSB</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kommunenavn</td>
      <td>navn (norsk) på en kommune</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>kommunenummer</td>
      <td>nummerering av kommunen i henhold til Statistisk sentralbyrå sin offisielle liste<br /><br />Merknad: Det presiseres at kommunenummer alltid skal ha 4 siffer, dvs. eventuelt med ledende null.</td>
      <td><a href="#kodeliste-kommunenummer">Kommunenummer</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>matrikkelnummer<wbr />Adresse</td>
      <td>entydig identifisering av matrikkelenhet innen kommune, definert i matrikkelforskrift § 7e<br /><br />Merknad (teknisk): Hentes fra adresse (link til matrikkelenhet fra adresse i matrikkelen)</td>
      <td>Matrikkelnummer<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- kommunenummer</td>
      <td>nummerering av kommuner i henhold til Statistisk sentralbyrå sin offisielle liste<br /><br />Merknad: Det presiseres at kommune alltid skal ha 4 siffer, dvs. eventuelt med ledende null. Kommune benyttes for kopling mot en rekke andre registre som også benytter 4 siffer.</td>
      <td><a href="#kodeliste-kommunenummer">Kommunenummer</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- gardsnummer</td>
      <td>En kommune er delt inn i flere gårder, og alle matrikkelenheter ligger på en gårdsenhet. Gårdsnummer er nummeret på en gårdsenhet i matrikkelen og er unikt innenfor hver kommune. Forkortelsen er gnr</td>
      <td>Integer</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- bruksnummer</td>
      <td>Hver gård er delt opp i et eller flere bruk. Neste ledige bruksnummer innen et gårdsnummer tildeles automatisk. Forkortelsen er bnr</td>
      <td>Integer</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- festenummer</td>
      <td>Fortløpende nummerering av fester under gårdsnummer/bruksnummer. Forkortelsen er fnr</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- seksjonsnummer</td>
      <td>Fortløpende nummerering av seksjoner under gårdsnummer/bruksnummer og eventuelt festenummer.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>postnummerområde</td>
      <td>adressens knytning til postnummerområde, geografisk område med felles postnummer, og en underinndeling av postområde</td>
      <td>Postnummerområde<wbr />Id<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- postnummer</td>
      <td>firesifret kode som identifiserer et postnummerområde<br /><br />Merknad: Det første sifferet angir postsone, de to første sifrene angir postregion, de tre første sifrene angir postområde og alle fire sifrene angir postnummerområde/poststed.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- poststed</td>
      <td>navn på poststed i henhold til Postens egne lister</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>representasjonspunkt</td>
      <td>Representasjonspunkt for adressen. Angir normalt atkomsten til en bygning, bolig eller andre objekter og steder.<br /><br />Merknad:<br />Dersom en adresse kun gjelder en bygning med en adresse, plasseres punktet innenfor bygningens omriss like ved inngang /atkomst.<br />Det samme gjelder dersom det er knyttet flere adresser til flere innganger/atkomster til en bygning. Adressepunktene plasseres like ved de respektive innganger/atkomster innenfor bygningens omriss. For bygg med altangang eller svalgang med atkomst til den enkelte bolig via utvendig atkomsttrapp, plasseres adressepunktet i trapp nærmest terrengnivå<br /><br />For ubebygde eiendommer verifiseres det at punktet er innenfor teigen og ved atkomst.</td>
      <td>Punkt</td>
      <td>1</td>
    </tr>
    <tr>
      <td>sokn</td>
      <td>adressens kobling til sokn, den minste geistlige enheten og bestyres av en sokneprest<br /><br />Merknad:<br />Folket som er medlem i Den norske kirke og bosatt innenfor et sokn betegnes som menighet.</td>
      <td>Sokne<wbr />Id<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- soknenummer</td>
      <td>unik identifikasjon av et sokn i form av 8-sifre<br /><br />Merknad:<br />De to første siffer står for bispedømme, to neste for prosti, to neste for prestegjeld (utgått, men inngår i nummerering) og to siste for sokn.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- organisasjonsnummer</td>
      <td>entydig identifisering av foretak i Brønnøysundregisteret</td>
      <td>Integer</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- soknenavn</td>
      <td>navn på soknet</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tettsted</td>
      <td>adressens tilknytning til tettsted, område hvor det bor minst 200 personer, og avstanden mellom husene normalt ikke overstiger 50 meter (SSB)<br /><br />Merknad:<br />Hussamlinger som naturlig  hører med til tettstedet, tas med inntil en avstand på 400 meter fra tettstedskjernen.</td>
      <td>Tettsted<wbr />Id<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- tettstednummer</td>
      <td>består av en 4-sifret kode<br /><br />Merknad: Det skal benyttes ledende nuller.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- tettstednavn</td>
      <td>navn på tettsted bestemt av SSB</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>uuid<wbr />Adresse</td>
      <td>Objektidentifikator realisert som UUID forvaltet av matrikkelsystemet</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>valgkrets</td>
      <td>adressens knytning til valgkrets, valgkretsene har som formål å være en hensiktsmessig inndeling av kommuner ved valg, bl.a. for at velgerne ikke skal få for stor avstand til valglokalet<br /><br />Merknad: Inndelingen skal ivareta administrative formål, men har også i en viss grad blitt nyttet til å samle inn statistikk for planleggingsformål.</td>
      <td>Valgkrets<wbr />Id<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- valgkretsnummer</td>
      <td>løpenummer innenfor valgkretsens kommune</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- valgkretsnavn</td>
      <td>navn til valgkrets</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>uuid<wbr />Atkomst</td>
      <td>Kobling til atkomst i Matrikkelen (Atkomstens id realisert som UUID i matrikkelsystemet)<br /><br />Merknad:<br />UUID på Atkomst er ikke innført i Matrikkelen, men vil komme</td>
      <td>Character<wbr />String</td>
      <td>0..*</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra SOSI_Objekt-Adresse</th>
    </tr>
    <tr>
      <td>identifikasjon<wbr />Adresse</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<wbr />Adresse<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- adresse<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data-leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>dato for siste endring på objektetdataene<br /><br />Merknad:<br />Oppdateringsdato kan være forskjellig fra Datafangsdato ved at data som er registrert kan bufres en kortere eller lengre periode før disse legges inn i datasystemet (databasen).<br /><br />-Definition-<br />Date and time at which this version of the spatial object was inserted or changed in the spatial data set.</td>
      <td>Date<wbr />Time</td>
      <td>1</td>
    </tr>
    <tr>
      <td>datauttaksdato</td>
      <td>dato for uttak fra en database<br /><br />Merknad:<br />Skiller seg fra Kopidato ved at en ikke skiller på om det er uttak fra en originaldatabase eller en kopidatabase.</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>stedfesting<wbr />Verifisert</td>
      <td>angivelse om stedfestingen (koordinatene) er  kontrollert  og funnet i orden (verifisert)</td>
      <td>Boolean</td>
      <td>1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
Adresse

#### SOSI_Objekt-Adresse (abstrakt)

abstrakt objekt som bærer en rekke egenskaper som er fagområde-uavhengige og kan benyttes for alle objekttyper<br /><br />Merknad:<br />Spesielt i produktspesifikasjonsarbeid vil en velge egenskaper og av grensningslinjer fra denne klassen.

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
      <td>identifikasjon<wbr />Adresse</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<wbr />Adresse<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- adresse<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data-leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>dato for siste endring på objektetdataene<br /><br />Merknad:<br />Oppdateringsdato kan være forskjellig fra Datafangsdato ved at data som er registrert kan bufres en kortere eller lengre periode før disse legges inn i datasystemet (databasen).<br /><br />-Definition-<br />Date and time at which this version of the spatial object was inserted or changed in the spatial data set.</td>
      <td>Date<wbr />Time</td>
      <td>1</td>
    </tr>
    <tr>
      <td>datauttaksdato</td>
      <td>dato for uttak fra en database<br /><br />Merknad:<br />Skiller seg fra Kopidato ved at en ikke skiller på om det er uttak fra en originaldatabase eller en kopidatabase.</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>stedfesting<wbr />Verifisert</td>
      <td>angivelse om stedfestingen (koordinatene) er  kontrollert  og funnet i orden (verifisert)</td>
      <td>Boolean</td>
      <td>1</td>
    </tr>
  </tbody>
</table>

#### Adresse (abstrakt)

Matrikkelforskriften § 2d definerer den offisielle adressen som den fullstendige adressen for en<br />bygning, bygningsendring, bruksenhet, eiendom eller annet objekt som er registrert med adresse i matrikkelen.<br />I den offisielle adressen vil bruksenhetsnummer (for bolig eller annen bruksenhet) inngå når dette er nødvendig for å oppnå unik adresse.<br /><br />Merknad: Adresse realiseres enten som Vegadresse eller Matrikkeladresse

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
      <td>adresse<wbr />Tekst</td>
      <td>Del av offisiell adresse, men uten bruksenhetsnummer for adresser som ligger til bruksenheter/boliger<br /><br />Vegadresse:<br />,<br />ev= hvis fins. Hvis ikke skal formateringstegn utgå foran/bak.<br /><br />Matrikkeladresse:<br />, //-<br />ev= hvis fins. Hvis ikke skal formateringstegn utgå foran/bak.<br /><br />Eksempel:<br />"Storgata 2B" eller "123/4-2"<br />Der det i tillegg er adressetilleggsnavn:<br />"Haugen, Storgata 2B" eller "Midtgard, 123/4-2"<br /><br />Merknad:<br />Adressene er unike innenfor en kommune.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>adresse<wbr />Tekst<wbr />Uten<wbr />Adressetilleggsnavn</td>
      <td>Del av offisiell adresse, men uten bruksenhetsnummer for adresser som ligger til bruksenheter/boliger, - og uten eventuelle adressetilleggsnavn<br /><br />Vegadresse:<br /><br />ev= hvis fins. Hvis ikke skal formateringstegn utgå foran/bak.<br /><br />Matrikkeladresse:<br />//-<br />ev= hvis fins. Hvis ikke skal formateringstegn utgå foran/bak.<br /><br />Eksempel:<br />"Fjellvegen 2B" eller "12/4"<br />"Storgata 3" eller "12/5/3-2"</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>adressetilleggsnavn</td>
      <td>Nedarvet bruksnavn, navn på en institusjon eller bygning eller grend brukt som del av den offisielle adressen<br /><br />Merknad:<br />Eier kan kreve og kommunen kan tildele adressetilleggsnavn til en offisiell adresse etter vilkår i matrikkelforskriften § 54  og § 55. Hvilken regel den er tildelt etter skal registreres i matrikkelen (adressetilleggsnavnkilde)</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>adressetilleggsnavn<wbr />Kilde</td>
      <td>opprinnelsen til adressetilleggsnavnet (§§ 54 og 55 i matrikkelforskriften)</td>
      <td><a href="#kodeliste-adressetilleggsnavnkildekode">Adressetilleggsnavn<wbr />Kilde<wbr />Kode</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>atkomst<wbr />Id</td>
      <td>Kobling til atkomst i Matrikkelen (Atkomstens lokalId i matrikkelsystemet)</td>
      <td>Character<wbr />String</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>bruksenhetsnummer<wbr />Tekst</td>
      <td>Del av offisiell adresse (bruksenhetsnummer) til en bruksenhet, f.eks en leilighet i flerboligbygg.<br /><br />Merknad:<br />Bokstaven og de to første tallene angir hvilken etasje leiligheten ligger i, og de to siste angir leilighetens nummer i etasjen, regnet fra venstre mot høyre.<br /><br />Eksempel: "H0102", "K0101"</td>
      <td>Character<wbr />String</td>
      <td>0..*</td>
    </tr>
    <tr>
      <td>grunnkrets</td>
      <td>adressens knytning til grunnkrets. Grunnkrets er den minste geografiske enhet det blir beregnet statistikk på<br /><br />Merknad:<br />En kommune er delt inn i flere grunnkretser.</td>
      <td>Grunnkrets<wbr />Id<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- grunnkretsnummer</td>
      <td>består av 8 siffer, hvor de fire første er kommunenummer, de to neste er delområdenummer og de to siste angir grunnkrets<br /><br />Merknad:<br />Det skal benyttes ledende nuller.<br /><br />Grunnkretskatalogen utgis og ajourføres av SSB, og er den offisielle listen over grunnkretser.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- grunnkretsnavn</td>
      <td>offisielt navn fra grunnkretskatalogen til SSB</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kommunenavn</td>
      <td>navn (norsk) på en kommune</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>kommunenummer</td>
      <td>nummerering av kommunen i henhold til Statistisk sentralbyrå sin offisielle liste<br /><br />Merknad: Det presiseres at kommunenummer alltid skal ha 4 siffer, dvs. eventuelt med ledende null.</td>
      <td><a href="#kodeliste-kommunenummer">Kommunenummer</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>matrikkelnummer<wbr />Adresse</td>
      <td>entydig identifisering av matrikkelenhet innen kommune, definert i matrikkelforskrift § 7e<br /><br />Merknad (teknisk): Hentes fra adresse (link til matrikkelenhet fra adresse i matrikkelen)</td>
      <td>Matrikkelnummer<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- kommunenummer</td>
      <td>nummerering av kommuner i henhold til Statistisk sentralbyrå sin offisielle liste<br /><br />Merknad: Det presiseres at kommune alltid skal ha 4 siffer, dvs. eventuelt med ledende null. Kommune benyttes for kopling mot en rekke andre registre som også benytter 4 siffer.</td>
      <td><a href="#kodeliste-kommunenummer">Kommunenummer</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- gardsnummer</td>
      <td>En kommune er delt inn i flere gårder, og alle matrikkelenheter ligger på en gårdsenhet. Gårdsnummer er nummeret på en gårdsenhet i matrikkelen og er unikt innenfor hver kommune. Forkortelsen er gnr</td>
      <td>Integer</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- bruksnummer</td>
      <td>Hver gård er delt opp i et eller flere bruk. Neste ledige bruksnummer innen et gårdsnummer tildeles automatisk. Forkortelsen er bnr</td>
      <td>Integer</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- festenummer</td>
      <td>Fortløpende nummerering av fester under gårdsnummer/bruksnummer. Forkortelsen er fnr</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- seksjonsnummer</td>
      <td>Fortløpende nummerering av seksjoner under gårdsnummer/bruksnummer og eventuelt festenummer.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>postnummerområde</td>
      <td>adressens knytning til postnummerområde, geografisk område med felles postnummer, og en underinndeling av postområde</td>
      <td>Postnummerområde<wbr />Id<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- postnummer</td>
      <td>firesifret kode som identifiserer et postnummerområde<br /><br />Merknad: Det første sifferet angir postsone, de to første sifrene angir postregion, de tre første sifrene angir postområde og alle fire sifrene angir postnummerområde/poststed.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- poststed</td>
      <td>navn på poststed i henhold til Postens egne lister</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>representasjonspunkt</td>
      <td>Representasjonspunkt for adressen. Angir normalt atkomsten til en bygning, bolig eller andre objekter og steder.<br /><br />Merknad:<br />Dersom en adresse kun gjelder en bygning med en adresse, plasseres punktet innenfor bygningens omriss like ved inngang /atkomst.<br />Det samme gjelder dersom det er knyttet flere adresser til flere innganger/atkomster til en bygning. Adressepunktene plasseres like ved de respektive innganger/atkomster innenfor bygningens omriss. For bygg med altangang eller svalgang med atkomst til den enkelte bolig via utvendig atkomsttrapp, plasseres adressepunktet i trapp nærmest terrengnivå<br /><br />For ubebygde eiendommer verifiseres det at punktet er innenfor teigen og ved atkomst.</td>
      <td>Punkt</td>
      <td>1</td>
    </tr>
    <tr>
      <td>sokn</td>
      <td>adressens kobling til sokn, den minste geistlige enheten og bestyres av en sokneprest<br /><br />Merknad:<br />Folket som er medlem i Den norske kirke og bosatt innenfor et sokn betegnes som menighet.</td>
      <td>Sokne<wbr />Id<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- soknenummer</td>
      <td>unik identifikasjon av et sokn i form av 8-sifre<br /><br />Merknad:<br />De to første siffer står for bispedømme, to neste for prosti, to neste for prestegjeld (utgått, men inngår i nummerering) og to siste for sokn.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- organisasjonsnummer</td>
      <td>entydig identifisering av foretak i Brønnøysundregisteret</td>
      <td>Integer</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- soknenavn</td>
      <td>navn på soknet</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tettsted</td>
      <td>adressens tilknytning til tettsted, område hvor det bor minst 200 personer, og avstanden mellom husene normalt ikke overstiger 50 meter (SSB)<br /><br />Merknad:<br />Hussamlinger som naturlig  hører med til tettstedet, tas med inntil en avstand på 400 meter fra tettstedskjernen.</td>
      <td>Tettsted<wbr />Id<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- tettstednummer</td>
      <td>består av en 4-sifret kode<br /><br />Merknad: Det skal benyttes ledende nuller.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- tettstednavn</td>
      <td>navn på tettsted bestemt av SSB</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>uuid<wbr />Adresse</td>
      <td>Objektidentifikator realisert som UUID forvaltet av matrikkelsystemet</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>valgkrets</td>
      <td>adressens knytning til valgkrets, valgkretsene har som formål å være en hensiktsmessig inndeling av kommuner ved valg, bl.a. for at velgerne ikke skal få for stor avstand til valglokalet<br /><br />Merknad: Inndelingen skal ivareta administrative formål, men har også i en viss grad blitt nyttet til å samle inn statistikk for planleggingsformål.</td>
      <td>Valgkrets<wbr />Id<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- valgkretsnummer</td>
      <td>løpenummer innenfor valgkretsens kommune</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- valgkretsnavn</td>
      <td>navn til valgkrets</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>uuid<wbr />Atkomst</td>
      <td>Kobling til atkomst i Matrikkelen (Atkomstens id realisert som UUID i matrikkelsystemet)<br /><br />Merknad:<br />UUID på Atkomst er ikke innført i Matrikkelen, men vil komme</td>
      <td>Character<wbr />String</td>
      <td>0..*</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra SOSI_Objekt-Adresse</th>
    </tr>
    <tr>
      <td>identifikasjon<wbr />Adresse</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<wbr />Adresse<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- adresse<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data-leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>dato for siste endring på objektetdataene<br /><br />Merknad:<br />Oppdateringsdato kan være forskjellig fra Datafangsdato ved at data som er registrert kan bufres en kortere eller lengre periode før disse legges inn i datasystemet (databasen).<br /><br />-Definition-<br />Date and time at which this version of the spatial object was inserted or changed in the spatial data set.</td>
      <td>Date<wbr />Time</td>
      <td>1</td>
    </tr>
    <tr>
      <td>datauttaksdato</td>
      <td>dato for uttak fra en database<br /><br />Merknad:<br />Skiller seg fra Kopidato ved at en ikke skiller på om det er uttak fra en originaldatabase eller en kopidatabase.</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>stedfesting<wbr />Verifisert</td>
      <td>angivelse om stedfestingen (koordinatene) er  kontrollert  og funnet i orden (verifisert)</td>
      <td>Boolean</td>
      <td>1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
SOSI_Objekt-Adresse

**Assosiasjoner**
Atkomst – rolle: atkomstpunkt – kardinalitet: 0..*

### Kodelister

#### <a id="kodeliste-typeatkomst"></a>«CodeList» TypeAtkomst

**Definisjon:** ulike atkomster i forhold til årstid (f.eks ikke vinterbrøytede veger). Senere kan en tenke seg å utvide med atkomst vareleveranse osv

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>atkomst</td>
      <td>generell atkomst, uavhengig av årstid</td>
      <td></td>
    </tr>
    <tr>
      <td>atkomstSommer</td>
      <td>atkomst sommerstid. Kan være en annen enn atkomst vinterstid pga ikke brøytede veger, båt-trafikk eller annet</td>
      <td></td>
    </tr>
    <tr>
      <td>atkomstVinter</td>
      <td>atkomst vinterstid. Kan være en annen enn atkomst sommersstid pga ikke brøytede veger, båt-trafikk eller annet</td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-adressetilleggsnavnkildekode"></a>«CodeList» AdressetilleggsnavnKildeKode

**Definisjon:** Kodeliste over opphav til adressetilleggsnavn, som også er årsaken til at de er registrert i matrikkelen.

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>krevdAvEier</td>
      <td>&lt;font color="#333333"&gt;Når adressen gjelder et gårdsbruk, kan den som har grunnbokshjemmel til eiendommen som eier, kreve at den offisielle adressen også skal omfatte gårdens bruksnavn, dersom navnet faller språklig og geografisk sammen med et nedarvet stedsnavn, jf. lov 18. mai 1990 nr. 11 om stadnamn (&lt;/font&gt;matrikkelforskriftens § 54 1. ledd)</td>
      <td></td>
    </tr>
    <tr>
      <td>anmodetAvHjemmelshaver</td>
      <td>&lt;font color="#333333"&gt;Når adressen gjelder en særlig kjent institusjon eller bygning og allmenne hensyn taler for det, kan kommunen på anmodning fra registrert eier fastsette at den offisielle adressen også skal omfatte et navn på institusjonen eller bygningen (&lt;/font&gt;matrikkelforskriftens § 54 2. ledd)</td>
      <td></td>
    </tr>
    <tr>
      <td>matrikkeladressenavn</td>
      <td>&lt;font color="#333333"&gt;Adresser i område med matrikkeladresser som ikke har tildelt et adressetilleggsnavn etter reglene i § 54, kan tilordnes et matrikkeladressenavn etter &lt;/font&gt;matrikkelforskriftens § 55 3. ledd. Hvis det tildeles adressetilleggsnavn etter § 54 strykes matrikkeladressenavnet</td>
      <td></td>
    </tr>
    <tr>
      <td>ikkeOppgitt</td>
      <td>"Ikke oppgitt" brukes på adresser uten adressetilleggsnavn.</td>
      <td></td>
    </tr>
    <tr>
      <td>tildeltAvKommunen</td>
      <td>&lt;font color="#333333"&gt;Kommunen kan tildele adresser innenfor mindre grender, bolig- eller hyttefelt eller andre avgrensede områder et felles adressetilleggsnavn (&lt;/font&gt;Matrikkelforskriftens § 54 3. ledd, men tildeling etter 1. eller 2. ledd går foran 3. ledd)</td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-kommunenummer"></a>«CodeList» Kommunenummer

**Definisjon:** nummerering av kommuner i henhold til Statistisk sentralbyrå sin offisielle liste samt et utvalg av utgåtte numre
Merknad: Det presiseres at kommune alltid skal ha 4 sifre, dvs. eventuelt med ledende null. Kommune benyttes for kopling mot en rekke andre registre som også benytter 4 sifre.

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>false</td>
    </tr>
    <tr>
      <th scope="row">codeList</th>
      <td><a href="http://skjema.geonorge.no/SOSI/kodeliste/AdmEnheter/2020/Kommunenummer">http://skjema.geonorge.no/SOSI/kodeliste/AdmEnheter/2020/Kommunenummer</a></td>
    </tr>
  </tbody>
</table>

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td></td>
      <td>Halden (Utgått 2020-01-01)</td>
      <td>0101</td>
    </tr>
    <tr>
      <td></td>
      <td>Sarpsborg (Utgått)</td>
      <td>0102</td>
    </tr>
    <tr>
      <td></td>
      <td>Fredrikstad (Utgått)</td>
      <td>0103</td>
    </tr>
    <tr>
      <td></td>
      <td>Moss (Utgått 2020-01-01)</td>
      <td>0104</td>
    </tr>
    <tr>
      <td></td>
      <td>Sarpsborg (Utgått 2020-01-01)</td>
      <td>0105</td>
    </tr>
    <tr>
      <td></td>
      <td>Fredrikstad (Utgått 2020-01-01)</td>
      <td>0106</td>
    </tr>
    <tr>
      <td></td>
      <td>Hvaler (Utgått 2020-01-01)</td>
      <td>0111</td>
    </tr>
    <tr>
      <td></td>
      <td>Borge (Utgått)</td>
      <td>0113</td>
    </tr>
    <tr>
      <td></td>
      <td>Varteig (Utgått)</td>
      <td>0114</td>
    </tr>
    <tr>
      <td></td>
      <td>Skjeberg (Utgått)</td>
      <td>0115</td>
    </tr>
    <tr>
      <td></td>
      <td>Aremark (Utgått 2020-01-01)</td>
      <td>0118</td>
    </tr>
    <tr>
      <td></td>
      <td>Marker (Utgått 2020-01-01)</td>
      <td>0119</td>
    </tr>
    <tr>
      <td></td>
      <td>Rømskog (Utgått 2020-01-01)</td>
      <td>0121</td>
    </tr>
    <tr>
      <td></td>
      <td>Trøgstad (Utgått 2020-01-01)</td>
      <td>0122</td>
    </tr>
    <tr>
      <td></td>
      <td>Spydeberg (Utgått 2020-01-01)</td>
      <td>0123</td>
    </tr>
    <tr>
      <td></td>
      <td>Askim (Utgått 2020-01-01)</td>
      <td>0124</td>
    </tr>
    <tr>
      <td></td>
      <td>Eidsberg (Utgått 2020-01-01)</td>
      <td>0125</td>
    </tr>
    <tr>
      <td></td>
      <td>Skiptvet (Utgått 2020-01-01)</td>
      <td>0127</td>
    </tr>
    <tr>
      <td></td>
      <td>Rakkestad (Utgått 2020-01-01)</td>
      <td>0128</td>
    </tr>
    <tr>
      <td></td>
      <td>Tune (Utgått)</td>
      <td>0130</td>
    </tr>
    <tr>
      <td></td>
      <td>Rolvsøy (Utgått)</td>
      <td>0131</td>
    </tr>
    <tr>
      <td></td>
      <td>Kråkerøy (Utgått)</td>
      <td>0133</td>
    </tr>
    <tr>
      <td></td>
      <td>Onsøy (Utgått)</td>
      <td>0134</td>
    </tr>
    <tr>
      <td></td>
      <td>Råde (Utgått 2020-01-01)</td>
      <td>0135</td>
    </tr>
    <tr>
      <td></td>
      <td>Rygge (Utgått 2020-01-01)</td>
      <td>0136</td>
    </tr>
    <tr>
      <td></td>
      <td>Våler i Østfold (Utgått 2020-01-01)</td>
      <td>0137</td>
    </tr>
    <tr>
      <td></td>
      <td>Hobøl (Utgått 2020-01-01)</td>
      <td>0138</td>
    </tr>
    <tr>
      <td></td>
      <td>Vestby (Utgått 2020-01-01)</td>
      <td>0211</td>
    </tr>
    <tr>
      <td></td>
      <td>Ski (Utgått 2020-01-01)</td>
      <td>0213</td>
    </tr>
    <tr>
      <td></td>
      <td>Ås (Utgått 2020-01-01)</td>
      <td>0214</td>
    </tr>
    <tr>
      <td></td>
      <td>Frogn (Utgått 2020-01-01)</td>
      <td>0215</td>
    </tr>
    <tr>
      <td></td>
      <td>Nesodden (Utgått 2020-01-01)</td>
      <td>0216</td>
    </tr>
    <tr>
      <td></td>
      <td>Oppegård (Utgått 2020-01-01)</td>
      <td>0217</td>
    </tr>
    <tr>
      <td></td>
      <td>Bærum (Utgått 2020-01-01)</td>
      <td>0219</td>
    </tr>
    <tr>
      <td></td>
      <td>Asker (Utgått 2020-01-01)</td>
      <td>0220</td>
    </tr>
    <tr>
      <td></td>
      <td>Aurskog-Høland (Utgått 2020-01-01)</td>
      <td>0221</td>
    </tr>
    <tr>
      <td></td>
      <td>Sørum (Utgått 2020-01-01)</td>
      <td>0226</td>
    </tr>
    <tr>
      <td></td>
      <td>Fet (Utgått 2020-01-01)</td>
      <td>0227</td>
    </tr>
    <tr>
      <td></td>
      <td>Rælingen (Utgått 2020-01-01)</td>
      <td>0228</td>
    </tr>
    <tr>
      <td></td>
      <td>Enebakk (Utgått 2020-01-01)</td>
      <td>0229</td>
    </tr>
    <tr>
      <td></td>
      <td>Lørenskog (Utgått 2020-01-01)</td>
      <td>0230</td>
    </tr>
    <tr>
      <td></td>
      <td>Skedsmo (Utgått 2020-01-01)</td>
      <td>0231</td>
    </tr>
    <tr>
      <td></td>
      <td>Nittedal (Utgått 2020-01-01)</td>
      <td>0233</td>
    </tr>
    <tr>
      <td></td>
      <td>Gjerdrum (Utgått 2020-01-01)</td>
      <td>0234</td>
    </tr>
    <tr>
      <td></td>
      <td>Ullensaker (Utgått 2020-01-01)</td>
      <td>0235</td>
    </tr>
    <tr>
      <td></td>
      <td>Nes i Akershus (Utgått 2020-01-01)</td>
      <td>0236</td>
    </tr>
    <tr>
      <td></td>
      <td>Eidsvoll (Utgått 2020-01-01)</td>
      <td>0237</td>
    </tr>
    <tr>
      <td></td>
      <td>Nannestad (Utgått 2020-01-01)</td>
      <td>0238</td>
    </tr>
    <tr>
      <td></td>
      <td>Hurdal (Utgått 2020-01-01)</td>
      <td>0239</td>
    </tr>
    <tr>
      <td></td>
      <td>Oslo</td>
      <td>0301</td>
    </tr>
    <tr>
      <td></td>
      <td>Hamar (Utgått)</td>
      <td>0401</td>
    </tr>
    <tr>
      <td></td>
      <td>Kongsvinger (Utgått 2020-01-01)</td>
      <td>0402</td>
    </tr>
    <tr>
      <td></td>
      <td>Hamar (Utgått 2020-01-01)</td>
      <td>0403</td>
    </tr>
    <tr>
      <td></td>
      <td>Ringsaker (Utgått 2020-01-01)</td>
      <td>0412</td>
    </tr>
    <tr>
      <td></td>
      <td>Vang (Utgått)</td>
      <td>0414</td>
    </tr>
    <tr>
      <td></td>
      <td>Løten (Utgått 2020-01-01)</td>
      <td>0415</td>
    </tr>
    <tr>
      <td></td>
      <td>Stange (Utgått 2020-01-01)</td>
      <td>0417</td>
    </tr>
    <tr>
      <td></td>
      <td>Nord-Odal (Utgått 2020-01-01)</td>
      <td>0418</td>
    </tr>
    <tr>
      <td></td>
      <td>Sør-Odal (Utgått 2020-01-01)</td>
      <td>0419</td>
    </tr>
    <tr>
      <td></td>
      <td>Eidskog (Utgått 2020-01-01)</td>
      <td>0420</td>
    </tr>
    <tr>
      <td></td>
      <td>Grue (Utgått 2020-01-01)</td>
      <td>0423</td>
    </tr>
    <tr>
      <td></td>
      <td>Åsnes (Utgått 2020-01-01)</td>
      <td>0425</td>
    </tr>
    <tr>
      <td></td>
      <td>Våler i Hedmark (Utgått 2020-01-01)</td>
      <td>0426</td>
    </tr>
    <tr>
      <td></td>
      <td>Elverum (Utgått 2020-01-01)</td>
      <td>0427</td>
    </tr>
    <tr>
      <td></td>
      <td>Trysil (Utgått 2020-01-01)</td>
      <td>0428</td>
    </tr>
    <tr>
      <td></td>
      <td>Åmot (Utgått 2020-01-01)</td>
      <td>0429</td>
    </tr>
    <tr>
      <td></td>
      <td>Stor-Elvdal (Utgått 2020-01-01)</td>
      <td>0430</td>
    </tr>
    <tr>
      <td></td>
      <td>Rendalen (Utgått 2020-01-01)</td>
      <td>0432</td>
    </tr>
    <tr>
      <td></td>
      <td>Engerdal (Utgått 2020-01-01)</td>
      <td>0434</td>
    </tr>
    <tr>
      <td></td>
      <td>Tolga (Utgått 2020-01-01)</td>
      <td>0436</td>
    </tr>
    <tr>
      <td></td>
      <td>Tynset (Utgått 2020-01-01)</td>
      <td>0437</td>
    </tr>
    <tr>
      <td></td>
      <td>Alvdal (Utgått 2020-01-01)</td>
      <td>0438</td>
    </tr>
    <tr>
      <td></td>
      <td>Folldal (Utgått 2020-01-01)</td>
      <td>0439</td>
    </tr>
    <tr>
      <td></td>
      <td>Os i Hedmark (Utgått 2020-01-01)</td>
      <td>0441</td>
    </tr>
    <tr>
      <td></td>
      <td>Lillehammer (Utgått 2020-01-01)</td>
      <td>0501</td>
    </tr>
    <tr>
      <td></td>
      <td>Gjøvik (Utgått 2020-01-01)</td>
      <td>0502</td>
    </tr>
    <tr>
      <td></td>
      <td>Dovre (Utgått 2020-01-01)</td>
      <td>0511</td>
    </tr>
    <tr>
      <td></td>
      <td>Lesja (Utgått 2020-01-01)</td>
      <td>0512</td>
    </tr>
    <tr>
      <td></td>
      <td>Skjåk (Utgått 2020-01-01)</td>
      <td>0513</td>
    </tr>
    <tr>
      <td></td>
      <td>Lom (Utgått 2020-01-01)</td>
      <td>0514</td>
    </tr>
    <tr>
      <td></td>
      <td>Vågå (Utgått 2020-01-01)</td>
      <td>0515</td>
    </tr>
    <tr>
      <td></td>
      <td>Nord-Fron (Utgått 2020-01-01)</td>
      <td>0516</td>
    </tr>
    <tr>
      <td></td>
      <td>Sel (Utgått 2020-01-01)</td>
      <td>0517</td>
    </tr>
    <tr>
      <td></td>
      <td>Sør-Fron (Utgått 2020-01-01)</td>
      <td>0519</td>
    </tr>
    <tr>
      <td></td>
      <td>Ringebu (Utgått 2020-01-01)</td>
      <td>0520</td>
    </tr>
    <tr>
      <td></td>
      <td>Øyer (Utgått 2020-01-01)</td>
      <td>0521</td>
    </tr>
    <tr>
      <td></td>
      <td>Gausdal (Utgått 2020-01-01)</td>
      <td>0522</td>
    </tr>
    <tr>
      <td></td>
      <td>Østre Toten (Utgått 2020-01-01)</td>
      <td>0528</td>
    </tr>
    <tr>
      <td></td>
      <td>Vestre Toten (Utgått 2020-01-01)</td>
      <td>0529</td>
    </tr>
    <tr>
      <td></td>
      <td>Jevnaker (Utgått 2020-01-01)</td>
      <td>0532</td>
    </tr>
    <tr>
      <td></td>
      <td>Lunner (Utgått 2020-01-01)</td>
      <td>0533</td>
    </tr>
    <tr>
      <td></td>
      <td>Gran (Utgått 2020-01-01)</td>
      <td>0534</td>
    </tr>
    <tr>
      <td></td>
      <td>Søndre Land (Utgått 2020-01-01)</td>
      <td>0536</td>
    </tr>
    <tr>
      <td></td>
      <td>Nordre Land (Utgått 2020-01-01)</td>
      <td>0538</td>
    </tr>
    <tr>
      <td></td>
      <td>Sør-Aurdal (Utgått 2020-01-01)</td>
      <td>0540</td>
    </tr>
    <tr>
      <td></td>
      <td>Etnedal (Utgått 2020-01-01)</td>
      <td>0541</td>
    </tr>
    <tr>
      <td></td>
      <td>Nord-Aurdal (Utgått 2020-01-01)</td>
      <td>0542</td>
    </tr>
    <tr>
      <td></td>
      <td>Vestre Slidre (Utgått 2020-01-01)</td>
      <td>0543</td>
    </tr>
    <tr>
      <td></td>
      <td>Øystre Slidre (Utgått 2020-01-01)</td>
      <td>0544</td>
    </tr>
    <tr>
      <td></td>
      <td>Vang (Utgått 2020-01-01)</td>
      <td>0545</td>
    </tr>
    <tr>
      <td></td>
      <td>Drammen (Utgått 2020-01-01)</td>
      <td>0602</td>
    </tr>
    <tr>
      <td></td>
      <td>Kongsberg (Utgått 2020-01-01)</td>
      <td>0604</td>
    </tr>
    <tr>
      <td></td>
      <td>Ringerike (Utgått 2020-01-01)</td>
      <td>0605</td>
    </tr>
    <tr>
      <td></td>
      <td>Hole (Utgått 2020-01-01)</td>
      <td>0612</td>
    </tr>
    <tr>
      <td></td>
      <td>Flå (Utgått 2020-01-01)</td>
      <td>0615</td>
    </tr>
    <tr>
      <td></td>
      <td>Nes i Buskerud (Utgått 2020-01-01)</td>
      <td>0616</td>
    </tr>
    <tr>
      <td></td>
      <td>Gol (Utgått 2020-01-01)</td>
      <td>0617</td>
    </tr>
    <tr>
      <td></td>
      <td>Hemsedal (Utgått 2020-01-01)</td>
      <td>0618</td>
    </tr>
    <tr>
      <td></td>
      <td>Ål (Utgått 2020-01-01)</td>
      <td>0619</td>
    </tr>
    <tr>
      <td></td>
      <td>Hol (Utgått 2020-01-01)</td>
      <td>0620</td>
    </tr>
    <tr>
      <td></td>
      <td>Sigdal (Utgått 2020-01-01)</td>
      <td>0621</td>
    </tr>
    <tr>
      <td></td>
      <td>Krødsherad (Utgått 2020-01-01)</td>
      <td>0622</td>
    </tr>
    <tr>
      <td></td>
      <td>Modum (Utgått 2020-01-01)</td>
      <td>0623</td>
    </tr>
    <tr>
      <td></td>
      <td>Øvre Eiker (Utgått 2020-01-01)</td>
      <td>0624</td>
    </tr>
    <tr>
      <td></td>
      <td>Nedre Eiker (Utgått 2020-01-01)</td>
      <td>0625</td>
    </tr>
    <tr>
      <td></td>
      <td>Lier (Utgått 2020-01-01)</td>
      <td>0626</td>
    </tr>
    <tr>
      <td></td>
      <td>Røyken (Utgått 2020-01-01)</td>
      <td>0627</td>
    </tr>
    <tr>
      <td></td>
      <td>Hurum (Utgått 2020-01-01)</td>
      <td>0628</td>
    </tr>
    <tr>
      <td></td>
      <td>Flesberg (Utgått 2020-01-01)</td>
      <td>0631</td>
    </tr>
    <tr>
      <td></td>
      <td>Rollag (Utgått 2020-01-01)</td>
      <td>0632</td>
    </tr>
    <tr>
      <td></td>
      <td>Nore og Uvdal (Utgått 2020-01-01)</td>
      <td>0633</td>
    </tr>
    <tr>
      <td></td>
      <td>Horten (Utgått 2020-01-01)</td>
      <td>0701</td>
    </tr>
    <tr>
      <td></td>
      <td>Holmestrand (Utgått)</td>
      <td>0702</td>
    </tr>
    <tr>
      <td></td>
      <td>Horten (Utgått)</td>
      <td>0703</td>
    </tr>
    <tr>
      <td></td>
      <td>Tønsberg (Utgått 2020-01-01)</td>
      <td>0704</td>
    </tr>
    <tr>
      <td></td>
      <td>Tønsberg (Utgått)</td>
      <td>0705</td>
    </tr>
    <tr>
      <td></td>
      <td>Sandefjord (Utgått)</td>
      <td>0706</td>
    </tr>
    <tr>
      <td></td>
      <td>Larvik (Utgått)</td>
      <td>0707</td>
    </tr>
    <tr>
      <td></td>
      <td>Stavern (Utgått)</td>
      <td>0708</td>
    </tr>
    <tr>
      <td></td>
      <td>Larvik (Utgått)</td>
      <td>0709</td>
    </tr>
    <tr>
      <td></td>
      <td>Sandefjord (Utgått 2020-01-01)</td>
      <td>0710</td>
    </tr>
    <tr>
      <td></td>
      <td>Svelvik (Utgått 2020-01-01)</td>
      <td>0711</td>
    </tr>
    <tr>
      <td></td>
      <td>Larvik (Utgått 2020-01-01)</td>
      <td>0712</td>
    </tr>
    <tr>
      <td></td>
      <td>Sande i Vestfold (Utgått 2020-01-01)</td>
      <td>0713</td>
    </tr>
    <tr>
      <td></td>
      <td>Hof (Utgått)</td>
      <td>0714</td>
    </tr>
    <tr>
      <td></td>
      <td>Holmestrand (Utgått 2020-01-01)</td>
      <td>0715</td>
    </tr>
    <tr>
      <td></td>
      <td>Re (Utgått 2020-01-01)</td>
      <td>0716</td>
    </tr>
    <tr>
      <td></td>
      <td>Borre (Utgått)</td>
      <td>0717</td>
    </tr>
    <tr>
      <td></td>
      <td>Ramnes (Utgått)</td>
      <td>0718</td>
    </tr>
    <tr>
      <td></td>
      <td>Andebu (Utgått)</td>
      <td>0719</td>
    </tr>
    <tr>
      <td></td>
      <td>Stokke (Utgått)</td>
      <td>0720</td>
    </tr>
    <tr>
      <td></td>
      <td>Sem (Utgått)</td>
      <td>0721</td>
    </tr>
    <tr>
      <td></td>
      <td>Nøtterøy (Utgått)</td>
      <td>0722</td>
    </tr>
    <tr>
      <td></td>
      <td>Tjøme (Utgått)</td>
      <td>0723</td>
    </tr>
    <tr>
      <td></td>
      <td>Tjølling (Utgått)</td>
      <td>0725</td>
    </tr>
    <tr>
      <td></td>
      <td>Brunlanes (Utgått)</td>
      <td>0726</td>
    </tr>
    <tr>
      <td></td>
      <td>Hedrum (Utgått)</td>
      <td>0727</td>
    </tr>
    <tr>
      <td></td>
      <td>Lardal (Utgått)</td>
      <td>0728</td>
    </tr>
    <tr>
      <td></td>
      <td>Færder (Utgått 2020-01-01)</td>
      <td>0729</td>
    </tr>
    <tr>
      <td></td>
      <td>Porsgrunn (Utgått 2020-01-01)</td>
      <td>0805</td>
    </tr>
    <tr>
      <td></td>
      <td>Skien (Utgått 2020-01-01)</td>
      <td>0806</td>
    </tr>
    <tr>
      <td></td>
      <td>Notodden (Utgått 2020-01-01)</td>
      <td>0807</td>
    </tr>
    <tr>
      <td></td>
      <td>Siljan (Utgått 2020-01-01)</td>
      <td>0811</td>
    </tr>
    <tr>
      <td></td>
      <td>Bamble (Utgått 2020-01-01)</td>
      <td>0814</td>
    </tr>
    <tr>
      <td></td>
      <td>Kragerø (Utgått 2020-01-01)</td>
      <td>0815</td>
    </tr>
    <tr>
      <td></td>
      <td>Drangedal (Utgått 2020-01-01)</td>
      <td>0817</td>
    </tr>
    <tr>
      <td></td>
      <td>Nome (Utgått 2020-01-01)</td>
      <td>0819</td>
    </tr>
    <tr>
      <td></td>
      <td>Bø i Telemark (Utgått 2020-01-01)</td>
      <td>0821</td>
    </tr>
    <tr>
      <td></td>
      <td>Sauherad (Utgått 2020-01-01)</td>
      <td>0822</td>
    </tr>
    <tr>
      <td></td>
      <td>Tinn (Utgått 2020-01-01)</td>
      <td>0826</td>
    </tr>
    <tr>
      <td></td>
      <td>Hjartdal (Utgått 2020-01-01)</td>
      <td>0827</td>
    </tr>
    <tr>
      <td></td>
      <td>Seljord (Utgått 2020-01-01)</td>
      <td>0828</td>
    </tr>
    <tr>
      <td></td>
      <td>Kviteseid (Utgått 2020-01-01)</td>
      <td>0829</td>
    </tr>
    <tr>
      <td></td>
      <td>Nissedal (Utgått 2020-01-01)</td>
      <td>0830</td>
    </tr>
    <tr>
      <td></td>
      <td>Fyresdal (Utgått 2020-01-01)</td>
      <td>0831</td>
    </tr>
    <tr>
      <td></td>
      <td>Tokke (Utgått 2020-01-01)</td>
      <td>0833</td>
    </tr>
    <tr>
      <td></td>
      <td>Vinje (Utgått 2020-01-01)</td>
      <td>0834</td>
    </tr>
    <tr>
      <td></td>
      <td>Risør (Utgått 2020-01-01)</td>
      <td>0901</td>
    </tr>
    <tr>
      <td></td>
      <td>Arendal (Utgått)</td>
      <td>0903</td>
    </tr>
    <tr>
      <td></td>
      <td>Grimstad (Utgått 2020-01-01)</td>
      <td>0904</td>
    </tr>
    <tr>
      <td></td>
      <td>Arendal (Utgått 2020-01-01)</td>
      <td>0906</td>
    </tr>
    <tr>
      <td></td>
      <td>Gjerstad (Utgått 2020-01-01)</td>
      <td>0911</td>
    </tr>
    <tr>
      <td></td>
      <td>Vegårshei (Utgått 2020-01-01)</td>
      <td>0912</td>
    </tr>
    <tr>
      <td></td>
      <td>Tvedestrand (Utgått 2020-01-01)</td>
      <td>0914</td>
    </tr>
    <tr>
      <td></td>
      <td>Moland (Utgått)</td>
      <td>0918</td>
    </tr>
    <tr>
      <td></td>
      <td>Froland (Utgått 2020-01-01)</td>
      <td>0919</td>
    </tr>
    <tr>
      <td></td>
      <td>Øyestad (Utgått)</td>
      <td>0920</td>
    </tr>
    <tr>
      <td></td>
      <td>Tromøy (Utgått)</td>
      <td>0921</td>
    </tr>
    <tr>
      <td></td>
      <td>Hisøy (Utgått)</td>
      <td>0922</td>
    </tr>
    <tr>
      <td></td>
      <td>Lillesand (Utgått 2020-01-01)</td>
      <td>0926</td>
    </tr>
    <tr>
      <td></td>
      <td>Birkenes (Utgått 2020-01-01)</td>
      <td>0928</td>
    </tr>
    <tr>
      <td></td>
      <td>Åmli (Utgått 2020-01-01)</td>
      <td>0929</td>
    </tr>
    <tr>
      <td></td>
      <td>Iveland (Utgått 2020-01-01)</td>
      <td>0935</td>
    </tr>
    <tr>
      <td></td>
      <td>Evje og Hornnes (Utgått 2020-01-01)</td>
      <td>0937</td>
    </tr>
    <tr>
      <td></td>
      <td>Bygland (Utgått 2020-01-01)</td>
      <td>0938</td>
    </tr>
    <tr>
      <td></td>
      <td>Valle (Utgått 2020-01-01)</td>
      <td>0940</td>
    </tr>
    <tr>
      <td></td>
      <td>Bykle (Utgått 2020-01-01)</td>
      <td>0941</td>
    </tr>
    <tr>
      <td></td>
      <td>Kristiansand (Utgått 2020-01-01)</td>
      <td>1001</td>
    </tr>
    <tr>
      <td></td>
      <td>Mandal (Utgått 2020-01-01)</td>
      <td>1002</td>
    </tr>
    <tr>
      <td></td>
      <td>Farsund (Utgått 2020-01-01)</td>
      <td>1003</td>
    </tr>
    <tr>
      <td></td>
      <td>Flekkefjord (Utgått 2020-01-01)</td>
      <td>1004</td>
    </tr>
    <tr>
      <td></td>
      <td>Vennesla (Utgått 2020-01-01)</td>
      <td>1014</td>
    </tr>
    <tr>
      <td></td>
      <td>Songdalen (Utgått 2020-01-01)</td>
      <td>1017</td>
    </tr>
    <tr>
      <td></td>
      <td>Søgne (Utgått 2020-01-01)</td>
      <td>1018</td>
    </tr>
    <tr>
      <td></td>
      <td>Marnardal (Utgått 2020-01-01)</td>
      <td>1021</td>
    </tr>
    <tr>
      <td></td>
      <td>Åseral (Utgått 2020-01-01)</td>
      <td>1026</td>
    </tr>
    <tr>
      <td></td>
      <td>Audnedal (Utgått 2020-01-01)</td>
      <td>1027</td>
    </tr>
    <tr>
      <td></td>
      <td>Lindesnes (Utgått 2020-01-01)</td>
      <td>1029</td>
    </tr>
    <tr>
      <td></td>
      <td>Lyngdal (Utgått 2020-01-01)</td>
      <td>1032</td>
    </tr>
    <tr>
      <td></td>
      <td>Hægebostad (Utgått 2020-01-01)</td>
      <td>1034</td>
    </tr>
    <tr>
      <td></td>
      <td>Kvinesdal (Utgått 2020-01-01)</td>
      <td>1037</td>
    </tr>
    <tr>
      <td></td>
      <td>Sirdal (Utgått 2020-01-01)</td>
      <td>1046</td>
    </tr>
    <tr>
      <td></td>
      <td>Eigersund</td>
      <td>1101</td>
    </tr>
    <tr>
      <td></td>
      <td>Sandnes (Utgått 2020-01-01)</td>
      <td>1102</td>
    </tr>
    <tr>
      <td></td>
      <td>Stavanger</td>
      <td>1103</td>
    </tr>
    <tr>
      <td></td>
      <td>Haugesund</td>
      <td>1106</td>
    </tr>
    <tr>
      <td></td>
      <td>Sandnes</td>
      <td>1108</td>
    </tr>
    <tr>
      <td></td>
      <td>Sokndal</td>
      <td>1111</td>
    </tr>
    <tr>
      <td></td>
      <td>Lund</td>
      <td>1112</td>
    </tr>
    <tr>
      <td></td>
      <td>Bjerkreim</td>
      <td>1114</td>
    </tr>
    <tr>
      <td></td>
      <td>Hå</td>
      <td>1119</td>
    </tr>
    <tr>
      <td></td>
      <td>Klepp</td>
      <td>1120</td>
    </tr>
    <tr>
      <td></td>
      <td>Time</td>
      <td>1121</td>
    </tr>
    <tr>
      <td></td>
      <td>Gjesdal</td>
      <td>1122</td>
    </tr>
    <tr>
      <td></td>
      <td>Sola</td>
      <td>1124</td>
    </tr>
    <tr>
      <td></td>
      <td>Randaberg</td>
      <td>1127</td>
    </tr>
    <tr>
      <td></td>
      <td>Forsand (Utgått 2020-01-01)</td>
      <td>1129</td>
    </tr>
    <tr>
      <td></td>
      <td>Strand</td>
      <td>1130</td>
    </tr>
    <tr>
      <td></td>
      <td>Hjelmeland</td>
      <td>1133</td>
    </tr>
    <tr>
      <td></td>
      <td>Suldal</td>
      <td>1134</td>
    </tr>
    <tr>
      <td></td>
      <td>Sauda</td>
      <td>1135</td>
    </tr>
    <tr>
      <td></td>
      <td>Finnøy (Utgått 2020-01-01)</td>
      <td>1141</td>
    </tr>
    <tr>
      <td></td>
      <td>Rennesøy (Utgått 2020-01-01)</td>
      <td>1142</td>
    </tr>
    <tr>
      <td></td>
      <td>Kvitsøy</td>
      <td>1144</td>
    </tr>
    <tr>
      <td></td>
      <td>Bokn</td>
      <td>1145</td>
    </tr>
    <tr>
      <td></td>
      <td>Tysvær</td>
      <td>1146</td>
    </tr>
    <tr>
      <td></td>
      <td>Karmøy</td>
      <td>1149</td>
    </tr>
    <tr>
      <td></td>
      <td>Utsira</td>
      <td>1151</td>
    </tr>
    <tr>
      <td></td>
      <td>Vindafjord (Utgått)</td>
      <td>1154</td>
    </tr>
    <tr>
      <td></td>
      <td>Ølen (Utgått)</td>
      <td>1159</td>
    </tr>
    <tr>
      <td></td>
      <td>Vindafjord</td>
      <td>1160</td>
    </tr>
    <tr>
      <td></td>
      <td>Bergen (Utgått 2020-01-01)</td>
      <td>1201</td>
    </tr>
    <tr>
      <td></td>
      <td>Etne (Utgått 2020-01-01)</td>
      <td>1211</td>
    </tr>
    <tr>
      <td></td>
      <td>Ølen (Utgått)</td>
      <td>1214</td>
    </tr>
    <tr>
      <td></td>
      <td>Sveio (Utgått 2020-01-01)</td>
      <td>1216</td>
    </tr>
    <tr>
      <td></td>
      <td>Bømlo (Utgått 2020-01-01)</td>
      <td>1219</td>
    </tr>
    <tr>
      <td></td>
      <td>Stord (Utgått 2020-01-01)</td>
      <td>1221</td>
    </tr>
    <tr>
      <td></td>
      <td>Fitjar (Utgått 2020-01-01)</td>
      <td>1222</td>
    </tr>
    <tr>
      <td></td>
      <td>Tysnes (Utgått 2020-01-01)</td>
      <td>1223</td>
    </tr>
    <tr>
      <td></td>
      <td>Kvinnherad (Utgått 2020-01-01)</td>
      <td>1224</td>
    </tr>
    <tr>
      <td></td>
      <td>Jondal (Utgått 2020-01-01)</td>
      <td>1227</td>
    </tr>
    <tr>
      <td></td>
      <td>Odda (Utgått 2020-01-01)</td>
      <td>1228</td>
    </tr>
    <tr>
      <td></td>
      <td>Ullensvang (Utgått 2020-01-01)</td>
      <td>1231</td>
    </tr>
    <tr>
      <td></td>
      <td>Eidfjord (Utgått 2020-01-01)</td>
      <td>1232</td>
    </tr>
    <tr>
      <td></td>
      <td>Ulvik (Utgått 2020-01-01)</td>
      <td>1233</td>
    </tr>
    <tr>
      <td></td>
      <td>Granvin (Utgått 2020-01-01)</td>
      <td>1234</td>
    </tr>
    <tr>
      <td></td>
      <td>Voss (Utgått 2020-01-01)</td>
      <td>1235</td>
    </tr>
    <tr>
      <td></td>
      <td>Kvam (Utgått 2020-01-01)</td>
      <td>1238</td>
    </tr>
    <tr>
      <td></td>
      <td>Fusa (Utgått 2020-01-01)</td>
      <td>1241</td>
    </tr>
    <tr>
      <td></td>
      <td>Samnanger (Utgått 2020-01-01)</td>
      <td>1242</td>
    </tr>
    <tr>
      <td></td>
      <td>Os i Hordaland (Utgått 2020-01-01)</td>
      <td>1243</td>
    </tr>
    <tr>
      <td></td>
      <td>Austevoll (Utgått 2020-01-01)</td>
      <td>1244</td>
    </tr>
    <tr>
      <td></td>
      <td>Sund (Utgått 2020-01-01)</td>
      <td>1245</td>
    </tr>
    <tr>
      <td></td>
      <td>Fjell (Utgått 2020-01-01)</td>
      <td>1246</td>
    </tr>
    <tr>
      <td></td>
      <td>Askøy (Utgått 2020-01-01)</td>
      <td>1247</td>
    </tr>
    <tr>
      <td></td>
      <td>Vaksdal (Utgått 2020-01-01)</td>
      <td>1251</td>
    </tr>
    <tr>
      <td></td>
      <td>Modalen (Utgått 2020-01-01)</td>
      <td>1252</td>
    </tr>
    <tr>
      <td></td>
      <td>Osterøy (Utgått 2020-01-01)</td>
      <td>1253</td>
    </tr>
    <tr>
      <td></td>
      <td>Meland (Utgått 2020-01-01)</td>
      <td>1256</td>
    </tr>
    <tr>
      <td></td>
      <td>Øygarden (Utgått 2020-01-01)</td>
      <td>1259</td>
    </tr>
    <tr>
      <td></td>
      <td>Radøy (Utgått 2020-01-01)</td>
      <td>1260</td>
    </tr>
    <tr>
      <td></td>
      <td>Lindås (Utgått 2020-01-01)</td>
      <td>1263</td>
    </tr>
    <tr>
      <td></td>
      <td>Austrheim (Utgått 2020-01-01)</td>
      <td>1264</td>
    </tr>
    <tr>
      <td></td>
      <td>Fedje (Utgått 2020-01-01)</td>
      <td>1265</td>
    </tr>
    <tr>
      <td></td>
      <td>Masfjorden (Utgått 2020-01-01)</td>
      <td>1266</td>
    </tr>
    <tr>
      <td></td>
      <td>Flora (Utgått 2020-01-01)</td>
      <td>1401</td>
    </tr>
    <tr>
      <td></td>
      <td>Gulen (Utgått 2020-01-01)</td>
      <td>1411</td>
    </tr>
    <tr>
      <td></td>
      <td>Solund (Utgått 2020-01-01)</td>
      <td>1412</td>
    </tr>
    <tr>
      <td></td>
      <td>Hyllestad (Utgått 2020-01-01)</td>
      <td>1413</td>
    </tr>
    <tr>
      <td></td>
      <td>Høyanger (Utgått 2020-01-01)</td>
      <td>1416</td>
    </tr>
    <tr>
      <td></td>
      <td>Vik (Utgått 2020-01-01)</td>
      <td>1417</td>
    </tr>
    <tr>
      <td></td>
      <td>Balestrand (Utgått 2020-01-01)</td>
      <td>1418</td>
    </tr>
    <tr>
      <td></td>
      <td>Leikanger (Utgått 2020-01-01)</td>
      <td>1419</td>
    </tr>
    <tr>
      <td></td>
      <td>Sogndal (Utgått 2020-01-01)</td>
      <td>1420</td>
    </tr>
    <tr>
      <td></td>
      <td>Aurland (Utgått 2020-01-01)</td>
      <td>1421</td>
    </tr>
    <tr>
      <td></td>
      <td>Lærdal (Utgått 2020-01-01)</td>
      <td>1422</td>
    </tr>
    <tr>
      <td></td>
      <td>Årdal (Utgått 2020-01-01)</td>
      <td>1424</td>
    </tr>
    <tr>
      <td></td>
      <td>Luster (Utgått 2020-01-01)</td>
      <td>1426</td>
    </tr>
    <tr>
      <td></td>
      <td>Askvoll (Utgått 2020-01-01)</td>
      <td>1428</td>
    </tr>
    <tr>
      <td></td>
      <td>Fjaler (Utgått 2020-01-01)</td>
      <td>1429</td>
    </tr>
    <tr>
      <td></td>
      <td>Gaular (Utgått 2020-01-01)</td>
      <td>1430</td>
    </tr>
    <tr>
      <td></td>
      <td>Jølster (Utgått 2020-01-01)</td>
      <td>1431</td>
    </tr>
    <tr>
      <td></td>
      <td>Førde (Utgått 2020-01-01)</td>
      <td>1432</td>
    </tr>
    <tr>
      <td></td>
      <td>Naustdal (Utgått 2020-01-01)</td>
      <td>1433</td>
    </tr>
    <tr>
      <td></td>
      <td>Bremanger (Utgått 2020-01-01)</td>
      <td>1438</td>
    </tr>
    <tr>
      <td></td>
      <td>Vågsøy (Utgått 2020-01-01)</td>
      <td>1439</td>
    </tr>
    <tr>
      <td></td>
      <td>Selje (Utgått 2020-01-01)</td>
      <td>1441</td>
    </tr>
    <tr>
      <td></td>
      <td>Eid (Utgått 2020-01-01)</td>
      <td>1443</td>
    </tr>
    <tr>
      <td></td>
      <td>Hornindal (Utgått 2020-01-01)</td>
      <td>1444</td>
    </tr>
    <tr>
      <td></td>
      <td>Gloppen (Utgått 2020-01-01)</td>
      <td>1445</td>
    </tr>
    <tr>
      <td></td>
      <td>Stryn (Utgått 2020-01-01)</td>
      <td>1449</td>
    </tr>
    <tr>
      <td></td>
      <td>Molde (Utgått 2020-01-01)</td>
      <td>1502</td>
    </tr>
    <tr>
      <td></td>
      <td>Ålesund (Utgått 2020-01-01)</td>
      <td>1504</td>
    </tr>
    <tr>
      <td></td>
      <td>Kristiansund</td>
      <td>1505</td>
    </tr>
    <tr>
      <td></td>
      <td>Molde</td>
      <td>1506</td>
    </tr>
    <tr>
      <td></td>
      <td>Ålesund</td>
      <td>1507</td>
    </tr>
    <tr>
      <td></td>
      <td>Vanylven</td>
      <td>1511</td>
    </tr>
    <tr>
      <td></td>
      <td>Sande i Møre og Romsdal</td>
      <td>1514</td>
    </tr>
    <tr>
      <td></td>
      <td>Herøy i Møre og Romsdal</td>
      <td>1515</td>
    </tr>
    <tr>
      <td></td>
      <td>Ulstein</td>
      <td>1516</td>
    </tr>
    <tr>
      <td></td>
      <td>Hareid</td>
      <td>1517</td>
    </tr>
    <tr>
      <td></td>
      <td>Volda (Utgått 2020-01-01)</td>
      <td>1519</td>
    </tr>
    <tr>
      <td></td>
      <td>Ørsta</td>
      <td>1520</td>
    </tr>
    <tr>
      <td></td>
      <td>Ørskog (Utgått 2020-01-01)</td>
      <td>1523</td>
    </tr>
    <tr>
      <td></td>
      <td>Norddal (Utgått 2020-01-01)</td>
      <td>1524</td>
    </tr>
    <tr>
      <td></td>
      <td>Stranda</td>
      <td>1525</td>
    </tr>
    <tr>
      <td></td>
      <td>Stordal (Utgått 2020-01-01)</td>
      <td>1526</td>
    </tr>
    <tr>
      <td></td>
      <td>Sykkylven</td>
      <td>1528</td>
    </tr>
    <tr>
      <td></td>
      <td>Skodje (Utgått 2020-01-01)</td>
      <td>1529</td>
    </tr>
    <tr>
      <td></td>
      <td>Sula</td>
      <td>1531</td>
    </tr>
    <tr>
      <td></td>
      <td>Giske</td>
      <td>1532</td>
    </tr>
    <tr>
      <td></td>
      <td>Haram (Utgått 2020-01-01)</td>
      <td>1534</td>
    </tr>
    <tr>
      <td></td>
      <td>Vestnes</td>
      <td>1535</td>
    </tr>
    <tr>
      <td></td>
      <td>Rauma</td>
      <td>1539</td>
    </tr>
    <tr>
      <td></td>
      <td>Nesset (Utgått 2020-01-01)</td>
      <td>1543</td>
    </tr>
    <tr>
      <td></td>
      <td>Midsund (Utgått 2020-01-01)</td>
      <td>1545</td>
    </tr>
    <tr>
      <td></td>
      <td>Sandøy (Utgått 2020-01-01)</td>
      <td>1546</td>
    </tr>
    <tr>
      <td></td>
      <td>Aukra</td>
      <td>1547</td>
    </tr>
    <tr>
      <td></td>
      <td>Fræna (Utgått 2020-01-01)</td>
      <td>1548</td>
    </tr>
    <tr>
      <td></td>
      <td>Eide (Utgått 2020-01-01)</td>
      <td>1551</td>
    </tr>
    <tr>
      <td></td>
      <td>Averøy</td>
      <td>1554</td>
    </tr>
    <tr>
      <td></td>
      <td>Gjemnes</td>
      <td>1557</td>
    </tr>
    <tr>
      <td></td>
      <td>Tingvoll</td>
      <td>1560</td>
    </tr>
    <tr>
      <td></td>
      <td>Sunndal</td>
      <td>1563</td>
    </tr>
    <tr>
      <td></td>
      <td>Surnadal</td>
      <td>1566</td>
    </tr>
    <tr>
      <td></td>
      <td>Rindal (Utgått)</td>
      <td>1567</td>
    </tr>
    <tr>
      <td></td>
      <td>Aure (Utgått)</td>
      <td>1569</td>
    </tr>
    <tr>
      <td></td>
      <td>Halsa (Utgått 2020-01-01)</td>
      <td>1571</td>
    </tr>
    <tr>
      <td></td>
      <td>Tustna (Utgått)</td>
      <td>1572</td>
    </tr>
    <tr>
      <td></td>
      <td>Smøla</td>
      <td>1573</td>
    </tr>
    <tr>
      <td></td>
      <td>Aure</td>
      <td>1576</td>
    </tr>
    <tr>
      <td></td>
      <td>Volda</td>
      <td>1577</td>
    </tr>
    <tr>
      <td></td>
      <td>Fjord</td>
      <td>1578</td>
    </tr>
    <tr>
      <td></td>
      <td>Hustadvika</td>
      <td>1579</td>
    </tr>
    <tr>
      <td></td>
      <td>Trondheim (Utgått)</td>
      <td>1601</td>
    </tr>
    <tr>
      <td></td>
      <td>Hemne (Utgått)</td>
      <td>1612</td>
    </tr>
    <tr>
      <td></td>
      <td>Snillfjord (Utgått)</td>
      <td>1613</td>
    </tr>
    <tr>
      <td></td>
      <td>Hitra (Utgått)</td>
      <td>1617</td>
    </tr>
    <tr>
      <td></td>
      <td>Frøya (Utgått)</td>
      <td>1620</td>
    </tr>
    <tr>
      <td></td>
      <td>Ørland (Utgått)</td>
      <td>1621</td>
    </tr>
    <tr>
      <td></td>
      <td>Agdenes (Utgått)</td>
      <td>1622</td>
    </tr>
    <tr>
      <td></td>
      <td>Rissa (Utgått)</td>
      <td>1624</td>
    </tr>
    <tr>
      <td></td>
      <td>Bjugn (Utgått)</td>
      <td>1627</td>
    </tr>
    <tr>
      <td></td>
      <td>Åfjord (Utgått)</td>
      <td>1630</td>
    </tr>
    <tr>
      <td></td>
      <td>Roan (Utgått)</td>
      <td>1632</td>
    </tr>
    <tr>
      <td></td>
      <td>Osen (Utgått)</td>
      <td>1633</td>
    </tr>
    <tr>
      <td></td>
      <td>Oppdal (Utgått)</td>
      <td>1634</td>
    </tr>
    <tr>
      <td></td>
      <td>Rennebu (Utgått)</td>
      <td>1635</td>
    </tr>
    <tr>
      <td></td>
      <td>Meldal (Utgått)</td>
      <td>1636</td>
    </tr>
    <tr>
      <td></td>
      <td>Orkdal (Utgått)</td>
      <td>1638</td>
    </tr>
    <tr>
      <td></td>
      <td>Røros (Utgått)</td>
      <td>1640</td>
    </tr>
    <tr>
      <td></td>
      <td>Holtålen (Utgått)</td>
      <td>1644</td>
    </tr>
    <tr>
      <td></td>
      <td>Midtre Gauldal (Utgått)</td>
      <td>1648</td>
    </tr>
    <tr>
      <td></td>
      <td>Melhus (Utgått)</td>
      <td>1653</td>
    </tr>
    <tr>
      <td></td>
      <td>Skaun (Utgått)</td>
      <td>1657</td>
    </tr>
    <tr>
      <td></td>
      <td>Klæbu (Utgått)</td>
      <td>1662</td>
    </tr>
    <tr>
      <td></td>
      <td>Malvik (Utgått)</td>
      <td>1663</td>
    </tr>
    <tr>
      <td></td>
      <td>Selbu (Utgått)</td>
      <td>1664</td>
    </tr>
    <tr>
      <td></td>
      <td>Tydal (Utgått)</td>
      <td>1665</td>
    </tr>
    <tr>
      <td></td>
      <td>Steinkjer (Utgått)</td>
      <td>1702</td>
    </tr>
    <tr>
      <td></td>
      <td>Namsos (Utgått)</td>
      <td>1703</td>
    </tr>
    <tr>
      <td></td>
      <td>Meråker (Utgått)</td>
      <td>1711</td>
    </tr>
    <tr>
      <td></td>
      <td>Stjørdal (Utgått)</td>
      <td>1714</td>
    </tr>
    <tr>
      <td></td>
      <td>Frosta (Utgått)</td>
      <td>1717</td>
    </tr>
    <tr>
      <td></td>
      <td>Leksvik (Utgått)</td>
      <td>1718</td>
    </tr>
    <tr>
      <td></td>
      <td>Levanger (Utgått)</td>
      <td>1719</td>
    </tr>
    <tr>
      <td></td>
      <td>Verdal (Utgått)</td>
      <td>1721</td>
    </tr>
    <tr>
      <td></td>
      <td>Mosvik (Utgått)</td>
      <td>1723</td>
    </tr>
    <tr>
      <td></td>
      <td>Verran (Utgått)</td>
      <td>1724</td>
    </tr>
    <tr>
      <td></td>
      <td>Namdalseid (Utgått)</td>
      <td>1725</td>
    </tr>
    <tr>
      <td></td>
      <td>Inderøy (Utgått)</td>
      <td>1729</td>
    </tr>
    <tr>
      <td></td>
      <td>Snåase – Snåsa (Utgått)</td>
      <td>1736</td>
    </tr>
    <tr>
      <td></td>
      <td>Lierne (Utgått)</td>
      <td>1738</td>
    </tr>
    <tr>
      <td></td>
      <td>Raarvihke – Røyrvik (Utgått)</td>
      <td>1739</td>
    </tr>
    <tr>
      <td></td>
      <td>Namsskogan (Utgått)</td>
      <td>1740</td>
    </tr>
    <tr>
      <td></td>
      <td>Grong (Utgått)</td>
      <td>1742</td>
    </tr>
    <tr>
      <td></td>
      <td>Høylandet (Utgått)</td>
      <td>1743</td>
    </tr>
    <tr>
      <td></td>
      <td>Overhalla (Utgått)</td>
      <td>1744</td>
    </tr>
    <tr>
      <td></td>
      <td>Fosnes (Utgått)</td>
      <td>1748</td>
    </tr>
    <tr>
      <td></td>
      <td>Flatanger (Utgått)</td>
      <td>1749</td>
    </tr>
    <tr>
      <td></td>
      <td>Vikna (Utgått)</td>
      <td>1750</td>
    </tr>
    <tr>
      <td></td>
      <td>Nærøy (Utgått)</td>
      <td>1751</td>
    </tr>
    <tr>
      <td></td>
      <td>Leka (Utgått)</td>
      <td>1755</td>
    </tr>
    <tr>
      <td></td>
      <td>Inderøy (Utgått)</td>
      <td>1756</td>
    </tr>
    <tr>
      <td></td>
      <td>Bodø</td>
      <td>1804</td>
    </tr>
    <tr>
      <td></td>
      <td>Narvik (Utgått 2020-01-01)</td>
      <td>1805</td>
    </tr>
    <tr>
      <td></td>
      <td>Narvik</td>
      <td>1806</td>
    </tr>
    <tr>
      <td></td>
      <td>Bindal</td>
      <td>1811</td>
    </tr>
    <tr>
      <td></td>
      <td>Sømna</td>
      <td>1812</td>
    </tr>
    <tr>
      <td></td>
      <td>Brønnøy</td>
      <td>1813</td>
    </tr>
    <tr>
      <td></td>
      <td>Vega</td>
      <td>1815</td>
    </tr>
    <tr>
      <td></td>
      <td>Vevelstad</td>
      <td>1816</td>
    </tr>
    <tr>
      <td></td>
      <td>Herøy i Nordland</td>
      <td>1818</td>
    </tr>
    <tr>
      <td></td>
      <td>Alstahaug</td>
      <td>1820</td>
    </tr>
    <tr>
      <td></td>
      <td>Leirfjord</td>
      <td>1822</td>
    </tr>
    <tr>
      <td></td>
      <td>Vefsn</td>
      <td>1824</td>
    </tr>
    <tr>
      <td></td>
      <td>Grane</td>
      <td>1825</td>
    </tr>
    <tr>
      <td></td>
      <td>Hattfjelldal</td>
      <td>1826</td>
    </tr>
    <tr>
      <td></td>
      <td>Dønna</td>
      <td>1827</td>
    </tr>
    <tr>
      <td></td>
      <td>Nesna</td>
      <td>1828</td>
    </tr>
    <tr>
      <td></td>
      <td>Hemnes</td>
      <td>1832</td>
    </tr>
    <tr>
      <td></td>
      <td>Rana</td>
      <td>1833</td>
    </tr>
    <tr>
      <td></td>
      <td>Lurøy</td>
      <td>1834</td>
    </tr>
    <tr>
      <td></td>
      <td>Træna</td>
      <td>1835</td>
    </tr>
    <tr>
      <td></td>
      <td>Rødøy</td>
      <td>1836</td>
    </tr>
    <tr>
      <td></td>
      <td>Meløy</td>
      <td>1837</td>
    </tr>
    <tr>
      <td></td>
      <td>Gildeskål</td>
      <td>1838</td>
    </tr>
    <tr>
      <td></td>
      <td>Beiarn</td>
      <td>1839</td>
    </tr>
    <tr>
      <td></td>
      <td>Saltdal</td>
      <td>1840</td>
    </tr>
    <tr>
      <td></td>
      <td>Fauske – Fuossko</td>
      <td>1841</td>
    </tr>
    <tr>
      <td></td>
      <td>Skjerstad (Utgått)</td>
      <td>1842</td>
    </tr>
    <tr>
      <td></td>
      <td>Sørfold</td>
      <td>1845</td>
    </tr>
    <tr>
      <td></td>
      <td>Steigen</td>
      <td>1848</td>
    </tr>
    <tr>
      <td></td>
      <td>Hamarøy – Hábmer (Utgått 2020-01-01)</td>
      <td>1849</td>
    </tr>
    <tr>
      <td></td>
      <td>Divtasvuodna – Tysfjord (Utgått 2020-01-01)</td>
      <td>1850</td>
    </tr>
    <tr>
      <td></td>
      <td>Lødingen</td>
      <td>1851</td>
    </tr>
    <tr>
      <td></td>
      <td>Tjeldsund (Utgått 2020-01-01)</td>
      <td>1852</td>
    </tr>
    <tr>
      <td></td>
      <td>Evenes</td>
      <td>1853</td>
    </tr>
    <tr>
      <td></td>
      <td>Ballangen (Utgått 2020-01-01)</td>
      <td>1854</td>
    </tr>
    <tr>
      <td></td>
      <td>Røst</td>
      <td>1856</td>
    </tr>
    <tr>
      <td></td>
      <td>Værøy</td>
      <td>1857</td>
    </tr>
    <tr>
      <td></td>
      <td>Flakstad</td>
      <td>1859</td>
    </tr>
    <tr>
      <td></td>
      <td>Vestvågøy</td>
      <td>1860</td>
    </tr>
    <tr>
      <td></td>
      <td>Vågan</td>
      <td>1865</td>
    </tr>
    <tr>
      <td></td>
      <td>Hadsel</td>
      <td>1866</td>
    </tr>
    <tr>
      <td></td>
      <td>Bø i Nordland</td>
      <td>1867</td>
    </tr>
    <tr>
      <td></td>
      <td>Øksnes</td>
      <td>1868</td>
    </tr>
    <tr>
      <td></td>
      <td>Sortland – Suortá</td>
      <td>1870</td>
    </tr>
    <tr>
      <td></td>
      <td>Andøy</td>
      <td>1871</td>
    </tr>
    <tr>
      <td></td>
      <td>Moskenes</td>
      <td>1874</td>
    </tr>
    <tr>
      <td></td>
      <td>Hamarøy – Hábmer</td>
      <td>1875</td>
    </tr>
    <tr>
      <td></td>
      <td>Harstad (Utgått)</td>
      <td>1901</td>
    </tr>
    <tr>
      <td></td>
      <td>Tromsø (Utgått 2020-01-01)</td>
      <td>1902</td>
    </tr>
    <tr>
      <td></td>
      <td>Harstad – Hárstták (Utgått 2020-01-01)</td>
      <td>1903</td>
    </tr>
    <tr>
      <td></td>
      <td>Kvæfjord (Utgått 2020-01-01)</td>
      <td>1911</td>
    </tr>
    <tr>
      <td></td>
      <td>Skånland (Utgått 2020-01-01)</td>
      <td>1913</td>
    </tr>
    <tr>
      <td></td>
      <td>Bjarkøy (Utgått)</td>
      <td>1915</td>
    </tr>
    <tr>
      <td></td>
      <td>Ibestad (Utgått 2020-01-01)</td>
      <td>1917</td>
    </tr>
    <tr>
      <td></td>
      <td>Gratangen (Utgått 2020-01-01)</td>
      <td>1919</td>
    </tr>
    <tr>
      <td></td>
      <td>Loabák – Lavangen (Utgått 2020-01-01)</td>
      <td>1920</td>
    </tr>
    <tr>
      <td></td>
      <td>Bardu (Utgått 2020-01-01)</td>
      <td>1922</td>
    </tr>
    <tr>
      <td></td>
      <td>Salangen (Utgått 2020-01-01)</td>
      <td>1923</td>
    </tr>
    <tr>
      <td></td>
      <td>Målselv (Utgått 2020-01-01)</td>
      <td>1924</td>
    </tr>
    <tr>
      <td></td>
      <td>Sørreisa (Utgått 2020-01-01)</td>
      <td>1925</td>
    </tr>
    <tr>
      <td></td>
      <td>Dyrøy (Utgått 2020-01-01)</td>
      <td>1926</td>
    </tr>
    <tr>
      <td></td>
      <td>Tranøy (Utgått 2020-01-01)</td>
      <td>1927</td>
    </tr>
    <tr>
      <td></td>
      <td>Torsken (Utgått 2020-01-01)</td>
      <td>1928</td>
    </tr>
    <tr>
      <td></td>
      <td>Berg (Utgått 2020-01-01)</td>
      <td>1929</td>
    </tr>
    <tr>
      <td></td>
      <td>Lenvik (Utgått 2020-01-01)</td>
      <td>1931</td>
    </tr>
    <tr>
      <td></td>
      <td>Balsfjord (Utgått 2020-01-01)</td>
      <td>1933</td>
    </tr>
    <tr>
      <td></td>
      <td>Karlsøy (Utgått 2020-01-01)</td>
      <td>1936</td>
    </tr>
    <tr>
      <td></td>
      <td>Lyngen (Utgått 2020-01-01)</td>
      <td>1938</td>
    </tr>
    <tr>
      <td></td>
      <td>Storfjord – Omasvuotna – Omasvuono (Utgått 2020-01-01)</td>
      <td>1939</td>
    </tr>
    <tr>
      <td></td>
      <td>Gáivuotna – Kåfjord – Kaivuono (Utgått 2020-01-01)</td>
      <td>1940</td>
    </tr>
    <tr>
      <td></td>
      <td>Skjervøy (Utgått 2020-01-01)</td>
      <td>1941</td>
    </tr>
    <tr>
      <td></td>
      <td>Nordreisa - Ráisa - Raisi  (Utgått 2020-01-01)</td>
      <td>1942</td>
    </tr>
    <tr>
      <td></td>
      <td>Kvænangen (Utgått 2020-01-01)</td>
      <td>1943</td>
    </tr>
    <tr>
      <td></td>
      <td>Hammerfest (Utgått)</td>
      <td>2001</td>
    </tr>
    <tr>
      <td></td>
      <td>Vardø (Utgått 2020-01-01)</td>
      <td>2002</td>
    </tr>
    <tr>
      <td></td>
      <td>Vadsø (Utgått 2020-01-01)</td>
      <td>2003</td>
    </tr>
    <tr>
      <td></td>
      <td>Hammerfest (Utgått 2020-01-01)</td>
      <td>2004</td>
    </tr>
    <tr>
      <td></td>
      <td>Guovdageaidnu – Kautokeino (Utgått 2020-01-01)</td>
      <td>2011</td>
    </tr>
    <tr>
      <td></td>
      <td>Alta (Utgått 2020-01-01)</td>
      <td>2012</td>
    </tr>
    <tr>
      <td></td>
      <td>Loppa (Utgått 2020-01-01)</td>
      <td>2014</td>
    </tr>
    <tr>
      <td></td>
      <td>Hasvik (Utgått 2020-01-01)</td>
      <td>2015</td>
    </tr>
    <tr>
      <td></td>
      <td>Sørøysund (Utgått)</td>
      <td>2016</td>
    </tr>
    <tr>
      <td></td>
      <td>Kvalsund (Utgått 2020-01-01)</td>
      <td>2017</td>
    </tr>
    <tr>
      <td></td>
      <td>Måsøy (Utgått 2020-01-01)</td>
      <td>2018</td>
    </tr>
    <tr>
      <td></td>
      <td>Nordkapp (Utgått 2020-01-01)</td>
      <td>2019</td>
    </tr>
    <tr>
      <td></td>
      <td>Porsanger – Porsáŋgu – Porsanki (Utgått 2020-01-01)</td>
      <td>2020</td>
    </tr>
    <tr>
      <td></td>
      <td>Kárášjohka – Karasjok  (Utgått 2020-01-01)</td>
      <td>2021</td>
    </tr>
    <tr>
      <td></td>
      <td>Lebesby (Utgått 2020-01-01)</td>
      <td>2022</td>
    </tr>
    <tr>
      <td></td>
      <td>Gamvik (Utgått 2020-01-01)</td>
      <td>2023</td>
    </tr>
    <tr>
      <td></td>
      <td>Berlevåg (Utgått 2020-01-01)</td>
      <td>2024</td>
    </tr>
    <tr>
      <td></td>
      <td>Deatnu – Tana (Utgått 2020-01-01)</td>
      <td>2025</td>
    </tr>
    <tr>
      <td></td>
      <td>Unjárga – Nesseby (Utgått 2020-01-01)</td>
      <td>2027</td>
    </tr>
    <tr>
      <td></td>
      <td>Båtsfjord (Utgått 2020-01-01)</td>
      <td>2028</td>
    </tr>
    <tr>
      <td></td>
      <td>Sør-Varanger (Utgått 2020-01-01)</td>
      <td>2030</td>
    </tr>
    <tr>
      <td></td>
      <td>Halden</td>
      <td>3001</td>
    </tr>
    <tr>
      <td></td>
      <td>Moss</td>
      <td>3002</td>
    </tr>
    <tr>
      <td></td>
      <td>Sarpsborg</td>
      <td>3003</td>
    </tr>
    <tr>
      <td></td>
      <td>Fredrikstad</td>
      <td>3004</td>
    </tr>
    <tr>
      <td></td>
      <td>Drammen</td>
      <td>3005</td>
    </tr>
    <tr>
      <td></td>
      <td>Kongsberg</td>
      <td>3006</td>
    </tr>
    <tr>
      <td></td>
      <td>Ringerike</td>
      <td>3007</td>
    </tr>
    <tr>
      <td></td>
      <td>Hvaler</td>
      <td>3011</td>
    </tr>
    <tr>
      <td></td>
      <td>Aremark</td>
      <td>3012</td>
    </tr>
    <tr>
      <td></td>
      <td>Marker</td>
      <td>3013</td>
    </tr>
    <tr>
      <td></td>
      <td>Indre Østfold</td>
      <td>3014</td>
    </tr>
    <tr>
      <td></td>
      <td>Skiptvet</td>
      <td>3015</td>
    </tr>
    <tr>
      <td></td>
      <td>Rakkestad</td>
      <td>3016</td>
    </tr>
    <tr>
      <td></td>
      <td>Råde</td>
      <td>3017</td>
    </tr>
    <tr>
      <td></td>
      <td>Våler i Viken</td>
      <td>3018</td>
    </tr>
    <tr>
      <td></td>
      <td>Vestby</td>
      <td>3019</td>
    </tr>
    <tr>
      <td></td>
      <td>Nordre Follo</td>
      <td>3020</td>
    </tr>
    <tr>
      <td></td>
      <td>Ås</td>
      <td>3021</td>
    </tr>
    <tr>
      <td></td>
      <td>Frogn</td>
      <td>3022</td>
    </tr>
    <tr>
      <td></td>
      <td>Nesodden</td>
      <td>3023</td>
    </tr>
    <tr>
      <td></td>
      <td>Bærum</td>
      <td>3024</td>
    </tr>
    <tr>
      <td></td>
      <td>Asker</td>
      <td>3025</td>
    </tr>
    <tr>
      <td></td>
      <td>Aurskog-Høland</td>
      <td>3026</td>
    </tr>
    <tr>
      <td></td>
      <td>Rælingen</td>
      <td>3027</td>
    </tr>
    <tr>
      <td></td>
      <td>Enebakk</td>
      <td>3028</td>
    </tr>
    <tr>
      <td></td>
      <td>Lørenskog</td>
      <td>3029</td>
    </tr>
    <tr>
      <td></td>
      <td>Lillestrøm</td>
      <td>3030</td>
    </tr>
    <tr>
      <td></td>
      <td>Nittedal</td>
      <td>3031</td>
    </tr>
    <tr>
      <td></td>
      <td>Gjerdrum</td>
      <td>3032</td>
    </tr>
    <tr>
      <td></td>
      <td>Ullensaker</td>
      <td>3033</td>
    </tr>
    <tr>
      <td></td>
      <td>Nes (tidligere Nes i Akershus)</td>
      <td>3034</td>
    </tr>
    <tr>
      <td></td>
      <td>Eidsvoll</td>
      <td>3035</td>
    </tr>
    <tr>
      <td></td>
      <td>Nannestad</td>
      <td>3036</td>
    </tr>
    <tr>
      <td></td>
      <td>Hurdal</td>
      <td>3037</td>
    </tr>
    <tr>
      <td></td>
      <td>Hole</td>
      <td>3038</td>
    </tr>
    <tr>
      <td></td>
      <td>Flå</td>
      <td>3039</td>
    </tr>
    <tr>
      <td></td>
      <td>Nesbyen (tidligere Nes i Buskerud)</td>
      <td>3040</td>
    </tr>
    <tr>
      <td></td>
      <td>Gol</td>
      <td>3041</td>
    </tr>
    <tr>
      <td></td>
      <td>Hemsedal</td>
      <td>3042</td>
    </tr>
    <tr>
      <td></td>
      <td>Ål</td>
      <td>3043</td>
    </tr>
    <tr>
      <td></td>
      <td>Hol</td>
      <td>3044</td>
    </tr>
    <tr>
      <td></td>
      <td>Sigdal</td>
      <td>3045</td>
    </tr>
    <tr>
      <td></td>
      <td>Krødsherad</td>
      <td>3046</td>
    </tr>
    <tr>
      <td></td>
      <td>Modum</td>
      <td>3047</td>
    </tr>
    <tr>
      <td></td>
      <td>Øvre Eiker</td>
      <td>3048</td>
    </tr>
    <tr>
      <td></td>
      <td>Lier</td>
      <td>3049</td>
    </tr>
    <tr>
      <td></td>
      <td>Flesberg</td>
      <td>3050</td>
    </tr>
    <tr>
      <td></td>
      <td>Rollag</td>
      <td>3051</td>
    </tr>
    <tr>
      <td></td>
      <td>Nore og Uvdal</td>
      <td>3052</td>
    </tr>
    <tr>
      <td></td>
      <td>Jevnaker</td>
      <td>3053</td>
    </tr>
    <tr>
      <td></td>
      <td>Lunner</td>
      <td>3054</td>
    </tr>
    <tr>
      <td></td>
      <td>Kongsvinger</td>
      <td>3401</td>
    </tr>
    <tr>
      <td></td>
      <td>Hamar</td>
      <td>3403</td>
    </tr>
    <tr>
      <td></td>
      <td>Lillehammer</td>
      <td>3405</td>
    </tr>
    <tr>
      <td></td>
      <td>Gjøvik</td>
      <td>3407</td>
    </tr>
    <tr>
      <td></td>
      <td>Ringsaker</td>
      <td>3411</td>
    </tr>
    <tr>
      <td></td>
      <td>Løten</td>
      <td>3412</td>
    </tr>
    <tr>
      <td></td>
      <td>Stange</td>
      <td>3413</td>
    </tr>
    <tr>
      <td></td>
      <td>Nord-Odal</td>
      <td>3414</td>
    </tr>
    <tr>
      <td></td>
      <td>Sør-Odal</td>
      <td>3415</td>
    </tr>
    <tr>
      <td></td>
      <td>Eidskog</td>
      <td>3416</td>
    </tr>
    <tr>
      <td></td>
      <td>Grue</td>
      <td>3417</td>
    </tr>
    <tr>
      <td></td>
      <td>Åsnes</td>
      <td>3418</td>
    </tr>
    <tr>
      <td></td>
      <td>Våler i Innlandet</td>
      <td>3419</td>
    </tr>
    <tr>
      <td></td>
      <td>Elverum</td>
      <td>3420</td>
    </tr>
    <tr>
      <td></td>
      <td>Trysil</td>
      <td>3421</td>
    </tr>
    <tr>
      <td></td>
      <td>Åmot</td>
      <td>3422</td>
    </tr>
    <tr>
      <td></td>
      <td>Stor-Elvdal</td>
      <td>3423</td>
    </tr>
    <tr>
      <td></td>
      <td>Rendalen</td>
      <td>3424</td>
    </tr>
    <tr>
      <td></td>
      <td>Engerdal</td>
      <td>3425</td>
    </tr>
    <tr>
      <td></td>
      <td>Tolga</td>
      <td>3426</td>
    </tr>
    <tr>
      <td></td>
      <td>Tynset</td>
      <td>3427</td>
    </tr>
    <tr>
      <td></td>
      <td>Alvdal</td>
      <td>3428</td>
    </tr>
    <tr>
      <td></td>
      <td>Folldal</td>
      <td>3429</td>
    </tr>
    <tr>
      <td></td>
      <td>Os</td>
      <td>3430</td>
    </tr>
    <tr>
      <td></td>
      <td>Dovre</td>
      <td>3431</td>
    </tr>
    <tr>
      <td></td>
      <td>Lesja</td>
      <td>3432</td>
    </tr>
    <tr>
      <td></td>
      <td>Skjåk</td>
      <td>3433</td>
    </tr>
    <tr>
      <td></td>
      <td>Lom</td>
      <td>3434</td>
    </tr>
    <tr>
      <td></td>
      <td>Vågå</td>
      <td>3435</td>
    </tr>
    <tr>
      <td></td>
      <td>Nord-Fron</td>
      <td>3436</td>
    </tr>
    <tr>
      <td></td>
      <td>Sel</td>
      <td>3437</td>
    </tr>
    <tr>
      <td></td>
      <td>Sør-Fron</td>
      <td>3438</td>
    </tr>
    <tr>
      <td></td>
      <td>Ringebu</td>
      <td>3439</td>
    </tr>
    <tr>
      <td></td>
      <td>Øyer</td>
      <td>3440</td>
    </tr>
    <tr>
      <td></td>
      <td>Gausdal</td>
      <td>3441</td>
    </tr>
    <tr>
      <td></td>
      <td>Østre Toten</td>
      <td>3442</td>
    </tr>
    <tr>
      <td></td>
      <td>Vestre Toten</td>
      <td>3443</td>
    </tr>
    <tr>
      <td></td>
      <td>Gran</td>
      <td>3446</td>
    </tr>
    <tr>
      <td></td>
      <td>Søndre Land</td>
      <td>3447</td>
    </tr>
    <tr>
      <td></td>
      <td>Nordre Land</td>
      <td>3448</td>
    </tr>
    <tr>
      <td></td>
      <td>Sør-Aurdal</td>
      <td>3449</td>
    </tr>
    <tr>
      <td></td>
      <td>Etnedal</td>
      <td>3450</td>
    </tr>
    <tr>
      <td></td>
      <td>Nord-Aurdal</td>
      <td>3451</td>
    </tr>
    <tr>
      <td></td>
      <td>Vestre Slidre</td>
      <td>3452</td>
    </tr>
    <tr>
      <td></td>
      <td>Øystre Slidre</td>
      <td>3453</td>
    </tr>
    <tr>
      <td></td>
      <td>Vang</td>
      <td>3454</td>
    </tr>
    <tr>
      <td></td>
      <td>Horten</td>
      <td>3801</td>
    </tr>
    <tr>
      <td></td>
      <td>Holmestrand</td>
      <td>3802</td>
    </tr>
    <tr>
      <td></td>
      <td>Tønsberg</td>
      <td>3803</td>
    </tr>
    <tr>
      <td></td>
      <td>Sandefjord</td>
      <td>3804</td>
    </tr>
    <tr>
      <td></td>
      <td>Larvik</td>
      <td>3805</td>
    </tr>
    <tr>
      <td></td>
      <td>Porsgrunn</td>
      <td>3806</td>
    </tr>
    <tr>
      <td></td>
      <td>Skien</td>
      <td>3807</td>
    </tr>
    <tr>
      <td></td>
      <td>Notodden</td>
      <td>3808</td>
    </tr>
    <tr>
      <td></td>
      <td>Færder</td>
      <td>3811</td>
    </tr>
    <tr>
      <td></td>
      <td>Siljan</td>
      <td>3812</td>
    </tr>
    <tr>
      <td></td>
      <td>Bamble</td>
      <td>3813</td>
    </tr>
    <tr>
      <td></td>
      <td>Kragerø</td>
      <td>3814</td>
    </tr>
    <tr>
      <td></td>
      <td>Drangedal</td>
      <td>3815</td>
    </tr>
    <tr>
      <td></td>
      <td>Nome</td>
      <td>3816</td>
    </tr>
    <tr>
      <td></td>
      <td>Midt-Telemark</td>
      <td>3817</td>
    </tr>
    <tr>
      <td></td>
      <td>Tinn</td>
      <td>3818</td>
    </tr>
    <tr>
      <td></td>
      <td>Hjartdal</td>
      <td>3819</td>
    </tr>
    <tr>
      <td></td>
      <td>Seljord</td>
      <td>3820</td>
    </tr>
    <tr>
      <td></td>
      <td>Kviteseid</td>
      <td>3821</td>
    </tr>
    <tr>
      <td></td>
      <td>Nissedal</td>
      <td>3822</td>
    </tr>
    <tr>
      <td></td>
      <td>Fyresdal</td>
      <td>3823</td>
    </tr>
    <tr>
      <td></td>
      <td>Tokke</td>
      <td>3824</td>
    </tr>
    <tr>
      <td></td>
      <td>Vinje</td>
      <td>3825</td>
    </tr>
    <tr>
      <td></td>
      <td>Risør</td>
      <td>4201</td>
    </tr>
    <tr>
      <td></td>
      <td>Grimstad</td>
      <td>4202</td>
    </tr>
    <tr>
      <td></td>
      <td>Arendal</td>
      <td>4203</td>
    </tr>
    <tr>
      <td></td>
      <td>Kristiansand</td>
      <td>4204</td>
    </tr>
    <tr>
      <td></td>
      <td>Lindesnes</td>
      <td>4205</td>
    </tr>
    <tr>
      <td></td>
      <td>Farsund</td>
      <td>4206</td>
    </tr>
    <tr>
      <td></td>
      <td>Flekkefjord</td>
      <td>4207</td>
    </tr>
    <tr>
      <td></td>
      <td>Gjerstad</td>
      <td>4211</td>
    </tr>
    <tr>
      <td></td>
      <td>Vegårshei</td>
      <td>4212</td>
    </tr>
    <tr>
      <td></td>
      <td>Tvedestrand</td>
      <td>4213</td>
    </tr>
    <tr>
      <td></td>
      <td>Froland</td>
      <td>4214</td>
    </tr>
    <tr>
      <td></td>
      <td>Lillesand</td>
      <td>4215</td>
    </tr>
    <tr>
      <td></td>
      <td>Birkenes</td>
      <td>4216</td>
    </tr>
    <tr>
      <td></td>
      <td>Åmli</td>
      <td>4217</td>
    </tr>
    <tr>
      <td></td>
      <td>Iveland</td>
      <td>4218</td>
    </tr>
    <tr>
      <td></td>
      <td>Evje og Hornnes</td>
      <td>4219</td>
    </tr>
    <tr>
      <td></td>
      <td>Bygland</td>
      <td>4220</td>
    </tr>
    <tr>
      <td></td>
      <td>Valle</td>
      <td>4221</td>
    </tr>
    <tr>
      <td></td>
      <td>Bykle</td>
      <td>4222</td>
    </tr>
    <tr>
      <td></td>
      <td>Vennesla</td>
      <td>4223</td>
    </tr>
    <tr>
      <td></td>
      <td>Åseral</td>
      <td>4224</td>
    </tr>
    <tr>
      <td></td>
      <td>Lyngdal</td>
      <td>4225</td>
    </tr>
    <tr>
      <td></td>
      <td>Hægebostad</td>
      <td>4226</td>
    </tr>
    <tr>
      <td></td>
      <td>Kvinesdal</td>
      <td>4227</td>
    </tr>
    <tr>
      <td></td>
      <td>Sirdal</td>
      <td>4228</td>
    </tr>
    <tr>
      <td></td>
      <td>Bergen</td>
      <td>4601</td>
    </tr>
    <tr>
      <td></td>
      <td>Kinn</td>
      <td>4602</td>
    </tr>
    <tr>
      <td></td>
      <td>Etne</td>
      <td>4611</td>
    </tr>
    <tr>
      <td></td>
      <td>Sveio</td>
      <td>4612</td>
    </tr>
    <tr>
      <td></td>
      <td>Bømlo</td>
      <td>4613</td>
    </tr>
    <tr>
      <td></td>
      <td>Stord</td>
      <td>4614</td>
    </tr>
    <tr>
      <td></td>
      <td>Fitjar</td>
      <td>4615</td>
    </tr>
    <tr>
      <td></td>
      <td>Tysnes</td>
      <td>4616</td>
    </tr>
    <tr>
      <td></td>
      <td>Kvinnherad</td>
      <td>4617</td>
    </tr>
    <tr>
      <td></td>
      <td>Ullensvang</td>
      <td>4618</td>
    </tr>
    <tr>
      <td></td>
      <td>Eidfjord</td>
      <td>4619</td>
    </tr>
    <tr>
      <td></td>
      <td>Ulvik</td>
      <td>4620</td>
    </tr>
    <tr>
      <td></td>
      <td>Voss</td>
      <td>4621</td>
    </tr>
    <tr>
      <td></td>
      <td>Kvam</td>
      <td>4622</td>
    </tr>
    <tr>
      <td></td>
      <td>Samnanger</td>
      <td>4623</td>
    </tr>
    <tr>
      <td></td>
      <td>Bjørnafjorden</td>
      <td>4624</td>
    </tr>
    <tr>
      <td></td>
      <td>Austevoll</td>
      <td>4625</td>
    </tr>
    <tr>
      <td></td>
      <td>Øygarden</td>
      <td>4626</td>
    </tr>
    <tr>
      <td></td>
      <td>Askøy</td>
      <td>4627</td>
    </tr>
    <tr>
      <td></td>
      <td>Vaksdal</td>
      <td>4628</td>
    </tr>
    <tr>
      <td></td>
      <td>Modalen</td>
      <td>4629</td>
    </tr>
    <tr>
      <td></td>
      <td>Osterøy</td>
      <td>4630</td>
    </tr>
    <tr>
      <td></td>
      <td>Alver</td>
      <td>4631</td>
    </tr>
    <tr>
      <td></td>
      <td>Austrheim</td>
      <td>4632</td>
    </tr>
    <tr>
      <td></td>
      <td>Fedje</td>
      <td>4633</td>
    </tr>
    <tr>
      <td></td>
      <td>Masfjorden</td>
      <td>4634</td>
    </tr>
    <tr>
      <td></td>
      <td>Gulen</td>
      <td>4635</td>
    </tr>
    <tr>
      <td></td>
      <td>Solund</td>
      <td>4636</td>
    </tr>
    <tr>
      <td></td>
      <td>Hyllestad</td>
      <td>4637</td>
    </tr>
    <tr>
      <td></td>
      <td>Høyanger</td>
      <td>4638</td>
    </tr>
    <tr>
      <td></td>
      <td>Vik</td>
      <td>4639</td>
    </tr>
    <tr>
      <td></td>
      <td>Sogndal</td>
      <td>4640</td>
    </tr>
    <tr>
      <td></td>
      <td>Aurland</td>
      <td>4641</td>
    </tr>
    <tr>
      <td></td>
      <td>Lærdal</td>
      <td>4642</td>
    </tr>
    <tr>
      <td></td>
      <td>Årdal</td>
      <td>4643</td>
    </tr>
    <tr>
      <td></td>
      <td>Luster</td>
      <td>4644</td>
    </tr>
    <tr>
      <td></td>
      <td>Askvoll</td>
      <td>4645</td>
    </tr>
    <tr>
      <td></td>
      <td>Fjaler</td>
      <td>4646</td>
    </tr>
    <tr>
      <td></td>
      <td>Sunnfjord</td>
      <td>4647</td>
    </tr>
    <tr>
      <td></td>
      <td>Bremanger</td>
      <td>4648</td>
    </tr>
    <tr>
      <td></td>
      <td>Stad</td>
      <td>4649</td>
    </tr>
    <tr>
      <td></td>
      <td>Gloppen</td>
      <td>4650</td>
    </tr>
    <tr>
      <td></td>
      <td>Stryn</td>
      <td>4651</td>
    </tr>
    <tr>
      <td></td>
      <td>Trondheim</td>
      <td>5001</td>
    </tr>
    <tr>
      <td></td>
      <td>Steinkjer (Utgått 2020-01-01)</td>
      <td>5004</td>
    </tr>
    <tr>
      <td></td>
      <td>Namsos (Utgått 2020-01-01)</td>
      <td>5005</td>
    </tr>
    <tr>
      <td></td>
      <td>Steinkjer</td>
      <td>5006</td>
    </tr>
    <tr>
      <td></td>
      <td>Namsos</td>
      <td>5007</td>
    </tr>
    <tr>
      <td></td>
      <td>Hemne (Utgått 2020-01-01)</td>
      <td>5011</td>
    </tr>
    <tr>
      <td></td>
      <td>Snillfjord (Utgått 2020-01-01)</td>
      <td>5012</td>
    </tr>
    <tr>
      <td></td>
      <td>Hitra (Utgått 2020-01-01)</td>
      <td>5013</td>
    </tr>
    <tr>
      <td></td>
      <td>Frøya</td>
      <td>5014</td>
    </tr>
    <tr>
      <td></td>
      <td>Ørland (Utgått 2020-01-01)</td>
      <td>5015</td>
    </tr>
    <tr>
      <td></td>
      <td>Agdenes (Utgått 2020-01-01)</td>
      <td>5016</td>
    </tr>
    <tr>
      <td></td>
      <td>Bjugn (Utgått 2020-01-01)</td>
      <td>5017</td>
    </tr>
    <tr>
      <td></td>
      <td>Åfjord (Utgått 2020-01-01)</td>
      <td>5018</td>
    </tr>
    <tr>
      <td></td>
      <td>Roan (Utgått 2020-01-01)</td>
      <td>5019</td>
    </tr>
    <tr>
      <td></td>
      <td>Osen</td>
      <td>5020</td>
    </tr>
    <tr>
      <td></td>
      <td>Oppdal</td>
      <td>5021</td>
    </tr>
    <tr>
      <td></td>
      <td>Rennebu</td>
      <td>5022</td>
    </tr>
    <tr>
      <td></td>
      <td>Meldal (Utgått 2020-01-01)</td>
      <td>5023</td>
    </tr>
    <tr>
      <td></td>
      <td>Orkdal (Utgått 2020-01-01)</td>
      <td>5024</td>
    </tr>
    <tr>
      <td></td>
      <td>Røros</td>
      <td>5025</td>
    </tr>
    <tr>
      <td></td>
      <td>Holtålen</td>
      <td>5026</td>
    </tr>
    <tr>
      <td></td>
      <td>Midtre Gauldal</td>
      <td>5027</td>
    </tr>
    <tr>
      <td></td>
      <td>Melhus</td>
      <td>5028</td>
    </tr>
    <tr>
      <td></td>
      <td>Skaun</td>
      <td>5029</td>
    </tr>
    <tr>
      <td></td>
      <td>Klæbu (Utgått 2020-01-01)</td>
      <td>5030</td>
    </tr>
    <tr>
      <td></td>
      <td>Malvik</td>
      <td>5031</td>
    </tr>
    <tr>
      <td></td>
      <td>Selbu</td>
      <td>5032</td>
    </tr>
    <tr>
      <td></td>
      <td>Tydal</td>
      <td>5033</td>
    </tr>
    <tr>
      <td></td>
      <td>Meråker</td>
      <td>5034</td>
    </tr>
    <tr>
      <td></td>
      <td>Stjørdal</td>
      <td>5035</td>
    </tr>
    <tr>
      <td></td>
      <td>Frosta</td>
      <td>5036</td>
    </tr>
    <tr>
      <td></td>
      <td>Levanger</td>
      <td>5037</td>
    </tr>
    <tr>
      <td></td>
      <td>Verdal</td>
      <td>5038</td>
    </tr>
    <tr>
      <td></td>
      <td>Verran (Utgått 2020-01-01)</td>
      <td>5039</td>
    </tr>
    <tr>
      <td></td>
      <td>Namdalseid (Utgått 2020-01-01)</td>
      <td>5040</td>
    </tr>
    <tr>
      <td></td>
      <td>Snåase – Snåsa</td>
      <td>5041</td>
    </tr>
    <tr>
      <td></td>
      <td>Lierne</td>
      <td>5042</td>
    </tr>
    <tr>
      <td></td>
      <td>Raarvikhe – Røyrvik</td>
      <td>5043</td>
    </tr>
    <tr>
      <td></td>
      <td>Namsskogan</td>
      <td>5044</td>
    </tr>
    <tr>
      <td></td>
      <td>Grong</td>
      <td>5045</td>
    </tr>
    <tr>
      <td></td>
      <td>Høylandet</td>
      <td>5046</td>
    </tr>
    <tr>
      <td></td>
      <td>Overhalla</td>
      <td>5047</td>
    </tr>
    <tr>
      <td></td>
      <td>Fosnes (Utgått 2020-01-01)</td>
      <td>5048</td>
    </tr>
    <tr>
      <td></td>
      <td>Flatanger</td>
      <td>5049</td>
    </tr>
    <tr>
      <td></td>
      <td>Vikna (Utgått 2020-01-01)</td>
      <td>5050</td>
    </tr>
    <tr>
      <td></td>
      <td>Nærøy (Utgått 2020-01-01)</td>
      <td>5051</td>
    </tr>
    <tr>
      <td></td>
      <td>Leka</td>
      <td>5052</td>
    </tr>
    <tr>
      <td></td>
      <td>Inderøy</td>
      <td>5053</td>
    </tr>
    <tr>
      <td></td>
      <td>Indre Fosen</td>
      <td>5054</td>
    </tr>
    <tr>
      <td></td>
      <td>Heim</td>
      <td>5055</td>
    </tr>
    <tr>
      <td></td>
      <td>Hitra</td>
      <td>5056</td>
    </tr>
    <tr>
      <td></td>
      <td>Ørland</td>
      <td>5057</td>
    </tr>
    <tr>
      <td></td>
      <td>Åfjord</td>
      <td>5058</td>
    </tr>
    <tr>
      <td></td>
      <td>Orkland</td>
      <td>5059</td>
    </tr>
    <tr>
      <td></td>
      <td>Nærøysund</td>
      <td>5060</td>
    </tr>
    <tr>
      <td></td>
      <td>Rindal</td>
      <td>5061</td>
    </tr>
    <tr>
      <td></td>
      <td>Tromsø</td>
      <td>5401</td>
    </tr>
    <tr>
      <td></td>
      <td>Harstad – Hárstták</td>
      <td>5402</td>
    </tr>
    <tr>
      <td></td>
      <td>Alta</td>
      <td>5403</td>
    </tr>
    <tr>
      <td></td>
      <td>Vardø</td>
      <td>5404</td>
    </tr>
    <tr>
      <td></td>
      <td>Vadsø</td>
      <td>5405</td>
    </tr>
    <tr>
      <td></td>
      <td>Hammerfest</td>
      <td>5406</td>
    </tr>
    <tr>
      <td></td>
      <td>Kvæfjord</td>
      <td>5411</td>
    </tr>
    <tr>
      <td></td>
      <td>Tjeldsund</td>
      <td>5412</td>
    </tr>
    <tr>
      <td></td>
      <td>Ibestad</td>
      <td>5413</td>
    </tr>
    <tr>
      <td></td>
      <td>Gratangen</td>
      <td>5414</td>
    </tr>
    <tr>
      <td></td>
      <td>Loabák - Lavangen</td>
      <td>5415</td>
    </tr>
    <tr>
      <td></td>
      <td>Bardu</td>
      <td>5416</td>
    </tr>
    <tr>
      <td></td>
      <td>Salangen</td>
      <td>5417</td>
    </tr>
    <tr>
      <td></td>
      <td>Målselv</td>
      <td>5418</td>
    </tr>
    <tr>
      <td></td>
      <td>Sørreisa</td>
      <td>5419</td>
    </tr>
    <tr>
      <td></td>
      <td>Dyrøy</td>
      <td>5420</td>
    </tr>
    <tr>
      <td></td>
      <td>Senja</td>
      <td>5421</td>
    </tr>
    <tr>
      <td></td>
      <td>Balsfjord</td>
      <td>5422</td>
    </tr>
    <tr>
      <td></td>
      <td>Karlsøy</td>
      <td>5423</td>
    </tr>
    <tr>
      <td></td>
      <td>Lyngen</td>
      <td>5424</td>
    </tr>
    <tr>
      <td></td>
      <td>Storfjord - Omasvuotna - Omasvuono</td>
      <td>5425</td>
    </tr>
    <tr>
      <td></td>
      <td>Gáivuotna - Kåfjord - Kaivuono</td>
      <td>5426</td>
    </tr>
    <tr>
      <td></td>
      <td>Skjervøy</td>
      <td>5427</td>
    </tr>
    <tr>
      <td></td>
      <td>Nordreisa - Ráisa - Raisi</td>
      <td>5428</td>
    </tr>
    <tr>
      <td></td>
      <td>Kvænangen</td>
      <td>5429</td>
    </tr>
    <tr>
      <td></td>
      <td>Guovdageaidnu - Kautokeino</td>
      <td>5430</td>
    </tr>
    <tr>
      <td></td>
      <td>Loppa</td>
      <td>5432</td>
    </tr>
    <tr>
      <td></td>
      <td>Hasvik</td>
      <td>5433</td>
    </tr>
    <tr>
      <td></td>
      <td>Måsøy</td>
      <td>5434</td>
    </tr>
    <tr>
      <td></td>
      <td>Nordkapp</td>
      <td>5435</td>
    </tr>
    <tr>
      <td></td>
      <td>Porsanger - Porsáŋgu - Porsanki</td>
      <td>5436</td>
    </tr>
    <tr>
      <td></td>
      <td>Kárášjohka - Karasjok</td>
      <td>5437</td>
    </tr>
    <tr>
      <td></td>
      <td>Lebesby</td>
      <td>5438</td>
    </tr>
    <tr>
      <td></td>
      <td>Gamvik</td>
      <td>5439</td>
    </tr>
    <tr>
      <td></td>
      <td>Berlevåg</td>
      <td>5440</td>
    </tr>
    <tr>
      <td></td>
      <td>Deatnu - Tana</td>
      <td>5441</td>
    </tr>
    <tr>
      <td></td>
      <td>Unjárga - Nesseby</td>
      <td>5442</td>
    </tr>
    <tr>
      <td></td>
      <td>Båtsfjord</td>
      <td>5443</td>
    </tr>
    <tr>
      <td></td>
      <td>Sør-Varanger</td>
      <td>5444</td>
    </tr>
    <tr>
      <td></td>
      <td>Svalbard</td>
      <td>2100</td>
    </tr>
  </tbody>
</table>
