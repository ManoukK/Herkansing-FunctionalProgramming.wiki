> Hoe de code werkt schrijf ik in een andere wiki

### Hoe maak je een kaart in D3?

Voor de opdracht had ik eerst een kaart van internet gepakt. Zonder eigenlijk ook maar te weten wat alles doet. Dit was een van de punten die ik voor mijn herkansing moest verbeteren dus ik ben nu weer blanco begonnen. Ik had een filmpje van Curran gevonden over hoe je een kaart maakt in D3. Deze tutorial ben ik gaan volgen. Ik had mee getypt met zijn filmpje en begreep gelijk veel beter wat alles doet en ik merkte dat mijn code die ik eerst had gebruikt veel overbodige poespas bevatte.
 
Mijn eerste idee voor deze opdracht was eerst ook om voor elk object een cirkel te plaatsen op een landkaart. Ik dacht toen dat zoiets heel moeilijk was dus ik zocht een kaart met een soort gelijk idee. Daar was het mis gegaan en nu wil ik dan ook mijn originele idee uitwerken. 

##### Het filmpje van Curran die ik heb gevolgd: https://www.youtube.com/watch?v=Qw6uAg3EO64

Dit was de eerste stap om een wereldkaart te maken. 

```js
import { select, 
        json,
        geoPath,
        geoNaturalEarth1
       } from 'd3';

import { feature } from 'topojson';

const svg = select('svg');

const width = +svg.attr('width');
const heigth = +svg.attr('heigth');

const projection = geoNaturalEarth1();
const pathGenerator = geoPath().projection(projection);

json('https://unpkg.com/world-atlas@1.1.4/world/110m.json')
  .then(data => {
  	const countries = feature(data, data.objects.countries)
  	svg
    	.selectAll('path')
    	.data(countries.features)
    	.enter()
    	.append('path')
    	.attr('class', 'country')
    	.attr('d', pathGenerator)
})
```
De wereldkaart zag er zo uit: 
![Schermafbeelding 2020-01-27 om 09 59 32](https://user-images.githubusercontent.com/45541885/73161585-1eb72500-40ec-11ea-8938-75852943b277.png)

Vervolgens zorgde Curran ervoor dat je de rondingen van de aarde kon zien en dat wilde ik ook toepassen. Je moet het soort kaart wel aanpassen. Ik gebruikte eerst geoMercator en die heb ik vervangen voor geoNaturalEarth1

```js
svg.append('path')
   .attr('class', 'sphere')
   .attr('d', pathGenerator({type: 'Sphere'}));
```

In css moet je nog wel styling toepassen voor de kleuren. 
```css
.sphere {
 fill: lightblue;
}

.country {
  fill: lightgreen;
  stroke: black;
  stroke-opacity: 0.5;
}
```
Nu ziet de wereld kaart er zo uit

![Schermafbeelding 2020-01-27 om 10 30 31](https://user-images.githubusercontent.com/45541885/73163359-21b41480-40f0-11ea-8beb-3505b9272099.png)

Nu ik de basis wereldkaart heb ga ik aan de slag met de data ophalen.

### Query gebruiken voor deze data visualisatie 
Voor deze opdracht had ik eerst een andere query gebruikt. Die query haalde alle landen op en berekende hoeveel objecten er onder 1 land vielen. Dat had ik nu niet nodig. Nu wilde ik die objecten juist los hebben. 

##### Oude query zonder PREFIXES
```js
SELECT ?landLabel (COUNT(?cho) AS ?choCount) WHERE {
   ?cho dct:spatial ?plaats .
   ?plaats skos:exactMatch/gn:parentCountry ?land .
   ?land gn:name ?landLabel .
  
} GROUP BY ?landLabel
ORDER BY DESC(?choCount
```

##### Nieuwe query zonder PREFIXES 
```js
SELECT ?lat ?long ?landLabel WHERE {
 ?svcn skos:exactMatch/wgs84:lat ?lat .
 ?svcn skos:exactMatch/wgs84:long ?long .
 ?svcn skos:exactMatch/gn:parentCountry ?land .
 ?land gn:name ?landLabel .
```
In deze query haal ik de lengte en breedte graad op van het object en het bijbehorende land. De lengte en breedte graad het ik nodig zodat D3 weet op welke posities hij cirkels moet maken en het land heb nodig om in een tooltip aan te geven welk land het daadwerkelijk is. Verder heb ik het land ook nodig om voor elk land een aparte kleur aan te geven zodat je op de kaart de grenzen kan zien in de cirkels. 

Verder wilde ik ook nog de images erbij ophalen alleen elke keer als ik dat probeerde kreeg ik errors. Je kan aan een SPARQL query ook een limit aan vast hangen. Dit heb ik niet gedaan omdat ik zoveel mogelijk objecten in de landkaart wilde plotten. Als ik het goed begreep zit er op de query zelf (hoe veel items hij opvraagt) ook een limit en dat is 10.000 en dat vind ik meer dan genoeg. 

Nu ik mijn query had wilde ik de data plotten op de kaart. Daarvoor moest ik eerst mijn query inladen samen met de enpoint. Dit heb ik zo gedaan: 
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

const endpoint = "https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-13/sparql"
``` 
Deze manier hadden we geleerd van Laurens en had ik ook de vorige keer gebruikt. 

Vervolgens moest ik de array nog een klein beetje opschonen. Alle data die ik binnen kreeg was goed alleen wilde er nog wel voor zorgen dat het makkelijk "aanspreekbaar" was. In de console zag de array er namelijk eerst zo uit: 

![Schermafbeelding 2020-01-27 om 11 26 12](https://user-images.githubusercontent.com/45541885/73167564-54620b00-40f8-11ea-8841-8ad820351ee4.png)

Door deze code te schrijven kan je nu veel makkelijker bij de values. Nu is ook de structuur binnen die array iets veranderd en ziet de array er nu zo uit: 

![Schermafbeelding 2020-01-27 om 10 55 28](https://user-images.githubusercontent.com/45541885/73167580-5d52dc80-40f8-11ea-82e5-a88a11973138.png)

De code die ik daarvoor had geschreven ziet er zo uit:
```js
fetch(endpoint +"?query="+ encodeURIComponent(query) + "&format=json")
  .then(data => data.json())
  .then(json => json.results.bindings)
  .then(results => {
    	results.map(result => {
        result.lat = Number(result.lat.value)
        result.long = Number(result.long.value)
        result.countryName = result.landLabel.value
      })    
    	console.log(results);
    
```
Met map loop ik door de array heen en maak ik van de long en lat nummers. Dit moet omdat JSON eerst alles in strings geeft. Dus je moet het zelf nog omzetten naar nummers. Door result.landLabel.value aan te geven vertel je dat je de value van dat object wilt. Nu als je de value wilt hebben hoef je niet die hele regel op te schrijven maar kan je gewoon result.landLabel doen. Ik gebruik map in plaats van forEach omdat ik een nieuwe array terug wil krijgen met de "schone" data. 

### Locaties tonen op de kaart
Nu ik de kaart heb en de data wil ik de locaties van de objecten op de kaart laten zien. Dit wilde ik doen met cirkels en moest ik dus het svg vorm circle aanroepen bij selectAll. Cirkels werken anders dan rechthoeken. Cirkels werken met cy en cx. Het is eigenlijk de y en x as van een cirkel maar door de c komt er een boog waardoor het ook daadwerkelijk een cirkel word. Bij cx en cy return ik allebei de long en lat waardes en die worden array item 0 en 1. Je moet bij beide de lat en long returnen zodat het precies de punten weet.Op basis van deze twee index waardes worden de cirkels geplaatst. 

In dit artikel word het een beetje uitgelegd wat cy en cx doen: http://datawanderings.com/2018/10/28/making-a-map-in-d3-js-v-5/

```js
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
  .style('fill', 'black')
```

Nu ziet de wereldkaart er zo uit. Het is nog niet mooi maar dat komt later. Ook heb ik de vorm van de wereldkaart aangepast naar geoWagner7. Op deze website heb je heel veel verschillende vormen en ik vond deze wel heel mooi. https://github.com/d3/d3-geo-projection

![Schermafbeelding 2020-01-27 om 12 52 11](https://user-images.githubusercontent.com/45541885/73172679-dc99dd80-4103-11ea-818a-888ac5699982.png)

### Code functioneel schrijven 
Om de code functioneel te schrijven heb ik gekeken naar de code van Laurens. Hij had een soortgelijk concept gemaakt en ik wilde weten hoe hij dat functioneel had geschreven. 

Ik had alle stukjes code opgedeeld en in functions geschreven. Ik wilde de code waar ik mijn data ophaal ook in een aparte function maar als ik dat probeerde kreeg ik steeds errors. Ik probeerde het op deze manier te doen. 

```js
function loadData(endpoint, query) {
fetch(endpoint +"?query="+ encodeURIComponent(query) + "&format=json")
    .then(data => data.json())
  	.then(json => json.results.bindings)
    .then(results => {
    console.log(results)
    		results.map(result => {
    			result.lat = Number(result.lat.value)
    			result.long = Number(result.long.value)
    			result.countryName = result.landLabel.value
    		}) 
	 })
  .catch(error => {
            console.log(error)
        })
};

loadData(endpoint, query)
	.then(results => {
		makeCircles(results)
	});
          

function makeCircles(results) {    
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
	.attr('r', '0px')
	.attr('r', circleSize+'px')
	.style('fill', d => color(d.countryName))
	.on('mouseover', function(d){
	tooltip
	//zet het in het midden van waar de muis is
	.style('left', d3.event.pageX + 'px')
	//de hoogte van waar het boven de muis zweeft gerekend vanaf het midden van de popup
	.style('top', d3.event.pageY + 'px')
	//het moet inline block zijn omdat je er zo width, height, margins en paddings aan 
	//kan geven en het neemt geen ruimte in beslag zoals block dat wel doet. 
	.style('display', 'block')
	//tekst in het blokje
	.html('Country:' + '<br/>' + (d.countryName))
	})
	.on('mouseout', function(d){ tooltip.style('display', 'none');});
}
```

Nu heb ik voor bijna elk stukje een function geschreven

Hier geef ik aan dat er een sphere moet komen. De sphere zorgt ervoor dat je de wereldkaart rond ziet. Dit is een kleine standaard waarde. 
```js
function setupWorldMap(){
  svg
    .append('path')
    .attr('class', 'sphere')
    .attr('d', pathGenerator({ type: 'Sphere' }))
}
```

Hier maakt ik de wereldkaart van een package die landen en locaties bevat. Dit is de standaard wereldkaart die je ziet. De landen en locaties worden berekend en zo krijg je alles goed te zien. 
```js
function makeWorldMap() {
  d3.json('https://unpkg.com/world-atlas@1.1.4/world/110m.json')
    .then(data => {
    const countries = feature(data, data.objects.countries);
    svg
      .selectAll('path')
      .data(countries.features)
      .enter()
      .append('path')
      .attr('class', 'country')
      .attr('d', pathGenerator)
  })
}
```

Hier word de data uit de database van het museum ingeladen en omgezet. IK maak het hier gelijk al schoon. Met de nieuwe array word daaronder cirkels gemaakt op basis van de long en lat van elk object in de array. Het liefst had ik deze twee gescheiden willen houden alleen zoals ik hierboven al zei lukte dat niet. Hier wil ik later nog wel een keer naar kijken want het zou wel mooi zijn als dat lukt. 
```js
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
    }) 
    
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
	.attr('r', '0px')
	.attr('r', circleSize+'px')
	.style('fill', d => color(d.countryName))
	.on('mouseover', function(d){
	tooltip
	//zet het in het midden van waar de muis is
	.style('left', d3.event.pageX + 'px')
	//de hoogte van waar het boven de muis zweeft gerekend vanaf het midden van de popup
	.style('top', d3.event.pageY + 'px')
	//het moet inline block zijn omdat je er zo width, height, margins en paddings aan 
	//kan geven en het neemt geen ruimte in beslag zoals block dat wel doet. 
	.style('display', 'block')
	//tekst in het blokje
	.html('Country:' + '<br/>' + (d.countryName))
	})
	.on('mouseout', function(d){ tooltip.style('display', 'none');});
  })
}
```

### Styling 
#### De vorm van de wereld aanpassen
Ik had al eerder in het proces de vorm aangepast van de wereldkaart maar ik wilde nu vertellen hoe ik dat heb gedaan. 

Op deze site vind je heel veel verschillende vormen: https://github.com/d3/d3-geo-projection Hier heb ik er zelf ook een uitgekozen. Het is heel makkelijk om deze aan te passen. 
Bij import zet je de naam van de map die je wilt inladen. In mijn geval is dat nu geoGilbert

```js
import { select, 
        json, 
        geoPath, 
        geoGilbert
       } from 'd3';
```

Vervolgens geef je aan dat de projection die map moet zijn. Om een kaart te maken moet je dit sowieso doen dus je hoeft alleen nog maar de namen te vervangen van de map die jij wilt gebruiken. 

```js
const projection = geoGilbert()
```

Nu ziet mijn wereldkaart er zo uit. Ik vind deze vorm wel heel mooi omdat het echt op de aarde lijkt die je ook op ruimte foto's ziet. 

![Schermafbeelding 2020-01-27 om 13 49 18](https://user-images.githubusercontent.com/45541885/73176088-e7f10700-410b-11ea-8010-6179e7876470.png)

#### Kleuren aanpassen
Vervolgens wilde ik ervoor zorgen dat de kleuren leken op een ruimte foto in de nacht. In css heb ik de fill's en strokes aangepast om dit te laten lijken. 

Op de circles in d3 zelf heb ik de fill op orange gezet
```js
.style('fill', 'orange')
```

en in css heb ik de landen en het water aangepast. In javascript heb ik classes gegeven aan de wereldbol zelf en de landen erin. Deze roep ik hier aan en geef ik styling mee. 
```css
.sphere {
  fill: black;
  stroke: #00003f;
}

.country {
  fill: #000064;
  stroke: #00003d;
}
```

Nu ziet de wereld er zo uit.

![Schermafbeelding 2020-01-27 om 13 55 31](https://user-images.githubusercontent.com/45541885/73176431-b62c7000-410c-11ea-8395-259712826ee6.png)

#### Elk land een kleur
Ik wilde nu eigenlijk onderscheid maken tussen de verschillende landen. Dat valt nu nog niet zo op. Ik schreef een stukje code waarmee je kleuren kan inladen. Dit had ik in mijn laatste opdracht van de tech track ook gebruikt en deze code had ik van Laurens. 
- Hier heb ik het eerder toegepast: https://vizhub.com/ManoukK/c5757c39fd744066aa64668b02a92785
- Hier had ik de code vandaan toen: https://vizhub.com/Razpudding/b42c2072180348658542212b91614b82
- Hier heb ik een kleurenpallet uitgekozen: http://bl.ocks.org/mhkeller/10504471

Ik wilde eerst een geel/oranje kleurenpallet voor deze opdracht maar ik kon niks moois vinden dus heb ik gekozen voor roze want die vond ik ook heel erg mooi. 

De [9] zorgt ervoor dat ik 9 hex codes terug krijg. Je kan met deze kleuren palletes kiezen tussen 3 en 9. Dat is het aantal verschillende kleuren die te terug krijgt binnen de schaal.

Dit zijn de regels code:
```js
const color = colorPalette();
function colorPalette() {
   return d3.scaleOrdinal(d3.schemeRdPu[9])
}
```
Dan, waar de je cirkels maak, zet je de fill op de color zodat de fill elke keer een andere kleur krijgt op basis van land. 
```js
.style('fill', d => color(d.countryName))
```

Ook heb ik een achtergrond foto gezet in css en de kleuren iets aangepast. 
```css
background-image: url(http://getwallpapers.com/wallpaper/full/9/2/2/188915.jpg);
```
De foto heb ik van deze site: http://getwallpapers.com/collection/space-4k-wallpaper

Nu ziet de wereldkaart er zo uit:

![Schermafbeelding 2020-01-27 om 14 52 23](https://user-images.githubusercontent.com/45541885/73179954-a9137f00-4114-11ea-9dc4-fdddb35ecc4a.png)

#### Tooltip toevoegen
De tooltip had ik ook gebruikt in deze opdracht bij de tech track https://vizhub.com/ManoukK/c5757c39fd744066aa64668b02a92785 Die wilde ik hier weer gebruiken om aan te geven wat de land namen zijn. Hier had ik het toen vandaan: https://bl.ocks.org/alandunning/274bf248fd0f362d64674920e85c1eb7

Om de tooltip te maken moet je eerst een variable aanmaken die (in mijn geval) tooltip heet
```js
const tooltip = d3.select('body').append('div').attr('class', 'toolTip');
```

Dan, waar je de circles (of rects) maakt moet je dit stukje code erbij "plakken". Deze code leg ik in mijn andere wiki uitgebreid uit. 
```js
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
		.on('mouseout', function(d){ tooltip.style('display', 'none');});
	})
```

Om de tooltip te zien en te gebruiken moet je ook css toepassen. Dit is de standaard code die erbij zit en deze kan je aanpassen op hoe jij het wilt.
```css
.toolTip {
  position: absolute;
  display: none;
  min-width: 80px;
  height: auto;
  background: rgba(255, 255, 255, 0.8);
  border: 1px solid #6F257F;
  padding: 8px;
  text-align: center;
}
```

Nu heb ik een tooltip!

![Schermafbeelding 2020-01-27 om 15 31 14](https://user-images.githubusercontent.com/45541885/73182940-3efdd880-411a-11ea-9d9e-60b8f6106195.png)
