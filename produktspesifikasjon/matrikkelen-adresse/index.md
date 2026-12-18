---
title: "Matrikkelen - Adresse"
updated: "2026-12-18"
organization: "Kartverket"
logo: "https://register.geonorge.no/data/organizations/971040238_Kartverket_liten.png"
---

# Produktspesifikasjon: Matrikkelen - Adresse

*Offisielle fysiske adresser registrert i Matrikkelen (Norges offisielle eiendomsregister). En offisiell adresse er den fullstendige adressen for en bygning, bygningsdel, bruksenhet, eiendom eller et annet objekt. En adresse er enten Vegadresse (Storgata 10) eller Matrikkeladresse (33/2-2). Det er et mål at alle matrikkeladresser skal erstattes av vegadresser.

Adressen inneholder informasjon om kretstilhørighet til post-, valg-, tettsted-, sokn- og grunnkrets. Datasettet har ikke med adressens knytning til eiendom (matrikkelnummer) ned på seksjonsnivå, kun til grunneiendom-/feste-nivå.

Distribusjonen er satt opp mot en løsning som gir noe forsinkelse fra det offisielle Matrikkelsystemet. Fra ca. 15 minutters forsinkelse på WFS og for nedlasting av fritt valgt område fra kart, en dag forsinkelse for kommunefiler og WMS og ukentlig for fylkes-/landsfiler (ny fil genereres kun hvis det har skjedd endringer i kommunen). Ved større endringer/lastinger kan forsinkelse bli større.*

**Nøkkelord:** Adresse, Matrikkel, Adresser, Vegadresse, Matrikkeladresse, Matrikkelen, Adressetilleggsnavn, Bruksenhetsnummer, beredskapsbase, Inspire, Det offentlige kartgrunnlaget, geodataloven, Norge digitalt, modellbaserteVegprosjekter, fellesDatakatalog, Eiendom, Basis geodata, Atkomst, Matrikkelnummer, undernummer, kommunenummer, typeAtkomst, adressekode, adressenavn, adresseTekst, grunnkrets, postnummerområde, sokn, tettsted, valgkrets

**Emnekategorier:** Plan og eiendom

**Geografisk utstrekning**:

- **Vest**: 2.0
- **Øst**: 33.0
- **Sør**: 57.0
- **Nord**: 72.0

**Geografisk område**:
Norge fastland

## Om spesifikasjonen


> **Denne versjonen av produktspesifikasjonen:** <br>
> **Opprettet dato:** 18.12.2026<br>
> **Endret dato:** 18.12.2026<br>
> **Språk:** nor<br>
> **Kontaktinformasjon:** Kartverket, [kundesenter@kartverket.no](mailto:kundesenter@kartverket.no)

## Om produktet


> **Romlig representasjonstype:** Vektor<br>
> **Unik identifikator:** <https://data.geonorge.no/sosi/matrikkel/adresse><br>
> **Kontaktinformasjon:** Kartverket, [kundesenter@kartverket.no](mailto:kundesenter@kartverket.no)
>
> **Romlig oppløsning:**
>
> **Ekvivalent målestokk**: 1000
>
> **Begrensninger:**
>
> **Ressursbegrensninger**:
>
> - **Bruksbegrensninger**: Ingen begrensninger på bruk er oppgitt.
>
> **Juridiske begrensninger**:
>
> - **Tilgangsbegrensninger**: Åpne data
> - **Bruksbegrensninger**: Lisens
> - **Lisens**: Creative Commons BY 4.0 (CC BY 4.0)
> - **Lisenslenke**: <https://creativecommons.org/licenses/by/4.0/>
> - **Andre begrensninger**: Ingen juridiske begrensninger.
> - **Lovhenvisning**: Matrikkelloven
>
> **Sikkerhetsbegrensninger**:
>
> - **Klassifisering**: Ugradert

### Formål

Adresser og skilt skal sørge for at alle på en lett og forståelig måte kan identifisere og finne fram til bygninger, atkomst til bygninger, boliger og andre objekter eller steder som det er viktig å finne fram til. Adressen skal også tjene som stedfestingsobjekt og nøkkel til aktuell informasjon i private og offentlige registre og arkiv. Føring av adresser i matrikkelen skal bidra til et felles adressesystem for hele landet. (Matrikkelforskriften §49). Formålet med disse distribusjonene er å dekke behovet og kravet i DOK (det offentlige kartgrunnlaget) og å dekke behovet for de som ikke bruker MatrikkelAPI eller tjenester direkte mot matrikkelen.

### Bruksområde

Adresse er nøkkelinformasjon inn i mange informasjonssystemer. De er egnet til bruk inn i navigasjonssystemer, kart, presentasjoner og analyse, statistikk, - for eksempel koblet til befolkningsdata. Adresser der adressepunktet alene ikke gir en klar kobling mot vegnettet, kan i tillegg ha et atkomstpunkt. 

Datasettet har punkt-representasjon og adressen leveres også som tekststreng. Eksempel: "Storgata 3", "Haugen, Fjellvegen 567", "4/1-2". 

Bruksenhetsnummere leveres som multippel egenskap til adressen, unntatt på csv-filene.

## Omfang

### Hele datasettet

**Nivå**: dataset

**Nivåbeskrivelse**: Gjelder hele datasettet. Hvis omfang ikke er oppgitt under en overskrift, gjelder teksten for hele datasettet og alle leveranser

### Adresser fra datamodell

**Nivå**: dataset

**Nivåbeskrivelse**: Datamodellen er modellert i EA som UML

## Datainnhold og struktur



### Datamodell - Adresser fra datamodell



<a href="adresser-fra-datamodell/adresser-fra-datamodell_feature_catalogue.png" title="Klikk for stor visning"><img src="adresser-fra-datamodell/adresser-fra-datamodell_feature_catalogue.png" alt="Datamodell Adresser fra datamodell" style="max-width: 100%; height: auto;" /></a>



➡️ [Se full datamodell for omfang "Adresser fra datamodell" (diagram per pakke og objektkatalog)](adresser-fra-datamodell/objektkatalog.html)

## Referansesystem

| EPSG-kode | Navn på referansesystem |
| --- | --- |
| [EPSG:25832](https://epsg.io/25832) | [EUREF89 UTM sone 32, 2d](https://register.geonorge.no/epsg-koder) |
| [EPSG:25833](https://epsg.io/25833) | [EUREF89 UTM sone 33, 2d](https://register.geonorge.no/epsg-koder) |
| [EPSG:25835](https://epsg.io/25835) | [EUREF89 UTM sone 35, 2d](https://register.geonorge.no/epsg-koder) |
| [EPSG:3035](https://epsg.io/3035) | [EUREF89 / ETRS89-LAEA Europe](https://register.geonorge.no/epsg-koder) |
| [EPSG:4258](https://epsg.io/4258) | [EUREF 89 Geografisk (ETRS 89) 2d](https://register.geonorge.no/epsg-koder) |

## Datakvalitet

**Nivå**: dataset

**Kvalitetsmål**: COMMISSION REGULATION (EU) No 1089/2010 of 23 November 2010 implementing Directive 2007/2/EC of the European Parliament and of the Council as regards interoperability of spatial data sets and services

- **Beskrivende resultat**: Dataene er ikke vurdert iht produktspesifikasjonen

**Kvalitetsmål**: SOSI produktspesifikasjon: Matrikkelen - Adresse

- **Beskrivende resultat**: Dataene er i henhold til produktspesifikasjonen

**Kvalitetsmål**: Sosi applikasjonsskjema

- **Beskrivende resultat**: SOSI-filer er i henhold til applikasjonsskjema

**Kvalitetsmål**: Sosi applikasjonsskjema

- **Beskrivende resultat**: GML-filer er i henhold til applikasjonsskjema

**Kvalitetsmål**: Prosentvis oppfyllelse av FAIR-prinsipper

- **Målebeskrivelse**: Angir fullstendighet i forhold til krav fra FAIR-prinsippene (The FAIR Guiding Principles for scientific data management and stewardship)
- **Resultat**: 100

## Datafangst og produksjon

Distribusjonene har sin kilde i matrikkelsystemet som ble etablert fra 2007. I dag vedlikeholdes matrikkeldata stort sett fra saksbehandling og av kommunene (ref Matrikkelloven). Viser til matrikkelhistorie: <https://www.kartverket.no/globalassets/eiendom/matrikkel/kurs-i-matrikkelforing/2-den-norske-eiendomsregistreringens-historie.pdf>

## Vedlikehold

**Vedlikeholdsfrekvens**: Kontinuerlig

**Status**: Kontinuerlig oppdatert

## Presentasjon

**navn**: Tegneregler

**Lenke**:
<https://register.geonorge.no/register/versjoner/tegneregler/kartverket/matrikkelen-adresse>

## Leveranse

| Tjeneste | Endepunkt | Type | Format | Leveranseenheter |
| --- | --- | --- | --- | --- |
| Geonorge nedlastning | [Lenke](https://nedlasting.geonorge.no/api/capabilities/f7df7a18-b30f-4745-bd64-d0863812350c) | GEONORGE:DOWNLOAD | CSV, FGDB, GML, PostGIS, SOSI | fylkesvis, kommunevis, landsfiler |
| Atom Feed | [Lenke](http://nedlasting.geonorge.no/geonorge/ATOM-feeds/MatrikkelenAdresse_AtomFeedCSV.xml) | W3C:AtomFeed | CSV | fylkesvis, kommunevis, landsfiler |
| Atom Feed | [Lenke](http://nedlasting.geonorge.no/geonorge/ATOM-feeds/MatrikkelenAdresse_AtomFeedFGDB.xml) | W3C:AtomFeed | FGDB | fylkesvis, kommunevis, landsfiler |
| Atom Feed | [Lenke](http://nedlasting.geonorge.no/geonorge/ATOM-feeds/MatrikkelenAdresse_AtomFeedGML.xml) | W3C:AtomFeed | GML | fylkesvis, kommunevis, landsfiler |
| Atom Feed | [Lenke](http://nedlasting.geonorge.no/geonorge/ATOM-feeds/MatrikkelenAdresse_AtomFeedPostGIS.xml) | W3C:AtomFeed | PostGIS | fylkesvis, kommunevis, landsfiler |
| Atom Feed | [Lenke](http://nedlasting.geonorge.no/geonorge/ATOM-feeds/MatrikkelenAdresse_AtomFeedSOSI.xml) | W3C:AtomFeed | SOSI | fylkesvis, kommunevis, landsfiler |
| Topografisk Norgeskart WMS | [Lenke](https://wms.geonorge.no/skwms1/wms.topo?service=wms&request=getcapabilities) | WMS-tjeneste | png |  |
| Matrikkelen Enkel WMS | [Lenke](https://wms.geonorge.no/skwms1/wms.matrikkel?service=wms&request=getcapabilities) | WMS-tjeneste | png |  |
| Matrikkelkart WMS | [Lenke](https://wms.geonorge.no/skwms1/wms.matrikkelkart?service=wms&request=getcapabilities) | WMS-tjeneste | jpeg |  |
| GeoPackage: adresser-fra-datamodell | [Lenke](https://raw.githubusercontent.com/larsingea/ps_kartverket/main/produktspesifikasjon/matrikkelen-adresse/adresser-fra-datamodell/adresser-fra-datamodell.gpkg) | Nedlasting | GPKG |  |
| PostGIS-skript: adresser-fra-datamodell.postgis | [Lenke](https://raw.githubusercontent.com/larsingea/ps_kartverket/main/produktspesifikasjon/matrikkelen-adresse/adresser-fra-datamodell/adresser-fra-datamodell.postgis.sql) | Nedlasting | SQL |  |
| GML/XSD-skjema: adresser-fra-datamodell | [Lenke](https://raw.githubusercontent.com/larsingea/ps_kartverket/main/produktspesifikasjon/matrikkelen-adresse/adresser-fra-datamodell/schema/xsd/INPUT/adresser-fra-datamodell.xsd) | Nedlasting | XSD |  |
| JSON Schema: adresser-fra-datamodell | [Lenke](https://raw.githubusercontent.com/larsingea/ps_kartverket/main/produktspesifikasjon/matrikkelen-adresse/adresser-fra-datamodell/schema/jsonschema/INPUT/adresserfradatamodell/adresser-fra-datamodell.json) | Nedlasting | JSON Schema |  |

## Metadata

**Metadatastandard**: ISO19115

**Metadatastandardversjon**: 2003

**Metadatadato**: 17.12.2026

**språk**: nor

**Kontakt**:

- **Organisasjon**: Kartverket
- **Kontaktperson**: Kundesenter
- **Logo**: <https://register.geonorge.no/data/organizations/971040238_Kartverket_liten.png>
- **Epost**: kundesenter@kartverket.no
- **rolle**: pointOfContact

**Metadataidentifikator**:

- **Utsteder**: Geonorge
- **kode**: f7df7a18-b30f-4745-bd64-d0863812350c
- **koderom**: <https://kartkatalog.geonorge.no/metadata/>
- **Metadatalenke**: <https://kartkatalog.geonorge.no/metadata/f7df7a18-b30f-4745-bd64-d0863812350c>

## Tilleggsinformasjon

Trenger du hjelp til å laste ned og ta i bruk Kartverkets data og tjenester? På kartverket.no finner du tips og veiledning.

Bruk av Excel mot dataene i CSV-filene:
Enkelt kolonner i CSV-filen kan bli tolket feil av Excel hvis man velger CSV-fil fra fil-utforsker.
Eksempel på dette er felter med ledende nuller, som kommunenr, som vil miste ledende nuller.
Felter med Æ, Ø og Å og samiske tegn vil også bli feil fordi Excel benytter feil tegnsett, eksempel på dette er bruksnavn.
Derfor må man importere CSV-filen fra Excel for at dataene skal bli korrekt.
- Velg i meny: Data -> Fra tekst
- Velg fil og trykk Importer, deretter Neste
- Velg Filopprinnelse: 65001 Unicode (UTF-8), deretter Neste
- Velg kun semikolon som skilletegn, deretter Neste
- Kommunenr velges som tekst-felt (ikke standard)
- Velg Fullfør og velg åpne i nytt regneark

- **Hjelp:** [https://www.kartverket.no/data](https://www.kartverket.no/data)
- **Produktark:** [https://register.geonorge.no/register/versjoner/produktark/kartverket/matrikkelen-adresse](https://register.geonorge.no/register/versjoner/produktark/kartverket/matrikkelen-adresse)
