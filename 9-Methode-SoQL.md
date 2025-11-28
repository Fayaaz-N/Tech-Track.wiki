# Hoe heb ik geleerd te werken met SoQL?
## De opdracht en het probleem.
### Wat dacht ik?
Voor mijn eindopdracht heb ik een visualisatie gemaakt met Svelte en d3. Ik heb daarbij gekozen voor de open API van de RDW. Ik heb een simpele fetch geschreven op basis van de request url van de api.

Samen met mijn buddy ChatGPT heb ik een eerste fetch request geschreven om te kijken wat er binnen kwam. en die zag er zo uit. 

```html 
<!doctype html>
<html>
<body>
<ul id="list"></ul>
<script>
(async () => {
  const url = new URL('https://opendata.rdw.nl/resource/m9d7-ebf2.json');    
  // Pak een klein setje om te beginnen
  url.searchParams.set('$limit', '10');  <--- Hoeveel wil ik er laten zien aan de gebruiker? 
  // optioneel: sorteren
  url.searchParams.set('$order', 'kenteken'); <-- Sorteer ze op kenteken, begin bij 0.

// Output van Fetch URL is dan: https://opendata.rdw.nl/resource/m9d7-ebf2.json?$limit=10&$order=kenteken

  try {
    const res = await fetch(url);
    if (!res.ok) throw new Error('HTTP ' + res.status);
    const data = await res.json();
    // Laat iets simpels zien op de pagina
    const ul = document.getElementById('list');
    ul.innerHTML = data.map(r => `
      <li>
        <strong>${r.kenteken ?? '-'}</strong>
        — ${r.merk ?? '-'} ${r.handelsbenaming ?? '-'}
      </li>
    `).join('');
    console.log('RDW rows:', data);
  } catch (err) {
    console.error(err);
  }
})();
</script>
</body>
</html>
```
Dit was leuk en gaf mij 10 regels 
Dit is een database die bestaat uit ongeveer 16 miljoen regels aan voertuigen. Deze data is natuurlijk loodzwaar om in te laden. Ik heb een manier nodig om alleen de data die ik nodig heb op te halen om dat proces te verkorten. Hierbij komt SoQL kijken. 

## Data fetchen met SoQL
### Kennismaken met SoQL
Op de documentatie pagina van de RDW API word er uitgelegd dat er met SoQL gewerkt word. Dit is voor mij helemaal nieuw. SoQL ofterwel Salesforce Object Query Language komt een beetje overeen met SQL requests.Ik heb hier een voorbeeld van [Apex Hours Cheat sheet](https://www.apexhours.com/soql-cheat-sheet/)

<figure class="wp-block-table is-style-stripes"><table style="border-width:2px"><tbody style=""><tr><td><strong>Command</strong></td><td><strong>Description</strong></td><td><strong>Example</strong></td></tr><tr><td>SELECT</td><td>SELECT identifies the columns to be displayed.<br></td><td><em><strong>Exp</strong>: Get data from the Account object.</em><br><br><strong>SELECT</strong> AccountNumber, Unique_ID__c, BillingCity <br><strong>FROM</strong> Account</td></tr><tr><td>FROM</td><td>FROM identifies the table containing those columns.</td><td><strong>SELECT</strong> AccountNumber, Name<br><strong>FROM</strong> Account</td></tr></tbody></table></figure>

Hiermee kan je gericht zoeken naar de data die je nodig hebt. 

### Hoe werkt het fetchen? 

Om te beginnen maak je een app token aan omdat je nu meer data gaat ophalen. Deze state je in je bestand.

``` js
// App token om meer data te mogen opvragen (optioneel)
const APP_TOKEN = import.meta.env?.VITE_RDW_APP_TOKEN || null;

// Basis RDW endpoints
const RDW_VEHICLES_URL = 'https://opendata.rdw.nl/resource/m9d7-ebf2.json';
const RDW_FUEL_URL = 'https://opendata.rdw.nl/resource/8ys7-d773.json';
const MIN_JAAR_DEFAULT = 2020; <-- De trend van Chinese EV's was pas vanaf 2020 ongeveer

```

Nu maak ik de filters op voor de type auto's en bouwjaren.
```js

const haalVoertuigenVoorMerkEnJaren = async (merk, jaarVan, jaarTot) => { <- vangt hier de input op
    const normVan = Math.max(MIN_JAAR_DEFAULT, Number(jaarVan));
    const normTot = Number(jaarTot);

    const whereParts = [
        "voertuigsoort = 'Personenauto'", <-- zorgt er voor dat je alleen personenautos pakt.
        maakMerkWhere(merk)  <-- haalt alle merken 
    ];

    const jaarWhere = maakJaarWhere(normVan, normTot); <-- pakt hier de jaren die je nodig hebt
    if (jaarWhere) {
        whereParts.push(jaarWhere); < -- voegt toe aan whereParts 

 
    }
```

Nu heb ik deze eerste filters en kan ik er wat mee ['persoonauto, 2020, 2025] doen straks

Ik ga nu de fetchURL opstellen. 
```js 
    const params = new URLSearchParams({
        $select: 'kenteken, merk, datum_eerste_toelating', <-- Selecteer de rows die je wilt laten zien/ophalen. zie Documentatie API voor alle parameters
        $where: whereParts.join(' AND '), <-- voeg deze calls toe aan je url 
        $limit: '5000' // veiligheidslimiet zodat je niet direct een paar miljoen regels laat zien
    });
```

Voorbeeld van hoe de fetch URL er nu uit gaat zien: 

https://opendata.rdw.nl/resource/m9d7-ebf2.json?$select=kenteken%2C+merk%2C+datum_eerste_toelating&$where=voertuigsoort+%3D+%27Personenauto%27+AND+upper(merk)+%3D+%27AUDI%27+AND+datum_eerste_toelating+between+%272020-01-01%27+and+%272025-12-31%27&$limit=5000

En in SoQL zou dit dan zijn bijvoorbeeld als ik Audi zou kiezen: 

SELECT
  kenteken,
  merk,
  datum_eerste_toelating
FROM
  m9d7-ebf2
WHERE
  voertuigsoort = 'Personenauto'
  AND upper(merk) = 'AUDI'
  AND datum_eerste_toelating BETWEEN '2020-01-01' AND '2025-12-31'
ORDER BY
  datum_eerste_toelating
LIMIT 5000 <-- haal er max 5000 op

Nu kan ik deze rauwe SoQL omzetten naar data waar ik iets mee kan
```js
    const data = await fetchRdwJson(`${RDW_VEHICLES_URL}?${params}`);

    // we voegen alvast het jaar toe, dan kunnen we later makkelijk aggregeren
    return (data || [])
        .map((v) => ({
            kenteken: v.kenteken,
            merk: v.merk,
            jaar: bepaalJaar(v.datum_eerste_toelating)
        }))
        .filter((v) => v.kenteken && v.jaar != null);
};
```

Nu heb ik mijn gefilterde data 

```js
[
  { kenteken: 'JX445P', merk: 'AUDI', jaar: 2021 },
  { kenteken: 'KZ123L', merk: 'AUDI', jaar: 2020 },
  { kenteken: 'TR678B', merk: 'AUDI', jaar: 2023 }
  // ...
]
```

## Wat kan je nog meer met SoQL?
Je kan makkelijk rekenen met SoQL. Dat komt van de Winkel gerichte aanpak die ze gebruiken. Om bijvoorbeeld makkelijk te rekenen heb je verschillende calls die je kan gebruiken:

<figure class="wp-block-table is-style-stripes"><table><tbody style=""><tr><td><strong>Command</strong></td><td><strong>Description</strong></td><td><strong>Example</strong></td></tr><tr><td>COUNT()</td><td>Count the number of records</td><td><strong>SELECT</strong> <strong>count</strong>() <strong>FROM</strong> Account</td></tr><tr><td>MIN()</td><td>Returns the minimum value of a field</td><td><strong>SELECT</strong> <strong>MIN</strong>(Amount) <strong>FROM</strong> Opportunity</td></tr><tr><td>MAX()</td><td>to get the maximum value of a field</td><td><strong>SELECT</strong> <strong>MAX</strong>(Amount) <strong>FROM</strong> Opportunity</td></tr><tr><td>SUM()</td><td>Returns the total sum of a numeric field</td><td><strong>SELECT</strong> <strong>SUM</strong>(Amount) <strong>FROM</strong> Opportunity</td></tr><tr><td>AVG()</td><td>it will return the average value of a numeric field.</td><td><strong>SELECT</strong> <strong>AVG</strong>(Amount) <strong>FROM</strong> Opportunity</td></tr></tbody></table></figure>

Ook kan je makkelijk filteren op datums namelijk zo:

<figure class="wp-block-table is-style-stripes"><table><tbody style=""><tr><td>Command</td><td>Description</td><td>Example</td></tr><tr><td>TODAY</td><td>Starts at 12:00:00 AM on the current day and continues for 24 hours.</td><td>SELECT Id FROM Account WHERE CreatedDate &gt; TODAY</td></tr><tr><td>YESTERDAY</td><td>Day before the current day and continues for 24 hours</td><td>SELECT Id FROM Account WHERE CreatedDate = YESTERDAY</td></tr><tr><td>TOMORROW</td><td><span style="color: rgb(24, 24, 24); font-family: &quot;Salesforce Sans&quot;, system-ui, -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, &quot;Helvetica Neue&quot;, Arial, &quot;Noto Sans&quot;, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;, &quot;Noto Color Emoji&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: left; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; display: inline !important; float: none;">Day after the current day and continues for 24 hours</span></td><td>SELECT Id FROM Account WHERE CreatedDate = TOMORROW</td></tr><tr><td>THIS_WEEK</td><td>first day of the current week and continues for seven days</td><td>SELECT Id FROM Account WHERE CreatedDate &lt; THIS_WEEK</td></tr><tr><td>LAST_90_DAYS</td><td>90 days before the current day and continues up to the current second</td><td>SELECT Id FROM Account WHERE CreatedDate = LAST_90_DAYS</td></tr><tr><td>LAST_MONTH</td><td>the first day of the current month and continues for all the days of that month</td><td>SELECT Id FROM Account WHERE CreatedDate = LAST_MONTH</td></tr><tr><td>THIS_YEAR</td><td>January 1 of the current year and continues through the end of December 31 of the current year</td><td>SELECT Id FROM Account WHERE CreatedDate = THIS_YEAR</td></tr></tbody></table></figure>


##Wat vond ik van SoQL 
Ik vond het een fijne tool om mee te werken. Ik heb al eens met SQL gewerkt dus deze manier van data ophalen kwam mij wel bekend voor. Ik heb hier zeker wat aan gehad tijdens het maken van mijn opdracht. Ik hoop dat je genoten hebt van mijn onderzoek. Ja dit heb ik helemaal zelf allemaal getypt en uitgelegd. :) 



Bronnen:
[Documentatie API](https://dev.socrata.com/foundry/opendata.rdw.nl/m9d7-ebf2)
[Apex Hours Cheat sheet](https://www.apexhours.com/soql-cheat-sheet/) 