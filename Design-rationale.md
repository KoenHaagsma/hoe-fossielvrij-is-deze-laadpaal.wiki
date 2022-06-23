## Debriefing
Dit is de debriefing voor het project Hoe fossielvrij is deze laadpaal, na aanleiding van het kennismakingsgesprek en de slides daarbij heb ik deze debriefing samengesteld.

### Wie is de aanvrager
- Bedrijf: De Voorhoede, Green Caravan.
- Contact gegevens en manier van communiceren:
Er wordt met de opdrachtgever gecommuniceerd via Slack, daarnaast is er een weekly check-in waarin we bespreken hoe en wat er gebeurt is in de sprint die daaraan vooraf is gegaan.

### Opdrachtomschrijving
Bouw en ontwikkel een webapplicatie waarin inzichtelijk wordt waar de gebruiker groen kan laden en wanneer hij/zij dat het best kan doen.

### Uitdaging
Het probleem is dat sommige mensen met elektrische oplaadbare auto's denken dat ze compleet groen rijden, daarbij komt kijken dat de meeste oplaadbare auto's gebruikers laden op het moment dat ze thuis zijn van werk. Op dat moment in Nederland gebruiken we heel veel 'vieze' energie, denk aan gas, kolen en olie. Je rijd dan wel groen maar de energie die je in je auto stopt, is 'vies' opgewekt. Dat betekent dat je niet CO2-uitstoot uit je auto, maar dat je dat dus eigenlijk wel doet door het laden van je auto.

De uitdaging is nu om bij de EV-gebruikers duidelijk te maken hoeveel energie ze laden en hoeveel CO2 ze daarbij uitstoten, daarnaast is het duidelijk maken niet genoeg, we kunnen nog meer doen en dat is de gebruikers adviseren welke laadpaal ze het best kunnen gebruiken om groen te laden en daarbij de meest geschikte tijd om groen de auto op te laden.

Cijfertjes kunnen daarbij te weinig zeggen, EV-gebruikers weten niet allemaal wat die cijfertjes zeggen met CO2, kWh etc. Die cijfers vertalen naar iets wat tastbaar is kan van waarde zijn bij het helpen om meer groen te gaan laden.

### Aanleiding
We doen dit om de data die beschikbaar is te vertalen naar iets wat bruikbaar is voor de EV-gebruikers, we proberen die mensen te motiveren om groen te laden, de data is hiervoor beschikbaar, maar er is nog niets voor gebouwd.

Dit doen we omdat steeds meer mensen in Nederland en over de wereld elektrisch gaan laden, het is erg belangrijk die mensen in te lichten over dat de stroom in hun auto niet altijd groen is.

### Oplevering
Uiteindelijk wordt er een Web app geleverd die de gebruiker zeker op zijn mobiel kan gebruiken, niemand pakt namelijk even snel z'n laptop uit z'n broekzak. Die webapp moet ervoor zorgen dat de gebruiker kan zien op welk moment welke paal het groenst laad en waar de gebruiker het meest dichtbij is.
De gebruiker daarbij motiveren om die paal te gebruiken is belangrijk, is de gebruiker in staat om nog iets verder te rijden om dan groen te laden.

### Randvoorwaarden
- Er zijn vier afspraken met de opdrachtgever gepland om te laten zien wat we in die tijd gemaakt hebben. Deze meetings vinden plaats bij de Voorhoede
- Vragen kunnen gesteld worden via Slack aan zowel Tom (als het gaat om elektrisch laden, de gebruikers e.d.) en Victor (technische vragen)

### Effecten
Het maatschappelijke doel van dit project is natuurlijk om te zorgen dat we meer groene energie gaan gebruiken, we moeten zorgen dat gebruikers er bewust van zijn wat ze nu uitstoten bij het rijden van een elektrische auto. Nu wordt een elektrische auto verheerlijkt waardoor we allemaal denken dat we echt groen rijden terwijl dat niet zo is. De auto wordt gewoon geladen met energie dat komt van bijvoorbeeld kolen, gas of olie en niet van bijvoorbeeld solar, hydro en wind.

### Gebruikers van het eindresultaat
De gebruikers van het eindproduct zijn: Elektrische plug-in autorijders die laden met een laadpas aan een laadpaal.

### Relatie met andere projecten
N.V.T.

## Het probleem
Het probleem is vrij simpel: de elektriciteit die in elektrische auto's gaan is niet altijd schoon en daarom rijden die auto's dan niet schoon, dit omdat de energie die in de auto's gaat dan opgewekt is door bronnen die CO2 uitstoten dat betekent dat de auto's niet groen rijden en alsnog CO2 uitstoten.

De Green Caravan zoekt naar een oplossing om gebruikers bewust te maken en/of te motiveren om op een ander moment te gaan laden omdat op dat moment de stroom groener is dan op een ander moment dit kan komen doordat de stroom die we opwekken dan komt vanuit zonnepanelen, windmolens of hydro.

In de debriefing is er meer te lezen voor wie het is en wat de aanleiding is van dit allemaal: [Debriefing hierboven](##Debriefing)

Nu heeft de Green Caravan een hele boel data verzameld waar we wat mee kunnen, het oplossen van dit probleem kunnen we dan ook gedeeltelijk met de data die we hebben gekregen, hieronder in de [oplossing](##Oplossing) is dan ook te zien wat ik er mee gedaan heb:

## Oplossing

User stories waarop ik me heb gefocused:
- Beste laadpaal vinden
Als elektrisch rijder, wil ik graag weten bij welke laadpaal ik het duurzaamst kan laden, zodat ik mijn auto zo duurzaam mogelijk oplaadt.
- Beste laadmoment bij laadpaal vinden
Als elektrisch rijder, wil ik graag weten op welk moment er het minste fossiele elektriciteit uit mijn laadpaal komt, zodat ik mijn auto zo duurzaam mogelijk oplaadt.

De oplossing die ik gemaakt heb zorgt ervoor dat gebruikers nu kunnen bekijken wat de beste laadpaal is, maar dit kunnen ze ook tot +24 uur, niet alleen op de eigen locatie, maar ook op een locatie waar de gebruiker naar toe gaat.

Het is dus mogelijk om door middel van de eigen locatie te gebruiken te bekijken waar de gebruiker het best kan laden:
1. Het begin met het klikken op de eigen locatie knop 'mijn locatie':<br><br>
![Mijn locatie knop](./images/eigen_locatie.png)
2. Map zoomt in op de locatie en toon de beste paal rest van de 10 palen en eigen locatie:<br><br>
![Zoom in 1](./images/zoom_in_1.png)
3. De Slider kan worden bewogen om te zorgen dat de gebruiker in de toekomst kan kijken wanneer hij/zij het best kan laden:<br><br>
![Zoom in 2](./images/Zoom_in_2.png)
4. De gebruiker kan klikken op een paal, om details over die paal te zien of er naar toe te navigeren: <br><br>
![Zoom in 3](./images/Zoom_in_3.png)

Nadat de map is geladen voeg ik een event listener toe op de 'mijn locatie' knop.

_Detecteren of de map is geladen:_
```javascript
map.on('load', async () => {})
```

_Wat er gebeurt wanneer er op de knop wordt gedrukt:_
```javascript
            userLocationButton.addEventListener('click', (event) => {
                event.preventDefault();
                const loadedMap = document.querySelector('#map');
                Loading.start(loadedMap);

                const setPosition = async (position) => {
                    let center;

                    if (!window.localStorage.getItem('user-location')) {
                        center = { center: [position.coords.longitude, position.coords.latitude] };
                        window.localStorage.setItem('user-location', JSON.stringify(center));
                    } else {
                        center = position;
                    }

                    map.flyTo({
                        center: center.center,
                        essential: true,
                        zoom: zoom * 1.45,
                    });

                    addUserLocation(map, center.center);

                    let coordinates = {
                        lngF: center.center[0] - 0.01,
                        lngS: center.center[0] + 0.01,
                        latF: center.center[1] - 0.01,
                        latS: center.center[1] + 0.01,
                    };

                    let id = coordinates.lngF + coordinates.latF;

                    drawRegion(map, coordinates, id);

                    const response = await fetch(
                        `/poles?lngF=${coordinates.lngF}&latF=${coordinates.latF}&lngS=${coordinates.lngS}&latS=${coordinates.latS}`,
                    );
                    const data = await response.json();

                    addMarkers(map, data.slice(0, maxMarkers));
                    Loading.remove();
                };

                const errorLocation = (error) => {
                    switch (error.code) {
                        case error.PERMISSION_DENIED:
                            window.FlashMessage.error('You denied the request for Geolocation.');
                            Loading.remove();
                            break;

                        case error.POSITION_UNAVAILABLE:
                            window.FlashMessage.error('Location information is unavailable.');
                            Loading.remove();
                            break;

                        case error.TIMEOUT:
                            window.FlashMessage.error('The request to get user location timed out.');
                            Loading.remove();
                            break;

                        case error.UNKNOWN_ERROR:
                            window.FlashMessage.error('An unknown error occurred.');
                            Loading.remove();
                            break;
                    }
                };

                if (window.localStorage.getItem('user-location')) {
                    setPosition(JSON.parse(window.localStorage.getItem('user-location')));
                } else {
                    navigator.geolocation.getCurrentPosition(setPosition, errorLocation, {
                        enableHighAccuracy: true,
                    });
                }
            });
```

Hier gebruik ik de navigator geolocation api die in gebakken zit in meeste browsers en dus wijd wordt ondersteund.
Daarnaast gebruik ik de localStorage om de laatst opgehaalde locatie op te halen wanneer de locatie al bekend is, dit om te zorgen dat het de snelste weg is naar de gebruikers locatie.

Er is ook een Loader object te zien waarop ik start() en remove() afroep, hieronder staat die code:
Dit staat apart omdat ik zoveel mogelijk in mijn code ben gaan knippen, dit om te zorgen dat de code overzichtelijk en herbruikbaar blijft, ik heb dan ook zoveel mogelijk DRY proberen te schrijven.

```javascript
import { renderElementAndClean, renderElement, cleanElement } from './renderElement.js';

const loadingHTML = `<h2 class='animate'>Loading</h2>`;

const Loading = {
    start: (parent) => {
        renderElement(parent, loadingHTML, 'afterbegin');
    },
    remove: () => {
        const loader = document.querySelector('.animate');
        if (!loader) return;
        loader.remove();
    },
};

export { Loading };

```

Daarnaast heb ik gebruikt gemaakt van mijn render functies die ik geschreven heb bij het vak SPA, hieronder nog een keer weergegeven:
```javascript
function renderElementAndClean(parent, html, position) {
    while (parent.firstChild) {
        parent.firstChild.remove();
        console.log('cleaned');
    }
    parent.insertAdjacentHTML(position, html);
    console.log('cleaned All');
}

function renderElement(parent, html, position) {
    parent.insertAdjacentHTML(position, html);
}

function cleanElement(parent) {
    while (parent.firstChild) {
        parent.firstChild.remove();
    }
}

export { renderElementAndClean, renderElement, cleanElement };
```

Daarnaast gebruik ik in de event listener nog meer modules die ik in laad:
- AddMarkers
```javascript
import { addBestPole } from './addBestPole.js';
import { renderElementAndClean, renderElement, cleanElement } from '../renderElement.js';

let clicked = 1;

function addMarkers(map, data) {
    const slider = document.querySelector('.slider');
    slider.classList.remove('disabled');

    addBestPole(map, data[0]);

    data.map((singleMarker, index) => {
        if (index === 0) return;
        const HTMLMarker = document.createElement('div');
        HTMLMarker.className = 'custom-marker';
        HTMLMarker.classList.add(`marker-${singleMarker.score}`);
        HTMLMarker['markerTimeFrame'] = singleMarker.timeFrame;
        HTMLMarker['markerTimeScore'] = singleMarker.timeFrameScore;
        HTMLMarker['coordinates'] = [singleMarker.coordinates.longitude, singleMarker.coordinates.latitude];
        HTMLMarker['provider'] = singleMarker.operatorName;
        HTMLMarker['status'] = singleMarker.status;

        // Pop up for testing energy providers
        console.log(singleMarker);
        const popup = new mapboxgl.Popup({ offset: 25 }).setHTML(`<section>
            <p>${Math.round(singleMarker.distance * 1000)}m</p>
            <p>${singleMarker.status}</p>
            <div><p>Laadpaal</p><p>${singleMarker.operatorName}</p></div>
            <div><p>Nu:</p><div class="pop-up-img power-${singleMarker.score}"></div></div>
            <a target="_blank" href="http://www.google.com/maps/place/${singleMarker.coordinates.latitude},${
            singleMarker.coordinates.longitude
        }">Navigeer naar paal</a>
        </section>`);

        const marker = new mapboxgl.Marker(HTMLMarker, {
            scale: 0.4,
        })
            .setLngLat([singleMarker.coordinates.longitude, singleMarker.coordinates.latitude])
            .setPopup(popup)
            .addTo(map);

        marker._element.addEventListener('click', (event) => {
            event.preventDefault();
            console.log('click marker');
        });
    });

    const sources = map.getStyle().sources;
    // https://stackoverflow.com/a/53443378
    const filteredSources = (({ composite, ...o }) => o)(sources);
    console.log(filteredSources);
    if (Object.entries(filteredSources).length === 1 || Object.entries(filteredSources).length === 0) {
        const allMarkers = document.querySelectorAll('.custom-marker');
        const allMarkersArray = [...allMarkers];
        let bestPoles = [];
        const regionValue = parseInt(document.querySelector('#region').value);
        const regionContainer = document.querySelector('.region');

        bestPoles = allMarkersArray.slice(
            regionValue === 1 ? regionValue - 1 : (regionValue - 1) * 10,
            allMarkersArray.length,
        );

        const listContainer = document.querySelector('.list-container');
        listContainer.classList.remove('disabled');
        const sliderValue = document.querySelector('#time').value;

        const HTML = `
        <ol>
            ${bestPoles
                .map(
                    (bestPole, index) =>
                        `<li class='${index} marker-${bestPole.markerTimeFrame[sliderValue]}'>
                            <section><p>${index + 1}.</p><p>Laadpaal - ${bestPole.provider}</p></section>
                            <section><p>Nu: <div class="power-${
                                bestPole.markerTimeFrame[sliderValue]
                            }"></div></p></section>
                            <section><a target="_blank" href="http://www.google.com/maps/place/${
                                bestPole.coordinates[1]
                            },${bestPole.coordinates[0]}">Navigeer naar paal</a></section>
                        </li>`,
                )
                .join('\n ')}
        </ol>
        `;

        regionContainer.classList.remove('disabled');
        renderElementAndClean(listContainer, HTML, 'afterbegin');
    } else {
        const counter = document.querySelector('.region > input');
        const regionsMarkers = [];
        const polesMarkers = [];

        Object.entries(filteredSources).forEach(([key, val]) => {
            const points = turf.points(val.data.geometry.coordinates[0]);
            const formedObject = {
                area: val.data.geometry.coordinates[0],
                center: turf.center(points).geometry.coordinates,
            };
            regionsMarkers.push(formedObject);
        });

        const allMarkers = document.querySelectorAll('.custom-marker');
        const allMarkersArray = [...allMarkers];

        regionsMarkers.forEach((region) => {
            const markersInRegion = [];
            const points = region.area;
            const polygon = turf.polygon([points]);

            allMarkersArray.forEach((marker) => {
                const point = turf.point(marker.coordinates);
                const ifIsInPolygon = turf.booleanPointInPolygon(point, polygon);
                if (!ifIsInPolygon) return;
                markersInRegion.push(marker);
            });
            polesMarkers.push(markersInRegion);
        });

        counter.value = polesMarkers.length;
        counter.max = polesMarkers.length;
        const listContainer = document.querySelector('.list-container');
        const sliderValue = document.querySelector('#time').value;
        const HTML = `
        <ol>
            ${polesMarkers[counter.value - 1]
                .map(
                    (bestPole, index) =>
                        `<li class='${index} marker-${bestPole.markerTimeFrame[sliderValue]}'>
                            <section><p>${index + 1}.</p><p>Laadpaal - ${bestPole.provider}</p></section>
                            <section><p>Nu: <div class="power-${
                                bestPole.markerTimeFrame[sliderValue]
                            }"></div></p></section>
                            <section><a target="_blank" href="http://www.google.com/maps/place/${
                                bestPole.coordinates[1]
                            },${bestPole.coordinates[0]}">Navigeer naar paal</a></section>
                        </li>`,
                )
                .join('\n ')}
        </ol>
        `;

        renderElementAndClean(listContainer, HTML, 'afterbegin');
    }
}

export { addMarkers };
```
Deze functie gebruik ik meerdere malen in mijn applictie dus daarom gesplitst. Ik maak hier slim gebruik van het object dat ik krijg van de queryselector, ik assign de waardes van een 'laadpaal' aan een div, waardoor ik met een simpele queryselector de marker kan aanpassen, dit heb ik nodig om de slider te laten werken, hier refereer ik later naar in de oplossing.

- AddUserLocation
```javascript
function addUserLocation(map, location) {
    const HTMLMarkerPersonal = document.createElement('div');
    HTMLMarkerPersonal.className = 'custom-marker-personal';
    const personalMarker = new mapboxgl.Marker(HTMLMarkerPersonal, {
        scale: 0.5,
    })
        .setLngLat([location[0], location[1]])
        .addTo(map);
}

export { addUserLocation };

```
De beste marker en de user location marker toevoegen komt op hetzelfde neer, ik voeg een marker toe aan de map en die render ik daarna met .addTo(), daarnaast voeg ik bij de beste paal en de andere markers een pop-up toe zodat de gebruikers kunnen klikken op een paal en daardoor wat meer details kunnen zien over die desbetreffende paal. Dit doe ik doormiddel van: .setPopUp(popup) waar de gegeven parameter dynamische HTML is die ik set.

- AddBestMarker
```javascript
function addBestPole(map, bestPole) {
    const HTMLMarker = document.createElement('div');
    HTMLMarker.className = 'custom-marker';
    HTMLMarker.classList.add(`custom-marker-best-pole`);
    HTMLMarker['markerTimeFrame'] = bestPole.timeFrame;
    HTMLMarker['markerTimeScore'] = bestPole.timeFrameScore;
    HTMLMarker['coordinates'] = [bestPole.coordinates.longitude, bestPole.coordinates.latitude];
    HTMLMarker['provider'] = bestPole.operatorName;
    HTMLMarker['status'] = bestPole.status;

    const popup = new mapboxgl.Popup({ offset: 25 }).setHTML(`<section>
        <p>${Math.round(bestPole.distance * 1000)}m</p>
        <p>${bestPole.status}</p>
        <div><p>Laadpaal</p><p>${bestPole.operatorName}</p></div>
        <div><p>Nu:</p><div class="pop-up-img power-${bestPole.score}"></div></div>
        <a target="_blank" href="http://www.google.com/maps/place/${bestPole.coordinates.latitude},${
        bestPole.coordinates.longitude
    }">Navigeer naar paal</a>
        </section>`);

    const bestMarker = new mapboxgl.Marker(HTMLMarker, {
        scale: 0.5,
    })
        .setLngLat([bestPole.coordinates.longitude, bestPole.coordinates.latitude])
        .setPopup(popup)
        .addTo(map);
}

export { addBestPole };

```

Nadat alles is geladen en de palen weergegeven zijn wordt de lijst gevuld onderin zodat de gebruiker een overzicht krijgt van de palen en makkelijk daar doorheen kan gaan, in het achterhoofd gehouden dat het makkelijk is door een lijst te gaan als de gebruiker bijv. in de auto zit, zo hoeft de gebruiker niet helemaal op de map te kijken maar kan de gebruiker heel makkelijk zien welke paal het groenst is.

_Het laden van de lijst:_
Het laden van de lijst gebeurt al wanneer de palen worden toegevoegd, dit omdat het in één handeling gebeurt dus hier een snippit van de addMarkers functie:
```javascript
const allMarkers = document.querySelectorAll('.custom-marker');
        const allMarkersArray = [...allMarkers];
        let bestPoles = [];
        const regionValue = parseInt(document.querySelector('#region').value);
        const regionContainer = document.querySelector('.region');

        bestPoles = allMarkersArray.slice(
            regionValue === 1 ? regionValue - 1 : (regionValue - 1) * 10,
            allMarkersArray.length,
        );

        const listContainer = document.querySelector('.list-container');
        listContainer.classList.remove('disabled');
        const sliderValue = document.querySelector('#time').value;

        const HTML = `
        <ol>
            ${bestPoles
                .map(
                    (bestPole, index) =>
                        `<li class='${index} marker-${bestPole.markerTimeFrame[sliderValue]}'>
                            <section><p>${index + 1}.</p><p>Laadpaal - ${bestPole.provider}</p></section>
                            <section><p>Nu: <div class="power-${
                                bestPole.markerTimeFrame[sliderValue]
                            }"></div></p></section>
                            <section><a target="_blank" href="http://www.google.com/maps/place/${
                                bestPole.coordinates[1]
                            },${bestPole.coordinates[0]}">Navigeer naar paal</a></section>
                        </li>`,
                )
                .join('\n ')}
        </ol>
        `;

        regionContainer.classList.remove('disabled');
        renderElementAndClean(listContainer, HTML, 'afterbegin');
```
Hierin laad ik de palen ik laad de palen in van de laatst gezochte locatie, ik heb het nog niet voor elkaar om te zorgen dat de gebruiker door vorige regio's kan scrollen.

Ik laat in de afbeeldingen hierboven ook nog zien dat de gebruiker in de toekomst kan sliden om te bekijken hoe schoon een paal op een ander moment is, hieronder de slider code:
```javascript
import { CONFIG } from './config/flashMessageConfig.js';

function timeSlider(map) {
    const slider = document.querySelector('#time');
    const time = document.querySelector('.timeP');
    const timeNow = new Date().getHours();

    let timeFuture = parseInt(timeNow) + parseInt(slider.value);
    if (timeFuture > 23) {
        timeFuture -= 24;
    }
    time.innerText = `${timeFuture}:00`;

    try {
        let markers = document.querySelectorAll('.custom-marker');
        const sources = map.getStyle().sources;
        // https://stackoverflow.com/a/53443378
        const filteredSources = (({ composite, ...o }) => o)(sources);
        let bestPoles = document.querySelectorAll('.custom-marker-best-pole');
        const bestPolesArray = [];

        bestPoles.forEach((pole) => {
            pole.classList.replace(pole.classList[1], pole.markerTimeFrame[slider.value]);
        });

        const filteredArray = Object.entries(filteredSources);

        filteredArray.forEach((source) => {
            let markersInPolygon = [];
            let bestMarkerScore = 720;
            let bestPole;

            const polygonValues = source[1].data.geometry.coordinates;
            const polygon = turf.polygon([polygonValues[0]]);
            const markersArray = [...markers];

            markersArray.forEach((marker) => {
                const point = turf.point([marker.coordinates[0], marker.coordinates[1]]);
                const ifIsInPolygon = turf.booleanPointInPolygon(point, polygon);
                if (!ifIsInPolygon) return;
                markersInPolygon.push(marker);
            });

            markersInPolygon.forEach((marker) => {
                if (marker.markerTimeScore[slider.value] < bestMarkerScore) {
                    bestMarkerScore = marker.markerTimeScore[slider.value];
                    bestPole = marker;
                }
                marker.classList.replace(marker.classList[1], `marker-${marker.markerTimeFrame[slider.value]}`);
            });
            bestPolesArray.push(bestPole);
        });

        bestPolesArray.forEach((bestPole) => {
            bestPole.classList.replace(bestPole.classList[1], 'custom-marker-best-pole');
        });
    } catch (error) {
        console.error(error);
        window.FlashMessage.error(error, CONFIG);
        return;
    }
}

export { timeSlider };
```

Hier heb ik dus gebruik gemaakt van de data die ik aan de paal heb vastgezet, die kan ik dus simpel ophalen met elke input event van de slider:
```javascript
slider.addEventListener('input', (event) => {
  event.preventDefault();
  timeSlider(map);
});
```

Wanneer de gebruiker dus de input veranderd wordt de timeSlider functie aangeroepen en veranderen de palen naar wat de waarde is op dat moment in de 24 length array die vastzit aan het element, daardoor is het vrij makkelijk te veranderen.

Daarnaast verander ik ook nog de beste paal als een andere paal beter is.