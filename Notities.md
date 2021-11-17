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
```

De _.classed_ methode gebruik je om classes aan te spreken. Stel je hebt een CSS class gemaakt voor bijvoorbeeld een hover statement. Dan kun je deze methode gebruiken om hem aan te spreken. Door middel van true kan je de class zichtbaar maken. Je kan de class ook de value van false meegeven, hiermee zet je de class uit.





