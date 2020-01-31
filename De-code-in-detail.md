### Hier leg ik de D3.js code uit op volgorde van hoe het in het javascript bestand staat

```js
import { select, 
        json, 
        geoPath, 
        geoGilbert,
        scaleOrdinal,
        schemeRdPu
       } from 'd3';
```
Allereerst begin je met het importeren van onderdelen die jij gebruikt in D3.js. Zo weet D3.js wat hij moet hebben uit zijn library.


```js
import { feature } from 'topojson';
```
Vervolgens importeer ik ook feature uit de topojson. Dit zorgt er later voor dat er landen getekend worden in svg. Dit word niet zelf gedaan door topojson maar door de geoPath. Die weet dan waar en hoe hij de lijnen moet plaatsen. 

```js
const query = `PREFIX wgs84: <http://www.w3.org/2003/01/geo/wgs84_pos#>
	PREFIX geo: <http://www.opengis.net/ont/geosparql#>
	PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
	PREFIX gn: <http://www.geonames.org/ontology#>
	PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
	PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

	SELECT ?lat ?long ?landLabel WHERE {
 		?svcn skos:exactMatch/wgs84:lat ?lat .
 		?svcn skos:exactMatch/wgs84:long ?long .
 		?svcn skos:exactMatch/gn:parentCountry ?land .
 		?land gn:name ?landLabel .
}`

const endpoint = 'https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-13/sparql'
```
Dan maak ik een const waar mijn query in zit. Hier doe ik nog niks mee, dat komt later in de code. Ook heb ik alvast een const waar mijn endpoint aanhangt. 

```js
const svg = select('svg');
```
Dan maak ik een const waarbij ik de svg selecteer in mijn html. Zo weet D3.js waarin alles moet staan. Ik heb het voor het gemak svg genoemd zodat ik weet dat het de svg is in het html bestand. 

```js
const circleSize = 2;
```
Daarna maak ik een const die aangeeft wat de grootte van de cirkels moeten zijn als ik die laat zien op de kaart. Je hoeft niet per see dit zo te doen. Je kan die waarde ook bij de cirkels zelf aangeven maar ik had deze manier van Kris geleerd. Op deze manier weten andere mensen die jouw code gaan gebruiken wat die waardes betekenen en ik zelf vind het ook makkelijk. Zo kon ik heel snel de waardes aanpassen zonder dat ik het per ongeluk stuk maak.  

```js
const projection = geoGilbert();

const pathGenerator = geoPath().projection(projection);
```
Volgens maak ik deze twee const's. De bovenste (projection) is de vorm van de wereldkaart. Ik heb de vorm geoGilbert gekozen maar je hebt zo veel andere keuzes. Hier heb je een hele lijst met allerlei vormen: https://github.com/d3/d3-geo-projection Daaronder maak ik de pathGenerator, die zorgt ervoor dat de landen getekend worden in svg. geoPath kijkt naar de vorm van de projection en op basis van die informatie worden de lijnen gemaakt. Na geoPath vermeld ik 2 keer projection. Dit word gedaan omdat ik specifiek heb vermeld dat de projection geoGilbert moet zijn. Omdat het nu een specifieke naam heeft moet ik de huidige projection omzetten naar de specifieke projection(geoGilbert). Hier heb je meer informatie over geoPath().projection(projection) https://github.com/d3/d3-geo

```js
const tooltip = select('body').append('div').attr('class', 'toolTip');
```
Dan maak ik een const aan voor de tooltip. Op deze manier word de tooltip getoond als een div in de body en ik met de class ToolTip, de tooltip makkelijk stylen in css. Als je dit niet aangeeft weet de tooltip niet waar hij zich moet bevinden in de html en krijg je het ook nooit te zien.  

```js
const color = colorPalette();

function colorPalette() {
	return scaleOrdinal(schemeRdPu[9])
};
```
Hier word de kleuren palette aangemaakt. In de function return ik een kleuren schaal. Dit moet met scaleOrdinal omdat dit waardes terug geeft die altijd hetzelfde blijven. Dus ze geven elke keer dezelfde waarde terug voor hetzelfde "ding". schemeRdPu is het kleuren palette die ik heb uitgekozen en de 9 die erachter staat, staat voor het aantal kleuren die het moet teruggeven. Deze waarde kan je van 3 tot 9 zetten. Ik wilde de meeste kleuren eruit halen dus ik koos voor 9. Dan maak ik boven de function een const zodat ik de function kan gebruiken. 

```js
setupWorldMap();
makeWorldMap();
makeCircles();
```
Dan voordat ik de functions aanmaak roep ik ze daarboven aan. 

```js
function setupWorldMap(){
  svg
    .append('path')
    .attr('class', 'sphere')
    .attr('d', pathGenerator({ type: 'Sphere' }));
};
```
Dit is de eerste function die ik aanmaak. Zoals de function het zelf al zegt is dit de setup voor de wereldkaart. soort instellingen. Ik roep de const svg gaan en binnen de svg roep ik de path. De path geef ik een class die sphere heet. Zo kan ik het in css makkelijker stijlen. De laatste regel code had ik uit het filmpje van Curran. Hij kwam er achter dat sphere in de const pathGenerator ervoor zorgt dat je de lijnen om de wereldkaart ziet. Daarvoor moet je wel aangeven dat de type sphere is. 

```js
function makeWorldMap() {
  d3.json('https://unpkg.com/world-atlas@1.1.4/world/110m.json')
```
Dit is de tweede function en hierin maak ik daadwerkelijk de wereldkaart. Eerst laad ik een npm package in, dit is de topojson. Dit bevat data van alle landen. Als je ook in de console kijkt zijn het eigenlijk allemaal polygons met waardes ie in D3.js een vorm heeft, het land dus. 

```js
.then(data => {
    const countries = feature(data, data.objects.countries);
```
Dan maak ik een const die de data en de landen bevat uit de topojson. In de "countries" zitten alle polygons die de landen vormen dus tussen haakjes moet je nog aangeven dat het uit de topojson komt en dat het in data.objects.countries zit. Als je nu countries in de console bekijkt is de array een stuk "kleiner" er zit er minder poespas in omdat je alles behalve de landen hebt uitgefilterd. Feature is de type per item(polygon) in de array. In Geojson, wat dit uiteindelijk word, heeft altijd de type: feature. Helaas word er niet echt uitgelegd waarom dat zo is maar hier heb ik wel gevonden dat het op deze manier moet: https://www.dashingd3js.com/lessons/geojson

```js
    svg
      .selectAll('path')
```
Dan roep ik de svg aan en selecteer ik alle path's. Deze zijn er nog niet maar maak ik hieronder wel aan. 
```js
      .data(countries.features)
```
Dan geef ik aan met welke data(set) ik wil gaan werken. Ik ga werken met de data uit topojson (countries.features) en later zorgt geojson ervoor dat de kaart word gemaakt. 
```js
      .enter()
```
Dan zorgt .enter() ervoor dat alles wat nieuw is word toegevoegd. In dit geval betekend dat de path's die worden aangemaakt door topojson en geojson. 
```js
      .append('path')
      .attr('class', 'country')
      .attr('d', pathGenerator);
  });
};
```
Dan maak ik een path in svg aan en hang ik daar vervolgens een class eraan zodat ik dit in css goed kan stijlen. Dan in de laatste .attr worden de path's getekend door de geojson met de data van topojson. 

De d attribute is hoe het pad getekend moet worden. Of "instructies hoe de pen over het papier moet bewegen" https://stackoverflow.com/questions/53351036/what-is-the-meaning-of-attrd-path
```js
function makeCircles() {  
  fetch(endpoint +"?query="+ encodeURIComponent(query) + "&format=json")
    .then(data => data.json())
  	.then(json => json.results.bindings)
``` 
Eerst fetch ik de query. De data word opgehaald uit sparql door de endpoint. De data is een json formaat en in de json zitten de resultaten. Door deze regels code kan ik de dataset aanspreken op results.
```js
    .then(results => {
    console.log(results)
    		results.map(result => {
    			result.lat = Number(result.lat.value)
    			result.long = Number(result.long.value)
    			result.countryName = result.landLabel.value
    });
```
Vervolgens map ik door de resultaten heen om de values voor later sneller te pakken. Als ik nu bijvoorbeeld long wil dan is het ten eerste een string (json maakt van elke value een string die je later kan omzetten) en om bij de waarde te komen zou ik dit helemaal moeten schrijven: result.long.value. Nu maak ik van de lat en long nummers en kan je er beter bij. Nu hoef je alleen results.long te schrijven. Van de landnamen heb ik gewoon strings nodig dus deze hoef ik niet om te zetten naar nummers. Ik map door de hele array heen om dit allemaal toe te passen. De map zorgt ervoor dat ik een nieuwe array terug krijg die nu schoon is. 

```js
svg
.selectAll('circle')
```
Dan roep ik de svg en selecteer ik binnen de svg alle cirkels. Deze cirkels zijn er nog niet en die ik ga ik na dat ik ze heb "geselecteerd" aanmaken. 
```js
.data(results)
.enter()
```
Dan vertel ik met wat voor data ik wil werken. In dit geval is het de data uit de dataset van het Tropen museum. Hierin zitten alle objecten met long en lat waardes die ik kan plotten op de wereldkaart. Dan zorgt enter ervoor dat alles wat nieuw is, word aangemaakt. In dit geval zijn dat dus alle cirkels. 
```js
.append('circle')
```
Deze regel zorgt ervoor dat svg weet wat voor vorm het moet maken. In mijn geval is het circle nu maar het kan ook rect(rectangle) zijn of een path zoals ik eerder in mijn code heb gebruikt. 
```js
.attr('class', 'circles')
```
Aan alle cirkels die worden gemaakt geef ik ze een class mee zodat ik in css ze makkelijk kan stijlen als dat nodig is. 
```js
.attr('cx', function(d) {
  return projection([d.long, d.lat])[0]
})
```
Cirkels werken met ronde hoeken, zodat het een cirkel word. Een normale rectangle heeft een y en x attr. Cirkels werken met cx en cy. Voor cx maak ik een function die de projection met item 0 (eerst item uit de array) teruggeeft. De projection is de kaart met de landen erin. Zo weet D3.js waar op de kaart (de projection) de eerste punten moet zetten. De waarde die eruit komt is niet zo zeer de lat en long als hoe wij het kennen op een "echte" kaart maar een berekening van waar het in D3 op de kaart geplot moet worden zodat de locatie kloppen. 
```js
.attr('cy', function(d) {
   return projection([d.long, d.lat])[1]
})
```
Hetzelfde doe ik dan ook voor cy. Dit geeft ook weer een andere waarde terug zodat het weet waar het op de kaart moet komen te staan. 
```js
.attr('r', circleSize+'px')
```
Cirkels werken ook met een r. De r staat voor radius wat eigenlijk de grootte van de cirkel is gemeten vanuit het midden. Boven in mijn code had ik gezegd dat de circleSize 2 is. Dus de radius is nu bij mij 2 pixels. 
```js
.style('fill', d => color(d.countryName))
```
Daarna geef ik alle cirkels een kleur. Dat doe je met style en fill. In svg is fill de vulling van de vorm. Ik loop over alle countryName's heen en geef elk land een kleur met de kleuren function die ik eerder heb uitgelegd. Nu heeft elk land een andere kleur, eigenlijk is dat niet helemaal waar want ik mijn kleuren palette heb ik maar 9 kleuren ter beschikking maar nu kan je wel makkelijk de landen onderscheiden van elkaar. 

Elk object met countryName Nederland is nu bijvoorbeeld licht roze en elk object met countryName Engeland is nu donker roze. 

```js
.on('mouseover', function(d){
  tooltip
```
Als laatste maak ik een tooltip voor de cirkels. Hierin roep ik ook de tooltip const aan die ik eerder in mijn code heb aangemaakt. 
```js
.style('left', d3.event.pageX - 50 + 'px')
.style('top', d3.event.pageY - 70 + 'px')
.style('display', 'block')
```
Hierin geef ik aan waar de tooltip zich moet bevinden ten opzichte van de muis. 50px vanaf links is het midden van de tooltip en 70px omhoog zorgt ervoor dat de tooltip nog wel dicht bij de muis zit maar niet op de muis zelf komt. Als dat gebeurd gaat de tooltip glitchen. De tooltip moet ook als block element gezien worden. Dat is ook symatisch correct. 
```js
.html('Country:' + '<br/>' + (d.countryName))
```
Met deze code kan je wat in de tooltip schrijven. Dit word dan een html element als het geactiveerd word. In mijn tooltip heb ik country: (land naam). Om een enter te plaatsen kan je gewoon een break element gebruiken. En om elke keer de goede landnamen te krijgen kan je door de results heen loopen en de countryName terug geven die bij de cirkel hoort. 
```js
.on('mouseout', function(d){ 
   tooltip
   .style('display', 'none');});
});
```
Als laatst moet je er ook nog voor zorgen dat de tooltip verdwijnt als je er niet meer overheen hovert. Omdat ik eerder heb aangegeven dat de display block is, kan je nu makkelijk aangegeven dat de display nu none word. 

### Dit is de code in het geheel
```js
// Bron: https://www.youtube.com/watch?v=Qw6uAg3EO64
// Bron: https://vizhub.com/Razpudding/6b3c5d10edba4c86babf4b6bc204c5f0?edit=files&file=index.js

import { select, 
        json, 
        geoPath, 
        geoGilbert,
        scaleOrdinal,
        schemeRdPu
       } from 'd3';

//feature zet topojson om naar geojson
import { feature } from 'topojson';

const query = `PREFIX wgs84: <http://www.w3.org/2003/01/geo/wgs84_pos#>
	PREFIX geo: <http://www.opengis.net/ont/geosparql#>
	PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
	PREFIX gn: <http://www.geonames.org/ontology#>
	PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
	PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

	SELECT ?lat ?long ?landLabel WHERE {
 		?svcn skos:exactMatch/wgs84:lat ?lat .
 		?svcn skos:exactMatch/wgs84:long ?long .
 		?svcn skos:exactMatch/gn:parentCountry ?land .
 		?land gn:name ?landLabel .
}`;

const endpoint = 'https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-13/sparql';

const svg = select('svg');
const circleSize = 2;

//soort kaart gevonden op: https://github.com/d3/d3-geo-projection
const projection = geoGilbert();
//hier stop je de projection in van hierboven zodat het weer welke vorm het moet krijgen
const pathGenerator = geoPath().projection(projection);

//bron tooltip: https://bl.ocks.org/alandunning/274bf248fd0f362d64674920e85c1eb7
const tooltip = select('body').append('div').attr('class', 'toolTip');
const color = colorPalette();

//code van Laurens uit zijn vizhub wereldkaart: //https://vizhub.com/Razpudding/b42c2072180348658542212b91614b82
//ook gebruikt voor mijn bar chart https://vizhub.com/ManoukK/c5757c39fd744066aa64668b02a92785?edit=files&file=index.js&mode=full
function colorPalette() {
		return scaleOrdinal(schemeRdPu[9])
};

setupWorldMap();
makeWorldMap();
makeCircles();

//dit zorgt ervoor dat het de curves krijgt die je wilt ipv recht in het hele scherm
function setupWorldMap(){
  svg
    .append('path')
    .attr('class', 'sphere')
    .attr('d', pathGenerator({ type: 'Sphere' }));
};

function makeWorldMap() {
  //Met deze link worden de landen gemaakt (het is een npm package)
  d3.json('https://unpkg.com/world-atlas@1.1.4/world/110m.json')
    .then(data => {
    console.log("data uit de world atlas libary:", data)
    //De landen wil je op de kaart zien dat doe je door eerst de landen eruit te halen 
    //die "verstopt" zitten in data.objects.countries 
    //hier roep je de feature aan met twee parameters
    const countries = feature(data, data.objects.countries);
    console.log(countries);
    //nu word voor elk land in de array een pad/vorm aangemaakt 
    svg
      .selectAll('path')
      .data(countries.features)
      .enter()
      .append('path')
      .attr('class', 'country')
      .attr('d', pathGenerator);
  });
};

function makeCircles() {  
  fetch(endpoint +"?query="+ encodeURIComponent(query) + "&format=json")
    .then(data => data.json())
  	.then(json => json.results.bindings)
    .then(results => {
    console.log(results)
    		results.map(result => {
    			result.lat = Number(result.lat.value)
    			result.long = Number(result.long.value)
    			result.countryName = result.landLabel.value
    }); 
    
	svg
		.selectAll('circle')
		.data(results)
		.enter()
		.append('circle')
		.attr('class', 'circles')
		.attr('cx', function(d) {
			return projection([d.long, d.lat])[0]
		})
		.attr('cy', function(d) {
			return projection([d.long, d.lat])[1]
		})
		.attr('r', circleSize+'px')
		.style('fill', d => color(d.countryName))
		.on('mouseover', function(d){
			tooltip
			//zet het in het midden van waar de muis is
			.style('left', d3.event.pageX - 50 + 'px')
			//de hoogte van waar het boven de muis zweeft gerekend vanaf het midden van de popup
			.style('top', d3.event.pageY - 70 + 'px')
			//het moet inline block zijn omdat je er zo width, height, margins en paddings aan 
			//kan geven en het neemt geen ruimte in beslag zoals block dat wel doet. 
			.style('display', 'block')
			//tekst in het blokje
			.html('Country:' + '<br/>' + (d.countryName))
	})
		.on('mouseout', function(d){ 
    		tooltip
        .style('display', 'none');});
	});
};
```