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
Vandaag verliep erg moeizaam. het plan voor vandaag was om een filter functie te schrijven voor de bar chart die ik gister gemaakt heb. het idee van de filter functie is dat je kan kiezen of tussen het totale aantal streams of het totaal aantal verschillende luisteraars per artiest.

ik ben begonnen met een filter te bouwen die filtert op een absoluut getal. Ik ging er ervan uit dat de onderstaande code ervoor zou zorgen dat wanneer je op de filter drukt, je de artiest zou zien die 540850211 aantal totale streams heeft. Helaas was dit niet het geval.
``` js
const filtered_data = data.filter(d => +d.playcount === '540850211')
```
Na lang lopen kloten ben ik naar Vincent gegaan om te vragen wat er nou mis was met mijn code. Vincent had er ook erg veel moeite mee en kwam er niet snel uit. Hij gaf uiteindelijk als tip mee dat ik de _update_ functie toe pas op een niet bestaand object. Het probleem zat hem uiteindelijk in het ophalen van de data. 
```js
d3.json(
	'http://ws.audioscrobbler.com/2.0/?method=chart.gettopartists&limit=10&api_key=05064fdc55f8c3320ca9ed2c12ae1fa4&artist?&format=json'
).then(json => {
	data = json

	update(data)
})
```
Ik heb dit opgelost door het pad van de json file aan te passen.
``` js
data = json.artists.artist
```

## Dag 4 (11/11/21):
Robert begon vandaag de dag met een presentatie over Transities. Na de uitleg ben ik gelijk begonnen met toepassen van transities op mijn bar chart. Hier onder zie je een voorbeeld van wat ik heb toe gepast. De transition wordt in het onderstaande voorbeeld alleen toegepast op de x as. Dit komt doordat de transition wordt toegepast op de attributes die na de transition declaration staan. En in dit geval is dat alleen de X as. Dit heb ik expres gedaan omdat ik het er zo mooier uit vind zien.
```js
rect
.attr('width', d => yscale(d.name))
.transition()
.duration(800)
.ease(d3.easePoly)
.delay((d, i) => {
	return i * 200
})
.attr('width', d => xscale(d.playcount))
```
Nu ik het voor elkaar heb gekregen om de vormen mooi te laten animeren, wil ik ook dat de waardes van de x en de y as mee animeren. Met de onderstaande code zorg ik ervoor dat ik de x en de y as een transitie hebben. Ik heb ze de zelfde value's mee gegeven, zodat ze tegelijk verlopen met de vormen
``` js
g_xaxis.transition().duration(800).ease(d3.easePoly).call(xaxis)
g_yaxis.transition().duration(800).ease(d3.easePoly).call(yaxis)
```
Het is me ook gelukt om de filter functie te maken. In de onderstaande code geef ik aan welke data de functie moet halen uit de Json. Omdat ik drie filters heb, heb ik deze functie drie keer in mijn code staan. Ze hebben alle drie natuurlijk wel andere waardes.
```js
function average(data) {
data.sort(function (a, b) {
	return b.playcount / b.listeners - a.playcount / a.listeners
})
xscale.domain([0, d3.max(data, d => +d.playcount / d.listeners)])
yscale.domain(data.map(d => d.name))
g_xaxis.transition().duration(800).ease(d3.easePoly).call(xaxis)
g_yaxis.transition().duration(800).ease(d3.easePoly).call(yaxis)
const rect = g
	.selectAll('rect')
	.data(data, d => d.name)
	.join(
		enter => {
			const rect_enter = enter.append('rect').attr('x', 0)
			rect_enter.append('title')
			return rect_enter
		},
		update => update,
		exit => exit.remove()
	)
rect.attr('height', yscale.bandwidth())
	.transition()
	.duration(800)
	.ease(d3.easePoly)
	.attr('y', d => yscale(d.name))
	.attr('width', d => xscale(d.playcount / d.listeners))
}
```
Hier onder geef ik aan dat er tijdens een _on change_ event andere data moet weergegeven worden. Iedere _on change_ functie is gekoppeld aan een radio button. Deze functie heb ik ook helaas drie keer moeten schrijven. Ik ben mij ervan bewust dat dit niet functional programming is en dat ik dit in de aankomende dagen nog moet aanpassen.
```js
d3.select('#average').on('change', function () {
	const checked = d3.select(this).property('checked')
	if (checked === true) {
		average(data) 
	} else {
		update(data) 
	}
})
```
De code die ik gisteren en vandaag heb geschreven doet in grote lijnen wat ik het wil. Er wordt een bar chart weergegeven met de drie verschillende filter opties en een mooie transitie. De aankomende dagen rest mij de code om te zetten naar  functional programming. Ik heb nu heel veel en relatief 'lelijke' code geschreven. Mijn doel is om de code die ik nu heb om te zetten naar minder regels code. Hoe ik dat ga doen weet ik op het moment nog niet, maar daar ga ik de aankomende dagen achter komen.

## Dag 5 (12/11/21):
Zoals gepland ben ik de dag begonnen met mijn code meer functional te schrijven. In eerste instantie had ik drie verschillende _on change_ statements die alle drie hetzelfde deden. Ik heb nu een _on change_ functie die met een if else statement drie verschillende data ophaalt. Ieder datapunt staat weer gelinkt met een radio button, zodat die data wordt weergegeven wanneer je op een radio button klikt.
Danny heeft mij hierop gewezen, Thanks Danny!
```js
d3.selectAll('#filter').on('change', function () {
	const checked = d3.select(this).property('checked')
	if (checked === true) {
		if (d3.select(this).node().value === 'streams') {
			update(data)
		}
		if (d3.select(this).node().value === 'listeners') {
			filtered_data(data)
		}
		if (d3.select(this).node().value === 'average') {
			average(data)
		}
	} else {
		update(data)
	}
})
```
Nadat ik mijn code weer een stukje meer functional had gemaakt, gaf Suwi een mini lecture over D3. Daarin behandelde hij ook kort de mouseOver en de mouseExist statements. Met deze methodes kan je ervoor zorgen dat wanneer je over een bar  hovert, de specifieke data van die bar wordt weergegeven. Dit leek mij een waardevolle toevoeging, dus ben ik na de mini lecture gaan proberen om het op mijn eigen code toe te passen.

Zoals je in de onderstaande foto kan zien is het mij nog niet gelukt om dit voor elkaar te krijgen. Ik krijg wel een oppervlakte te zien, alleen is het me nog niet gelukt om de data daar aan mee te geven. Ik ben van plan om maandag hiermee verder te gaan.
![hover state](https://github.com/samclarkb/Frontend-Data/blob/main/images/hoverState.png)

Er was vandaag geen leraar aanwezig. Dit maakte het extra moeilijk om de problemen die we hadden op te lossen. Dit resulteerde erin dat we eerder naar huis zijn gegaan dan normaal. Gelukkig hebben we volgende week nog de hele week om aan onze code te werken.

## Dag 6 (15/11/21):
Na een extra, te vergeefse poging, in het weekend om de tooltip werkend te krijgen, ben ik maandagochtend gelijk naar de docenten gelopen om hulp te vragen. In eerste instantie liep ik naar Vincent met de vraag of hij wist wat er fout ging. Hier kwamen we samen niet uit, dus hebben we vervolgens Suwi om hulp gevraagd. Ik heb een hele lange tijd met Suwi gezeten, maar uiteindelijk is het gelukt om het voor elkaar te krijgen.

De onderstaande code is één van de vele manieren die ik heb uitgeprobeerd om mijn code werkend te krijgen.
```js
function onMouseOver(d, i) {
	d3.select(this).attr('class', 'highlight')
	d3.select('#tooltip').select('#value').text(i.value)
	d3.select('#tooltip').classed('hidden', false)
}

function onMouseOut(d, i) {
	d3.select(this).attr('class', 'bar')
	d3.select('#tooltip').classed('hidden', true)
}
```
Het voornaamste probleem was dat ik een tweede value was vergeten mee te geven binnen de parameters van de mouseOver function. Blijkbaar is de eerste value binnen de parameter het mouseOver object. Dit object beschikt over data die de activiteiten van de muis betreft. Denk bijvoorbeeld aan de X en de Y as van de muis. Maar om toegang te krijgen tot mijn dataset moet ik dus een tweede value binnen de parameter meegeven en dat wist ik niet. In de onderstaande code zie je hoe ik het heb opgelost.

```js
function onMouseOver(d, data) {
	let toolTipValue

	if (selection === 'average') {
		toolTipValue = data.playcount / data.listeners
	} else {
		toolTipValue = data[selection]
	}

	d3.select(this).attr('class', 'highlight')
	d3.select('#tooltip').classed('hidden', false)
	d3.select('#name').text(`${data.name} heeft `)
	d3.select('#value').text(`${Math.round(toolTipValue)} aantal streams `)
}
```




De onderstaande code zorgt ervoor dat de pop up, met daarin de data, meebeweegt met mijn muis. clientX en clientY zijn beide properties in het, in dit geval, mouseMove object. clientX laat zien wat de coördinaat van de X as is en clientY laat zien wat de coördinaat van de Y as is. En met mousemove zorg je ervoor dat de locatie van de muis constant up to date is. In eerste instantie gebruikte ik mouseOver, maar mouseOver geeft slechts de coördinaten van de eerste aanraking tussen de muis en de rectangle.
``` js
.on('mousemove', onMouseOver) // Mousemove returnt constant de coördinaten van de muis

const xPosition = d.clientX
const yPosition = d.clientY

d3.select('#tooltip')
	.style('left', xPosition + 'px')
	.style('top', yPosition + 'px')
```

De aankomende dagen staan in het teken van het refacteren van mijn code. Mijn code is nu erg lang en het heeft vrij weinig te maken met functional programming. 

## Dag 7 (16/11/21):
Tot mijn teleurstelling was er vandaag geen leraar aanwezig vandaag op school. Toch heb ik besloten om naar school te gaan om daar verder te werken aan mijn project. Ik ben begonnen met het ervoor zorgen dat de tekst binnen de pop up dynamisch is. Ik wilde voor iedere filter een apart stukje tekst hebben. de onderstaande code heb ik toegepast om dit voor elkaar te krijgen.
```js
if (selection === 'playcount') {
		d3.select('#value').text(`${(toolTipValue)} totaal aantal streams `)
	}
	if (selection === 'listeners') {
		d3.select('#value').text(`${(toolTipValue)} aantal verschillende luisteraars `)
	}
	if (selection === 'average') {
		d3.select('#value').text(
			`${Math.round(toolTipValue)} gemiddeld aantal streams per luisteraar`
		)
	}
```

Hierna ben ik begonnen met het refacteren. Waar ik eerst per filter één lange update functie had staan, heb ik nu maar één update functie staan met verschillende if else statements. Dit zorgt ervoor dat mijn code korter en overzichtelijker is.
```js
if (type === 'playcount') {
		rect.attr('width', d => xscale(d.playcount))
	}
	if (type === 'listeners') {
		rect.attr('width', d => xscale(d.listeners))
	}
	if (type === 'average') {
		rect.attr('width', d => xscale(d.playcount / d.listeners))
	} else {
		rect.attr('width', d => xscale(d.playcount))
	}
```
Na het refacteren was ik in eerste instantie opgelucht dat alles het nog deed. Maar het viel me al snel op dat de _listeners_ filter niet meer werd geupdatet. Ik heb echt van alles geprobeerd, maar het is me helaas niet gelukt om dit vandaag op te lossen. Morgen ga ik begin van de dag gelijk naar een leraar toe om hulp te vragen.

Tijdens het reafcteren kwam ik erachter dat ik erg weinig code comments had geschreven. Dit zorgde ervoor dat zelfs ik af en toe de weg binnen mijn eigen code kwijt was. Toen ik dit merkte ben ik gelijk code comments gaan toevoegen. Ik heb ervoor gekozen om ze in het Nederlands te schrijven, zodat ik het beter snap. Tijdens het schrijven van de code comments heb ik ook alle functions vertaald naar het Nederlands om mijn code zo consistent mogelijk te houden.

## Dag 8 (17/11/21):
Ik ben begin de dag gelijk naar Suwi gegaan om hulp te vragen. Suwi wist het probleem gelukkig al snel op te lossen. Mijn if else statements betreffen allemaal vier uitkomsten. Bij de eerste drie uitkomsten schreef ik een if voor de uitkomst en bij de laatste zette ik else voor de uitkomst. Suwi vertelde dat ik de middelste twee moest vervangen door else if, omdat ze anders niet correct worden uitgevoerd. Als je meerdere if statements onder elkaar zet voert Javascript de laatste uit. Bij else if is dit niet het geval.

```js
if (type === 'playcount') {
	xscale.domain([0, d3.max(data, d => +d.playcount)])
} else if (type === 'listeners') {
	xscale.domain([0, d3.max(data, d => +d.listeners)])
} else if (type === 'average') {
	xscale.domain([0, d3.max(data, d => +d.playcount / d.listeners)])
} else {
	xscale.domain([0, d3.max(data, d => +d.playcount)])
}
```

Omdat de beoordelingsgesprekken al overmorgen zijn, heb ik mijn code vandaag goed doorgenomen zodat ik het goed kan uitleggen tijdens de beoordelingsgesprekken. Aan het einde van de dag heb ik mijn evaluatie betreft het vak geschreven. En ik heb deze avond nog mijn notities verder uitgewerkt. Hier beschrijf ik kort wat ik over D3.js heb geleerd.

## Dag 9 (18/11/21):
Ik heb vandaag alle puntjes op de i gezet. Ik heb mijn code consistent gemaakt door overal arrow functions te schrijven i.p.v. reguliere functions. Ik vond dit wel zo netjes omdat ik ook gebruik maak van let en const. Ik heb ook nog een beetje gewerkt aan functional programming. Ik heb mijn functies nu opgedeeld in aparte compartimenten, en deze losse functies roep ik dan weer aan in één update functie.

Ik ben tevreden over wat ik heb geleerd en gemaakt de afgelopen twee weken en ik kijk met een goed gevoel naar morgen. 