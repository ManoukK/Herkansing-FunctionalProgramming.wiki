### Hier leg ik de D3.js code uit op volgorde van hoe het in het javascript bestand staat

```js
import { select, 
        json, 
        geoPath, 
        geoGilbert
       } from 'd3';
```
Allereerst begin je met het importeren van onderdelen die jij gebruikt in D3.js. Zo weet D3.js wat hij moet hebben uit zijn library. Ik heb in dit geval select, json, geoPath en geoGilbert gebruikt. 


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