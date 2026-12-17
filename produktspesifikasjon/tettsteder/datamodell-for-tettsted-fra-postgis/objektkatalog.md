### Datamodell

**Kilde:** [PostGIS-skjema (SQL)](inputs/tettsteder/postgis.schema.sql)





<a href="datamodell-for-tettsted-fra-postgis_feature_catalogue.png" title="Klikk for stor visning"><img src="datamodell-for-tettsted-fra-postgis_feature_catalogue.png" alt="Datamodell Datamodell for tettsted fra PostGIS" style="max-width: 100%; height: auto;" /></a>

#### fylkesnummer

Dette er en kodeliste og ikke en objekttyype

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
      <td>identifier</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>description</td>
      <td>Burde også hatt en tittel/navn</td>
      <td>string</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### kommunenummer

Dette er en kodeliste og ikke en objekttyype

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
      <td>identifier</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>description</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### Analyseområde

Denne objekttype definerer ..

Geometri:<br />Elementtype: feature<br />Type: geometry<br />Lagrings-CRS:<br />• <a href="http://www.opengis.net/def/crs/EPSG/0/4258"><http://www.opengis.net/def/crs/EPSG/0/4258></a><br />Koordinatreferansesystem (crs):<br />• <a href="http://www.opengis.net/def/crs/EPSG/0/4258"><http://www.opengis.net/def/crs/EPSG/0/4258></a>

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
      <td>geometry</td>
      <td>Elementtype: feature<br />OGC-rolle: primary-geometry</td>
      <td>geometry</td>
      <td></td>
    </tr>
    <tr>
      <td>objid</td>
      <td>Intern ID</td>
      <td>integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kommunenavn</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kommunenummer</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>fylkesnavn</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>fylkesnummer</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td></td>
      <td>date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>publiseringsdato</td>
      <td></td>
      <td>date</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>rapportdato</td>
      <td></td>
      <td>date</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>rapportnummer</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>lokalid</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>navnerom</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>datauttaksdato</td>
      <td></td>
      <td>date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>analyseomradenummer</td>
      <td></td>
      <td>integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdragsgiver</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>utforende</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>uavhengigkvalitetssikring</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>prosjekttype</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>vurdertskredsannsynlighet</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>rapportnavn</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>rapporturl</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### Påvirkningsområde

Geometri:<br />Elementtype: feature<br />Type: geometry<br />Lagrings-CRS:<br />• <a href="http://www.opengis.net/def/crs/EPSG/0/4258"><http://www.opengis.net/def/crs/EPSG/0/4258></a><br />Koordinatreferansesystem (crs):<br />• <a href="http://www.opengis.net/def/crs/EPSG/0/4258"><http://www.opengis.net/def/crs/EPSG/0/4258></a>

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
      <td>geometry</td>
      <td>Elementtype: feature<br />OGC-rolle: primary-geometry</td>
      <td>geometry</td>
      <td></td>
    </tr>
    <tr>
      <td>objid</td>
      <td></td>
      <td>integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kommunenavn</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kommunenummer</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>fylkesnavn</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>fylkesnummer</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td></td>
      <td>date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>publiseringsdato</td>
      <td></td>
      <td>date</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>rapportdato</td>
      <td></td>
      <td>date</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>rapportnummer</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>analyseomradeid_<wbr />lokalid</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>analyseomradeid_<wbr />navnerom</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>datauttaksdato</td>
      <td></td>
      <td>date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>utforende</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>rapporturl</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>pavirkningsomradeid_<wbr />lokalid</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>pavirkningsomradeid_<wbr />navnerom</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### Skreddimensjonerende

Geometri:<br />Elementtype: feature<br />Type: geometry<br />Lagrings-CRS:<br />• <a href="http://www.opengis.net/def/crs/EPSG/0/4258"><http://www.opengis.net/def/crs/EPSG/0/4258></a><br />Koordinatreferansesystem (crs):<br />• <a href="http://www.opengis.net/def/crs/EPSG/0/4258"><http://www.opengis.net/def/crs/EPSG/0/4258></a>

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
      <td>geometry</td>
      <td>Elementtype: feature<br />OGC-rolle: primary-geometry</td>
      <td>geometry</td>
      <td></td>
    </tr>
    <tr>
      <td>objid</td>
      <td></td>
      <td>integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kommunenavn</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kommunenummer</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>fylkesnavn</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>fylkesnummer</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td></td>
      <td>date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>publiseringsdato</td>
      <td></td>
      <td>date</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>rapportdato</td>
      <td></td>
      <td>date</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>rapportnummer</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>analyseomradeid_<wbr />lokalid</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>analyseomradeid_<wbr />navnerom</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>datauttaksdato</td>
      <td></td>
      <td>date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>skreddimensjonerendeid_<wbr />lokalid</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>skreddimensjonerendeid_<wbr />navnerom</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>skredtype</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>hensyntilskog</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### Skredfaresone

Geometri:<br />Elementtype: feature<br />Type: geometry<br />Lagrings-CRS:<br />• <a href="http://www.opengis.net/def/crs/EPSG/0/4258"><http://www.opengis.net/def/crs/EPSG/0/4258></a><br />Koordinatreferansesystem (crs):<br />• <a href="http://www.opengis.net/def/crs/EPSG/0/4258"><http://www.opengis.net/def/crs/EPSG/0/4258></a>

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
      <td>geometry</td>
      <td>Elementtype: feature<br />OGC-rolle: primary-geometry</td>
      <td>geometry</td>
      <td></td>
    </tr>
    <tr>
      <td>objid</td>
      <td></td>
      <td>integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kommunenavn</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kommunenummer</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>fylkesnavn</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>fylkesnummer</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td></td>
      <td>date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>publiseringsdato</td>
      <td></td>
      <td>date</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>rapportdato</td>
      <td></td>
      <td>date</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>rapportnummer</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>analyseomradeid_<wbr />lokalid</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>analyseomradeid_<wbr />navnerom</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>datauttaksdato</td>
      <td></td>
      <td>date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>skredtype</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>skredsannsynlighet</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>skredfaresoneid_<wbr />lokalid</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>skredfaresoneid_<wbr />navnerom</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>analyseomradenummer</td>
      <td></td>
      <td>integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>hensyntilskog</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>malemetode</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>noyaktighet</td>
      <td></td>
      <td>integer</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### janei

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
      <td>identifier</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>description</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### malemetode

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
      <td>identifier</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>description</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### prosjekttype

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
      <td>identifier</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>description</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### skredsannsynlighetbrattterreng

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
      <td>identifier</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>description</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### skredtypedetaljert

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
      <td>identifier</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>description</td>
      <td></td>
      <td>string</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>
