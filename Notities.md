## D3
D3 (Data-Driven Documents or D3.js) is een Javascript library die het mogelijk maakt om data visualisaties te maken. D3 maakt het mogelijk om svg bestanden te renderen op basis van een dataset op een webpagina. Om gebruik te kunnen maken van D3.js moet je een bepaalde link in de _head_ van de HTML zetten, deze ziet er als volgt uit: ``` <script src="http://d3js.org/d3.v7.min.js"></script> ```.

Simpel voorbeeld van D3.js:
```js 
d3.select('div') // Selecteert een div uit de HTML
  .selectAll('p') // Selecteert alle p's binnen de div
  .data([1, 2, 3]) // Hier maak je de verbinding met de data
  .enter() // Hier kan je definiëren wat er met de data moet gebeuren
  .append('p') // Maak extra paragrafen aan
  .text(data => data) // Zet de data in de paragraven 
```

Met d3.select kan je ook ID's en classes aanspreken. Door een punt voor de class te zetten spreek je een class aan en door een hashtag voor het ID te zetten spreek je een ID aan. In de methode .data kun je ook een externe API meegeven.
```js
d3.select('.class')
d3.select('#ID')
```

```js
// Fictieve dataset 
const dummy_data = [
   {id: 'd1', value 10, region 'USA'}
   {id: 'd2', value 11, region 'Netherlands'}
   {id: 'd3', value 12, region 'Japan'}
   {id: 'd4', value 6, region 'China'}
]
```

```js 
d3.select('div') 
  .classed('container'. true) // hiermee refereer ik naar een CSS class die container heet
  .data(dummy_data) // maakt verbinding met de fictieve dataset
  .enter()
  .append('div')
  .attr('width', data => (data.value)) // Value refereert naar de property binnen het object 
```

De _.classed_ methode gebruik je om classes aan te spreken. Stel je hebt een CSS class gemaakt voor bijvoorbeeld een hover statement. Dan kun je deze methode gebruiken om hem aan te spreken. Door middel van true kan je de class zichtbaar maken. Je kan de class ook de value van false meegeven, hiermee zet je de class uit. Met de .attr method kan je het geselecteerde element uit de HTML stijlen. Als je bijvoorbeeld een bar chart wilt maken dan wil je dat alle 'bars' zich vormen naar bepaalde data, .attr maakt het mogelijk om dit te doen. In de bovenstaande code zie je een voorbeeld van hoe je breedte aanpast naar de data van de geselecteerde dataset.

In de bovenstaande voorbeelden wordt er een div gebruikt, maar d3.js werkt het beste een SVG. Bij een 'normaal' HTML element manipuleer je de positie met CSS door middel van bijvoorbeeld display: flex. SVG werkt anders, een SVG positioneer je door de X en de Y as in te stellen.Bij default worden SVG's op elkaar gerenderd. Dit wordt gedaan in de linker bovenhoek van het canvas. 
Dit doe je als volgt:

```js
const Xscale = d3.scaleBand().rangeRound([0, d3.max]).padding(0.1)
const Yscale = d3.scaleLinear().domain([0, d3.max])
```

Met scaleBand() zorg je ervoor dat iedere 'bar' dezelfde breedte heeft. Met rangeRound() bepaal je de range van de X as. door 0 als eerste value mee te geven zeg je dat de range bij 0 moet beginnen. Met d3.max zeg je dat, in dit geval de X as, doorloopt tot de grootste waarde uit de dataset. Mocht je de kleur van een SVG willen veranderen, dan doe je dat met Fill in plaats van background-color. Background-color werkt niet op een SVG. 

Met d3.js kun je ook transities toevoegen. Alles wat onder de .transition() method staat wordt geanimeerd. Met de duration() method kan je een bepaalde tijd aan de transitie meegeven. Je kunt ook verschillende easeings meegeven als je dat leuk vind. Zorg er wel voor dat de ease onder de transition() staat en boven het geen wat je wilt animeren.
```js
rect.transition() // rect refereert naar de 'bars' in de bar chart
	.duration(1000) // de transitie duurt één seconde
	.attr('width', d => xscale(data.value)) // transitie op de X as
	.attr('y', d => yscale(data.region)) // transitie op de Y as
```




