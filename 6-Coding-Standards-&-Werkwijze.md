Deze pagina beschrijft alle afspraken, conventies en werkmethodes die ik in dit project heb gebruikt.  
Het doel is om de code:

- leesbaar  
- consistent  
- schaalbaar  
- onderhoudbaar  

te houden — ook binnen een klein, gefocust Svelte-project.

---

# Waarom duidelijke coding standards?

Dit project begon klein, maar groeide snel door:

- het werken met een enorme RDW-dataset (±16 miljoen rijen)  
- de combinatie van Svelte + D3  
- de noodzaak om data en UI te scheiden  
- de visualisatie die nauwkeurig opgebouwd moest worden  

Daarom heb ik hiervoor strakke keuzes gemaakt.  
Hieronder staan mijn regels, standaarden en voorbeelden.

---

# Arrow Functions Everywhere

Vrijwel alle functies in dit project gebruiken **arrow functions**:

- korter  
- consistenter  
- makkelijker inline te gebruiken in Svelte  
- ideaal voor callbacks (zoals `.map`, `.sort`, `.filter`)  
- minder boilerplate  

Voorbeelden:

```js
const normaliseerJaren = () => {
    const v = Number(jaarVan);
    const t = Number(jaarTot);
    return { jaarMin: Math.min(v, t), jaarMax: Math.max(v, t) };
};

const laadVerkoopData = async () => {
    loading = true;
    errorMsg = '';

    try {
        const { jaarMin, jaarMax } = normaliseerJaren();
        chinaData = await haalBevVerkoopPerJaarVoorMerk(chinaMerk, jaarMin, jaarMax);
        westData  = await haalBevVerkoopPerJaarVoorMerk(westersMerk, jaarMin, jaarMax);
    } finally {
        loading = false;
    }
};

const fetchRdwJson = async (url) => {
    const headers = APP_TOKEN ? { 'X-App-Token': APP_TOKEN } : {};

    const res = await fetch(url.toString(), { headers });

    if (!res.ok) {
        const text = await res.text().catch(() => '');
        throw new Error(`HTTP ${res.status}: ${text}`);
    }

    return res.json();
};
```

CamelCase Voor Alles

Alle variabelen en functies gebruiken camelCase:

- chinaMerk

- westersMerk

- laadVerkoopData

- normaliseerJaren

- verkoopPerJaar

- fetchRdwJson

Voordelen:

- past bij JavaScript

- maakt het makkelijk voorspelbaar

- werkt perfect samen met reactive statements $: in Svelte

Zelfs Svelte props blijven in camelCase:

```
<AantallenChart {chinaData} {westData} />
```
# Geen overbodige data processing

De RDW-dataset is groot (16 miljoen rijen).
Daarom:

- filter ik altijd aan de bron (via SoQL)

- hou ik het ingestroomde datavolume klein

- structureer ik het resultaat direct in een nette shape
````json 
{
  merk: 'BYD',
  merkNetjes: 'BYD',
  jaarVan: 2020,
  jaarTot: 2025,
  totaalEVs: 15423,
  verkoopPerJaar: [
    { jaar: 2020, aantal: 123 },
    { jaar: 2021, aantal: 842 },
    ...
  ]
}
```
#Clean UI Code

Voor Svelte volg ik drie regels:

1. Geen inline styles

Alles via classes.

2. Niet te veel nested elementen

Maximaal één of twee niveaus nesting.

3. Reactivity alleen waar nodig

Geen $: spam — alleen gebruiken waar het waarde heeft.

```svelte 
{#if chinaData && westData}
    <AantallenChart {chinaData} {westData} />
{:else if loading}
    <p>Data wordt geladen…</p>
{:else}
    <p>Nog geen data beschikbaar.</p>
{/if}
```


