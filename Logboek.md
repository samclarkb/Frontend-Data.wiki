## Dag 1 (08/11/21):
Op de eerste dag ben ik gelijk begonnen aan mijn Github Repo. Ik merkte tijdens het vorige vak dat hier best veel werk/tijd in zit en je hier niet te laat mee moet beginnen. Daarom heb ik besloten om vandaag mijn Readme en mijn wiki structuur te geven. Ik heb ook mijn project gelinkt met mijn Github repository. Omdat ik goed ben beoordeeld op mijn wiki tijdens Functional Programming heb ik dezelfde structuur aangehouden.

Vincent begon de dag met een korte uitleg over SVG's. Door de vakken die ik hiervoor heb gehad op CMD, was ik was al bekend met wat een SVG is. Vincent vertelde ons dat het handig is om zelf al wat onderzoek te doen naar D3, dus dat heb ik gedaan. [Hier](https://github.com/samclarkb/Frontend-Data/wiki/Notities#d3) vind je al mijn bevindingen over D3.

## Dag 2 (09/11/21):
Vandaag was voor mij de eerste echte kennismaking van D3. Robert begon de dag met een uitleg over wat het vak Frontend-data inhoud en wat je moet weten om het vak te halen. Deze uitleg werd vervolgd door een kort en bondige uitleg over D3. Na de presentatie van Robert ben ik weer samen met Lotte gaan zitten en zijn we begonnen met volgen van de tutorial die Robert de klas had voorgeschreven.

Ik laadde alle files in, maar de grafiek werd maar niet weergegeven in de browser. Ik heb hier lang tegen aan gelopen, omdat ik ook geen error message kreeg. De reden hiervoor was dat ik de Javascript file voor de body inlaadde. 

```js
<head> 
  <script src="./test.js"></script>
</head>
```
Ik heb dit opgelost door de javascript file aan het einde van de body in te laden.

```js
<body>
  <script src="./test.js"></script>
</body>
```
Het volgende probleem waar ik tegen aanliep vandaag is dat de grafieken in de bar chart niet binnen het kader paste. Zoals je in de onderstaande afbeelding kan zien klopt de bar chart niet.
![Incorrecte versie](https://github.com/samclarkb/Frontend-Data/blob/main/images/IncorrectD3.png)
Het probleem zat hem in dat ik geen + voor d.playcount had gezet. + functioneert in D3 ongeveer hetzelfde als _Return data_. Zonder de + wordt er niks gereturnt.
```js
xscale.domain([0, d3.max(new_data.artists.artist, d => +d.playcount)])
```
![Verbeterde versie](https://github.com/samclarkb/Frontend-Data/blob/main/images/CorrectD3.png)
Door middel van de onderstaande code heb ik de data op volgorde gezet. De meeste beluisterde artiest staat bovenaan en de minst beluisterde artiest staat onderaan.
```js
new_data.artists.artist.sort(function (a, b) {
		return b.playcount - a.playcount
	})
```
![Goede volgorde](https://github.com/samclarkb/Frontend-Data/blob/main/images/volgordeD3.png)

Vandaag was een goede dag. Ik heb voor het eerst code geschreven met D3 en er staat al iets wat ik voorheen niet kon. Ik merk dat het vak Functional Programming mij erg goed heeft gedaan. Ik heb het gevoel dat ik alles nu wat sneller doorheb dan voorheen. Ik merk ook dat het zoeken op stackoverflow en google door Functional Programming een stuk smoother gaat.   Het plan voor morgen is om een filter te maken voor de grafiek.
## Dag 3 (10/11/21):

## Dag 4 (11/11/21):

## Dag 5 (12/11/21):

## Dag 6 (15/11/21):

## Dag 7 (16/11/21):

## Dag 8 (17/11/21):

## Dag 9 (18/11/21):

## Dag 10 (19/11/21):