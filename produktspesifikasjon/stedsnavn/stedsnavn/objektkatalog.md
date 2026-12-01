### Datamodell

**Kilde:** [JSON Schema](inputs/stedsnavn/stedsnavn.feature_types.json)





<a href="stedsnavn_feature_catalogue.png" title="Klikk for stor visning"><img src="stedsnavn_feature_catalogue.png" alt="Datamodell Stedsnavn" style="max-width: 100%; height: auto;" /></a>

#### Sted

Geografisk avgrenset område, objekt eller lokalitet som har ett eller flere stedsnavn registrert i Sentralt stedsnavnregister (SSR).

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
      <td>stedsnummer</td>
      <td>Unik og varig identifikator for stedet i Sentralt stedsnavnregister (SSR). Nummeret endres ikke selv om navn eller posisjon endres.</td>
      <td>Integer</td>
      <td>1</td>
    </tr>
    <tr>
      <td>posisjon</td>
      <td>Representativt punkt som angir hvor stedet ligger, og hvor stedsnavnet plasseres. For utstrakte steder (f.eks. fjellområder, innsjøer eller elver) er punktet et representativt punkt, ikke en eksakt avgrensning.</td>
      <td>GM_<wbr />Point</td>
      <td>1</td>
    </tr>
    <tr>
      <td>navneobjekttype</td>
      <td>Angir hva slags sted navnet knytter seg til, for eksempel by, gård, fjell, innsjø eller elv. Bestemmer også hvordan navnet kan presenteres i kart.</td>
      <td><a href="#kodeliste-navneobjekttype">Navneobjekttype</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>kommunenummer</td>
      <td>nummerering av kommuner i henhold til SSB sin offisielle liste Merknad: Det presiseres at kommune alltid skal ha 4 siffer, dvs. eventuelt med ledende null. Kommune benyttes for kopling mot en rekke andre registre som også benytter 4 siffer.</td>
      <td><a href="#kodeliste-kommunenummer">Kommunenummer</a><br />(kodeliste)</td>
      <td>1..*</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>Tidspunkt for siste endring av stedet eller noen av stedsnavnene i SSR.</td>
      <td>Date<wbr />Time</td>
      <td>1</td>
    </tr>
    <tr>
      <td>stedsnavn</td>
      <td>Navn som er knyttet til stedet. Et sted kan ha flere navn, for eksempel på norsk, samisk og kvensk, eller et hovednavn og ett eller flere sidenavn.</td>
      <td>Stedsnavn<br />(datatype)</td>
      <td>1..*</td>
    </tr>
    <tr>
      <td>- komplettskrivemåte</td>
      <td>Stedsnavnet slik det skal skrives, i den prioriterte (vedtatte eller godkjente) skrivemåten. Eksempel: «Galdhøpiggen».</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- språk</td>
      <td>Språket navnet tilhører. Stedsnavnloven gir særskilt vern for norske, samiske og kvenske stedsnavn.</td>
      <td><a href="#kodeliste-språk">Språk</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnestatus</td>
      <td>Angir navnets rolle for stedet, for eksempel om det er hovednavnet, et sidenavn eller et historisk navn.</td>
      <td><a href="#kodeliste-navnestatus">Navnestatus</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- skrivemåtestatus</td>
      <td>Angir den formelle statusen til skrivemåten etter stedsnavnloven, for eksempel om den er vedtatt, godkjent eller under behandling.</td>
      <td><a href="#kodeliste-skrivemåtestatus">Skrivemåtestatus</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
  </tbody>
</table>

### Kodelister

#### <a id="kodeliste-navneobjekttype"></a>«CodeList» Navneobjekttype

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
      <td>by</td>
      <td>By</td>
      <td></td>
    </tr>
    <tr>
      <td>tettsted</td>
      <td>Tettsted</td>
      <td></td>
    </tr>
    <tr>
      <td>gard</td>
      <td>Gård</td>
      <td></td>
    </tr>
    <tr>
      <td>fjell</td>
      <td>Fjell</td>
      <td></td>
    </tr>
    <tr>
      <td>innsjø</td>
      <td>Innsjø</td>
      <td></td>
    </tr>
    <tr>
      <td>elv</td>
      <td>Elv</td>
      <td></td>
    </tr>
    <tr>
      <td>øy</td>
      <td>Øy</td>
      <td></td>
    </tr>
    <tr>
      <td>vik</td>
      <td>Vik</td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-kommunenummer"></a>«CodeList» Kommunenummer

**Definisjon:** Nummerering av kommuner i henhold til SSB sin offisielle liste Merknad: Inneholder fremtidige, gyldige og utgåtte kommunenummer. Det presiseres at kommune alltid skal ha 4 sifre, dvs. eventuelt med ledende null. Kommune benyttes for kopling mot en rekke andre registre som også benytter 4 sifre.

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

#### <a id="kodeliste-språk"></a>«CodeList» Språk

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
      <td>nor</td>
      <td>Norsk</td>
      <td></td>
    </tr>
    <tr>
      <td>sme</td>
      <td>Nordsamisk</td>
      <td></td>
    </tr>
    <tr>
      <td>smj</td>
      <td>Lulesamisk</td>
      <td></td>
    </tr>
    <tr>
      <td>sma</td>
      <td>Sørsamisk</td>
      <td></td>
    </tr>
    <tr>
      <td>sms</td>
      <td>Skoltesamisk</td>
      <td></td>
    </tr>
    <tr>
      <td>fkv</td>
      <td>Kvensk</td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-navnestatus"></a>«CodeList» Navnestatus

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
      <td>hovednavn</td>
      <td>Hovednavn</td>
      <td></td>
    </tr>
    <tr>
      <td>sidenavn</td>
      <td>Sidenavn</td>
      <td></td>
    </tr>
    <tr>
      <td>undernavn</td>
      <td>Undernavn</td>
      <td></td>
    </tr>
    <tr>
      <td>historisk</td>
      <td>Historisk</td>
      <td></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-skrivemåtestatus"></a>«CodeList» Skrivemåtestatus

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
      <td>vedtatt</td>
      <td>Vedtatt</td>
      <td></td>
    </tr>
    <tr>
      <td>godkjent</td>
      <td>Godkjent</td>
      <td></td>
    </tr>
    <tr>
      <td>samlevedtak</td>
      <td>Samlevedtak</td>
      <td></td>
    </tr>
    <tr>
      <td>uvurdert</td>
      <td>Uvurdert</td>
      <td></td>
    </tr>
    <tr>
      <td>avslått</td>
      <td>Avslått</td>
      <td></td>
    </tr>
  </tbody>
</table>
