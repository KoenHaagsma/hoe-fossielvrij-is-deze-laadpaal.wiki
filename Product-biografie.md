# Product biografie

## Week 1

Week 1 zijn we begonnen met een kennismakingsgesprek met de opdrachtgever, hier kon ik helaas niet bij zijn maar gelukkig is er een opname gemaakt waardoor ik het het kunnen terugkijken, daarnaast heb ik mezelf nog even voorgesteld in Slack zodat ze weten wie ik ben.

In de presentatie staan een paar links naar voorbeelden hoe we de data die hun aanbieden kunnen retrieven, dit was dan ook het eerste wat in me opkwam om te doen. Ik heb eerst het project opgezet bestaande uit een client en een server, dit omdat ik het fetchen en het rekenen zoveel mogelijk op de server wil doen om de load minder te maken op de client. Ik heb besloten om met React te gaan werken omdat ik een curses daarvan aan het afronden ben en ik denk dat dit een mooi moment is om het een keer te gaan toepassen.

Daarnaast voordat ik met de data aan de slag ging ben ik begonnen met het nadenken over wat ik nu precies wil maken, daarvoor heb ik een lijstje gemaakt die ook te zien is in de debriefing:
```
- Scannen van de paal om de CO2 uitstoot op dat moment te zien
- Zien in de webapp waar de groenste paal in de buurt is, daarbij misschien een straal kunnen instellen
- Zien in de webapp hoeveel CO2 de gebruiker in totaal heeft uit gestoot met het laden van de auto.
- Zien in de webapp op welk moment EV auto gebruikers het beste de auto kunnen opladen.
- Kunnen zien welke energie provider de schoonste energie aanbied gerelateerd aan de paal.
- In de webapp een doel kunnen instellen van hoeveel CO2 de gebruikers max. per dag, maand, jaar willen uitstoten.
- Persoonlijke berichten/visualisaties waarin te zien is hoeveel de gebruiker heeft uitgestoot als de gebruiker uitstoot.
```

Hieronder hoe ik de data retrieve van alle 4 de bronnen: <br>
**Shell loadingpoles map:** <br>
```javascript
app.get('/sr', async (req, res) => {
    const decimalPoints = 16;
    const plusMinus = 0.03;
    const zoomValue = 15;

    const lngF = formatLngLat(req.query.lng, decimalPoints, plusMinus, true);
    const lngS = formatLngLat(req.query.lng, decimalPoints, plusMinus, false);
    const latF = formatLngLat(req.query.lat, decimalPoints, plusMinus, true);
    const latS = formatLngLat(req.query.lat, decimalPoints, plusMinus, false);

    try {
        // Lesser values first!
        const url = `https://ui-map.shellrecharge.com/api/map/v2/markers/${lngS}/${lngF}/${latS}/${latF}/${zoomValue}`;
        // Example URL
        // const url = `https://ui-map.shellrecharge.com/api/map/v2/markers/${4.8130318780517545}/${4.8679635186767545}/${52.37003725903988}/${52.39298456934279}/${zoomValue}`;
        console.log(url);
        const response = await fetch(url);
        const data = await response.json();

        res.json(data);
    } catch (error) {
        console.error(error);
        res.json({ error });
    }
});
```

<br>

**All EV's:** <br>

```javascript
app.get('/ev', async (req, res) => {
    const x = Xray();

    try {
        const data = await x('https://ev-database.nl/', '.list-item', [
            {
                make: 'h2 span',
                model: '.model',
                efficiency: '.efficiency',
                topspeed: '.topspeed',
            },
        ]);
        res.json(data);
    } catch (error) {
        console.error(error);
        res.json({ error });
    }
});
```

<br>

**Electricity Map:** <br>

```javascript
app.get('/em', async (req, res) => {
    const client = new InfluxDB({ url: INFLUXDB_URL, token: INFLUXDB_KEY });
    const queryApi = client.getQueryApi(INFLUXDB_ORG);

    const query = `
    from(bucket: "elmap")
    |> range(start: now(), stop: 25h)
    |> filter(fn: (r) => r["_measurement"] == "forecast")
    |> filter(fn: (r) => r["kind"] == "powerConsumptionBreakdown")
    |> filter(fn: (r) => r["zone"] == "NL")
    |> filter(fn: (r) => r["timeoffset"] == "baseline")
    |> aggregateWindow(every: 1h, fn: mean, createEmpty: false)
    |> sort(columns: ["_time"], desc: false)
    |> yield(name: "mean")
    `;

    try {
        const rows = await queryApi.collectRows(query);
        const data = Object.entries(groupBy(rows, '_field'));
        res.json(data);
    } catch (error) {
        console.error(error);
        res.json({ error });
    }
});
```

<br>

**Energy Providers:** <br>
```javascript
app.get('/ep', async (req, res) => {
    const client = new InfluxDB({ url: INFLUXDB_URL, token: INFLUXDB_KEY });
    const queryApi = client.getQueryApi(INFLUXDB_ORG);

    const query = `
    from(bucket: "providers")
    |> range(start: -28h, stop: -24h)
    |> filter(fn: (r) => r["_measurement"] == "past_providers")
    `;

    try {
        const rows = await queryApi.collectRows(query);
        const data = Object.entries(groupBy(rows, '_field'));
        res.json(data);
    } catch (error) {
        console.error(error);
        res.json({ error });
    }
});
```

Ik moest natuurlijk wat met deze data dus ik heb alvast een setup'je gemaakt met MapBox om de laadpalen in te laden als markers. De volgende stap is die punten plotten doormiddel van Mapbox:<br>
![Plotted points first try](./images/Plotting_points.png)

Nadat ik de data heb opgehaald is het voor mij nog vrij onduidelijk wat ik nu precies ga doen, dus ik heb ook nog een mock-up gemaakt van de eventuele schermen die ik wil hebben:
![First mockup](./images/Mock-up_1.png)

## Week 2
In week 2 ben ik verder gaan werken aan de map en de techniek die ik wil gaan gebruiken. Ik heb eerst gekozen voor React als een goede uitdaging, maar ik denk dat ik meer kan met PUG en express. Ik heb het project daarom daarin omgezet. De map heb ik nu op de pagina geplot en daar staan nu ook de laadpalen op geplot. 

Daarnaast zijn we in week 2 weer langs geweest bij De Voorhoede om onze ideeën te bekijken en eventuele prototypes die we al hadden.
Ik heb vooral besproken wat me idee is en uit welke user stories ik gekozen heb.

Ik heb gekozen voor 2 user stories:
- **Beste laadpaal vinden** <br>
Als elektrisch rijder, wil ik graag weten bij welke laadpaal ik het meest duurzaam kan laden, zodat ik mijn auto zo duurzaam mogelijk oplaadt.

- **Beste laadmoment bij laadpaal vinden** <br>
Als elektrisch rijder, wil ik graag weten op welk moment er het minste fossiele elektriciteit uit mijn laadpaal komt, zodat ik mijn auto zo duurzaam mogelijk oplaadt.

Deze week hebben we ook 2 feedback gesprekken gehad op school en vanuit daar ben ik verder gaan werken omdat het idee nogal vaag was:
Ik heb zoals hierboven beschreven mijn tech stack veranderd omdat ik niet precies kan onderbouwen waarom ik React wil gebruiken, daarnaast denk ik dat ik in React nog te weinig weet om dit helemaal netjes te krijgen.
Daarnaast hebben we een design review gehad en vanuit daar heb ik een nieuw design gemaakt de bevindingen uit de twee gesprekken staan in de issues:
Hier het nieuwe design na deze week aan feedback en ideeën:<br><br>
![Second mockup](./images/Mock-up_week_2.png)
<br>

Daarnaast ben ik deze week natuurlijk ook al bezig geweest met code, ik heb dus het project omgezet naar een nieuwe stack en daarnaast ben ik bezig geweest om event-listeners te creëren op markers die geplot zijn op de map, ik wil namelijk als er iemand op een marker klikt dat hij/zij de details ziet van die paal:<br>

```javascript
map.on('load', async () => {
        try {
            const response = await fetch(`/poles?lng=${position.lng}&lat=${position.lat}`);
            const data = await response.json();

            data.map((singleMarker) => {
                const marker = new mapboxgl.Marker({
                    scale: 0.5,
                })
                    .setLngLat([singleMarker.coordinates.longitude, singleMarker.coordinates.latitude])
                    .addTo(map);

                marker._element.addEventListener('click', (event) => {
                    event.preventDefault();
                    const detailContainer = document.querySelector('.details');

                    console.log(detailContainer.classList.contains('open'));

                    if (detailContainer.classList.contains('open')) {
                        detailContainer.classList.remove('open');
                    } else {
                        detailContainer.classList.add('open');
                    }

                    console.log(detailContainer);
                    console.log(`click - ${singleMarker.operatorName} - ${singleMarker.uniqueKey}`);
                });
            });
        } catch (e) {
            console.error(e);
        }

        map.addControl(
            new mapboxgl.GeolocateControl({
                positionoptions: {
                    enableHighAccuracy: true,
                },
                trackUserLocation: true,
                showUserHeading: true,
            }),
            'top-right',
        );
    });
```

Ik kan dus nu per individuele paal de paal selecteren en daarbij informatie laten zien, de volgende stap is dan ook om de details te tonen en verschillende data bronnen te combineren, daarnaast ga ik ook een list view implementeren omdat een list view sneller kijkt dan een map view als je bijvoorbeeld in de auto dit aan het bekijken bent.

## Week 3
Week 3 ben ik echt begonnen met het bouwen van alles wat ik tot nu toe heb ontworpen. Met MapBox.js bezig geweest om de punten te plotten maar nu met custom div's waarin een custom image staat van een marker, omdat ik daarmee ervoor kan zorgen dat de afbeeldingen verschillende kleuren krijgen op basis van hoe groen een paal is.

Tijdens de week 3 code review ben ik erachter gekomen dat de manier waarop ik data van de client naar de server en weer terug kan sturen. Nu kan ik daar mee verder en is die onzekerheid weggenomen.

Tijdens de design review van week 3 heb ik het idee besproken om misschien iets te doen met de EV database data, het idee van mij was dat ik een soort van picker ging maken voor een elektrische auto op basis van de data die we hebben, een soort van auto uitkiezer maar dan de groenste auto, dus op basis van het aantal KWH per KM en hoeveel capaciteit zo'n auto heeft. Tijdens de design review kwamen we erachter dat er nog meer data voor nodig is om het echt persoonlijk te maken, want je wilt natuurlijk ook weten hoe een EV bestuurder rijdt en hoeveel hij rijdt die data kunnen we wel vragen aan de gebruiker maar met de data die we hebben kunnen we niet zoveel, dus daarom gekozen om gewoon verder te gaan met de map die ik aan het maken ben.

Nadat ik dat gesprek heb gehad ben ik verder gegaan met het bouwen van de applicatie en heb daar flinke sprongen in gemaakt, hier het resultaat na week 3:

![Resultaat week 3 image](./images/Resultaat_Week_3.png)

In week 3 dan ook veel code geschreven:<br>
**Hier laad ik de belangrijkste punten op de map: 1 punt voor beste paal, 1 punt voor locatie van de gebruiker en de lijn daartussen**
```javascript
map.on('load', async () => {
        try {
            const bigListButton = document.querySelector('.listButton');
            userLocationButton.style.display = 'flex';
            bottomMenu.style.display = 'flex';

            map.addControl(geocoder);

            bigListButton.addEventListener('click', (event) => {
                event.preventDefault();
                location.href = '/list';
            });

            const response = await fetch(`/poles?lng=${position.lng}&lat=${position.lat}`);
            const data = await response.json();

            // Show best pole
            const bestPole = data.shift();
            const HTMLMarkerBest = document.createElement('div');
            HTMLMarkerBest.className = 'custom-marker-best-pole';
            const bestMarker = new mapboxgl.Marker(HTMLMarkerBest, {
                scale: 0.5,
            })
                .setLngLat([bestPole.coordinates.longitude, bestPole.coordinates.latitude])
                .addTo(map);

            // Show personal position
            const HTMLMarkerPersonal = document.createElement('div');
            HTMLMarkerPersonal.className = 'custom-marker-personal';
            const personalMarker = new mapboxgl.Marker(HTMLMarkerPersonal, {
                scale: 0.5,
            })
                .setLngLat([position.lng, position.lat])
                .addTo(map);

            // Draw line between person and best pole
            // Add line to map
            map.addSource('absoluteline', {
                type: 'geojson',
                lineMetrics: true,
                data: {
                    type: 'Feature',
                    properties: {
                        title: `Afstand: ${bestPole.distance}`,
                    },
                    geometry: {
                        type: 'LineString',
                        coordinates: [
                            [bestPole.coordinates.longitude, bestPole.coordinates.latitude],
                            [position.lng, position.lat],
                        ],
                    },
                },
            });

            // Draw line on map
            map.addLayer({
                id: 'absoluteline',
                type: 'line',
                source: 'absoluteline',
                layout: {
                    'line-join': 'round',
                    'line-cap': 'round',
                },
                paint: {
                    'line-color': '#46BD54',
                    'line-width': 4,
                    'line-gradient': [
                        'interpolate',
                        ['linear'],
                        ['line-progress'],
                        0,
                        `#46BD54`,
                        0.75,
                        `#46BD54`,
                        1,
                        `#060F2B`,
                    ],
                },
            });
```

**Hier laad ik de overige punten op de map met de bij behorende kleur van hoe groen de paal is op dat moment, zoals te zien hieronder exporteer ik deze functie waardoor ik per plaats verschillende punten kan inladen**

```javascript
function addToMap(map, data) {
    data.map((singleMarker) => {
        const HTMLMarker = document.createElement('div');
        HTMLMarker.className = 'custom-marker';
        HTMLMarker.classList.add(`marker-${singleMarker.score}`);

        // Pop up for testing energy providers
        const popup = new mapboxgl.Popup({ offset: 25 }).setText(`${singleMarker.operatorName}`);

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
}

export { addToMap };
```
Daarnaast heb ik ook een schaal gemaakt van hoe vuil een paal is, dit op basis van de bron: [Electricity map](https://app.electricitymap.org/map):<br><br>
![Kleurenschaal voor laadpalen](./images/kleurenschaal.png)

**Om de data te krijgen ben ik bezig geweest met node en express om die data te laden, om er zo voor te zorgen dat ik de client ontlast.**
```javascript
app.get('/poles', async (req, res) => {
    const decimalPoints = 16;
    const plusMinusLat = 0.01;
    const plusMinusLng = 0.01;
    const zoomValue = 15;

    const lngF = formatLngLat(req.query.lng, decimalPoints, plusMinusLng, true);
    const lngS = formatLngLat(req.query.lng, decimalPoints, plusMinusLng, false);
    const latF = formatLngLat(req.query.lat, decimalPoints, plusMinusLat, true);
    const latS = formatLngLat(req.query.lat, decimalPoints, plusMinusLat, false);

    try {
        const client = new InfluxDB({ url: process.env.INFLUXDB_URL, token: process.env.INFLUXDB_KEY });
        const queryApi = client.getQueryApi(process.env.INFLUXDB_ORG);

        const query = `
        from(bucket: "providers")
            |> range(start: -28h, stop: -24h)
            |> filter(fn: (r) => r["_measurement"] == "past_providers")
        `;
        const urlShell = `https://ui-map.shellrecharge.com/api/map/v2/markers/${lngS}/${lngF}/${latS}/${latF}/${zoomValue}`;

        const response = await fetch(urlShell, {
            headers: {
                'Access-Control-Allow-Origin': '*',
            },
            type: 'GETS',
            mode: 'cors',
        });
        const dataShell = await response.json();

        const rows = await queryApi.collectRows(query);
        const dataProviders = Object.entries(groupBy(rows, '_field'));

        // Calculate average CO2/kwh per provider
        let providersUsage = {};
        for (provider in dataProviders) {
            let count = 0;
            let providerUsage = 0;

            dataProviders[provider][1].forEach((timeRange) => {
                providerUsage += timeRange._value;
                count++;
            });

            providersUsage[dataProviders[provider][0]] = providerUsage / count;
        }

        console.log(providersUsage);

        // Add provider usage to single pole (object) and pole score with that + distance to person
        dataShell.map((pole) => {
            // Lat -> Lng
            const from = turf.point([parseFloat(req.query.lat).toFixed(16), parseFloat(req.query.lng).toFixed(16)]);
            const to = turf.point([pole.coordinates.latitude, pole.coordinates.longitude]);

            pole.operatorName = changeOperator(pole.operatorName);
            pole['emissions'] = providersUsage[pole.operatorName];
            pole['score'] = poleScore(pole['emissions']);
            // Defaults to kilometres
            pole['distance'] = turf.distance(from, to);
        });

        // Sort based on emissions and then on distance
        dataShell.sort((a, b) => {
            if (a.emissions === b.emissions) {
                return a.distance < b.distance ? -1 : 1;
            } else {
                return a.emissions < b.emissions ? -1 : 1;
            }
        });

        res.json(dataShell);
    } catch (error) {
        console.error(error);
        res.json({ error });
    }
});
```
Daarnaast ben ik ook bezig geweest met het opzetten van een Service Worker voor deze applicatie, voor eventuele push notifications als het nu het beste moment is om te laden, daarnaast om ervoor te zorgen dat de gebruiker zonder internet de app ook nog minimaal kan gebruiken.
Hiervoor heb ik deze tutorial toegepast: [Net Ninja PWA](https://www.youtube.com/watch?v=4XT23X0Fjfk&list=PL4cUxeGkcC9gTxqJBcDmoi5Q2pzDusSL7).

Hier de code van de service worker:
**Het registreren van de service worker**
```javascript
if ('serviceWorker' in navigator) {
    navigator.serviceWorker
        .register('/sw.js')
        .then((reg) => console.log('Service worker registered', reg))
        .catch((err) => console.log(err));
}
```

**De service worker zelf**

```javascript
const STATIC_CACHE_NAME = 'site-static-v1.0.20';
const DYNAMIC_CACHE_NAME = 'site-dynamic-v1.0.18';
const CACHE_FILES = [
    '/',
    '/offline',
    '/manifest.json',
    '/css/main.min.css',
    '/js/modules/renderElement.js',
    '/js/sw-register.js',
    '/images/icons/Icon-72x72.png',
    '/images/icons/Icon-92x92.png',
    '/images/icons/Icon-96x96.png',
    '/images/icons/Icon-128x128.png',
    '/images/icons/Icon-144x144.png',
    '/images/icons/Icon-152x152.png',
    '/images/icons/Icon-192x192.png',
    '/images/icons/Icon-384x384.png',
    '/images/icons/Icon-512x512.png',
];

// Install service worker
self.addEventListener('install', (event) => {
    event.waitUntil(
        caches.open(STATIC_CACHE_NAME).then((cache) => {
            console.log('caching shell assets');
            cache.addAll(CACHE_FILES);
        }),
    );
});

// Activate service worker
self.addEventListener('activate', (event) => {
    // console.log('Service worker has been activated');
    event.waitUntil(
        caches.keys().then((keys) => {
            return Promise.all(
                keys
                    .filter((key) => key !== STATIC_CACHE_NAME && key !== DYNAMIC_CACHE_NAME)
                    .map((key) => caches.delete(key)),
            );
        }),
    );
});

// Fetch event
self.addEventListener('fetch', (event) => {
    if (event.request.mode !== 'navigate') return;
    console.log('fetching event');
    event.respondWith(
        caches
            .match(event.request)
            .then((cache) => {
                return (
                    cache ||
                    fetch(event.request).then((fetchRes) => {
                        return caches.open(DYNAMIC_CACHE_NAME).then((cache) => {
                            cache.put(event.request.url, fetchRes.clone());
                            return fetchRes;
                        });
                    })
                );
            })
            .catch(() => {
                cache.match('/offline');
            }),
    );
});
```

Het plan voor week 4 is om het design die ik heb gemaakt er sowieso in te krijgen, daarnaast wil ik ook nog duidelijker maken waarom de gebruiker bij een andere paal zou gaan laden, dit wil ik gaan doen door de vuilste palen ook te laten zien om een contrast te creëren op de map.

Net zoals in week 3 ga ik in week 4 weer heel veel doen aan de code en zorgen dat er in week 4 een compleet concept klaar staat.

## Week 4
Zoals ik in week 3 gezegd dat ik het contrast zou laten zien tussen verschillende palen, ik heb nu voor een lijst gezorgd waarin de palen staan van 1 tot 10 waarbij 1 de beste laadpaal is, hier zorg ik ervoor dat de gebruikers een paal kunnen zoeken in een gezochte regio of eigen regio en daardoor kunnen gebruikers in de nabije toekomst kijken naar welke paal ze het best kunnen gaan.

Ik ben in week 4 begonnen met het bouwen van een slider waarin de gebruiker 24 in de toekomst kan kijken door de slider heen en weer te bewegen hier hoe het eruitziet:

![Slider preview](./images/sliderPreview.png)

Hier de code om dit te laten werken:
```javascript
import { CONFIG } from './config/flashMessageConfig.js';

function timeSlider(map) {
    const slider = document.querySelector('#time');
    const time = document.querySelector('.timeP');
    const timeNow = new Date().getHours();

    let timeFuture = parseInt(timeNow) + parseInt(slider.value);
    if (timeFuture > 24) {
        timeFuture -= 25;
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

Hier heb ik gebruik gemaakt van Turf om te kunnen berekenen of het punt in de regio zit van waar de gebruiker heeft gezocht, dan kan ik binnen die regio de groenste paal tonen.

Het werkt door dit op de slider te zetten:
```javascript
slider.addEventListener('input', (event) => {
    event.preventDefault();
    timeSlider(map);
});
```

Daarnaast ben ik bezig geweest met het zorgen dat de gebruikers doormiddel van een lijst door de map kunnen navigeren, daarnaast kunnen gebruikers dan erg snel zien in een gezochte regio waar de beste laadpaal is:

![list preview](./images/listPreview.png)

Ik ben daar nu nog bezig dat het mogelijk is om te switchen tussen regio's doormiddel van het number input field.
De list preview code: 

```javascript
// import { renderElementAndClean, renderElement, cleanElement } from './renderElement.js';

const bigListButton = document.querySelector('.listButton');
const openButton = document.querySelector('.openMenu ');
let isOpen = false;

function poleList(map, clicked, zoom, allMarkers) {
    // Check if list is open or closed
    if (clicked % 2 === 0) {
        isOpen = true;
    } else {
        isOpen = false;
    }

    const allMarkersArray = [...allMarkers];
    let bestPoles = [];

    const regionValue = parseInt(document.querySelector('#region').value);
    allMarkers.forEach((marker) => {
        marker.classList.remove('focused');
    });

    bestPoles = allMarkersArray.slice(
        regionValue === 1 ? regionValue - 1 : (regionValue - 1) * 10,
        allMarkersArray.length,
    );

    const regionInput = document.querySelector('#region');
    regionInput.addEventListener('input', () => {
        console.log(regionValue);
    });

    const listContainer = document.querySelector('.list-container');
    listContainer.classList.remove('disabled');
    const sliderContainer = document.querySelector('.slider');

    bigListButton.classList.toggle('extended');
    sliderContainer.classList.toggle('extended');
    openButton.classList.toggle('extended');

    // Intersection observer to let the map go to the point that is being hovered in the list.
    const IOOPTIONS = {
        threshold: 1.0,
    };

    let observer = new IntersectionObserver((entries) => {
        entries.forEach((entry) => {
            console.log(entry);
            if (!entry.isIntersecting) return;
            const index = entry.target.classList[0];
            map.flyTo({
                center: bestPoles[index].coordinates,
                essential: true,
                zoom: zoom * 1.75,
            });
            bestPoles.forEach((pole) => {
                pole.classList.remove('focused');
            });
            bestPoles[index].classList.add('focused');
        });
    }, IOOPTIONS);
    let targets = document.querySelectorAll('.list-container > ol li');

    if (!isOpen) {
        targets.forEach((target) => {
            observer.unobserve(target);
        });
        console.log('unobserved');
    } else {
        targets.forEach((target) => {
            observer.observe(target);
        });
        console.log('observed');
    }
}

export { poleList };
```

Daarnaast heb ik aan de addMarkers.js toegevoegd dat de list wordt gevuld wanneer de markers ook op de map geladen worden

```javascript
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
```

Daarna ben ik bezig geweest met het feedback geven aan de gebruikers door error states en loading states erin te verwerken.
Voor de flash messages heb ik gebruikt gemaakt van [Flash.js](https://www.npmjs.com/package/flash) dit omdat het me veel tijd bespaart door het zelf te gaan bouwen.

De Flash messages werken nog niet bij alle errors maar ben er mee bezig om die allemaal te vullen.

Naast dit alles ben ik bezig geweest met het opsplitsen van de code om het overzichtelijk te houden, dit mede omdat de codebase nu groot wordt door alle verschillende functies die ik nodig heb en om zo veel mogelijk DRY te schrijven.
Zo ziet de file structuur er nu uit:

![File structure](./images/fileStructure.png)

Dit is nu het structuur van de setupMap.js functie, dit laat ik even zien omdat vanaf hier alles geregeld wordt:

```javascript
import { addMarkers } from './addMarkers.js';
import { addUserLocation } from './addUserLocation.js';
import { drawRegion } from './drawRegion.js';
import { timeSlider } from '../timeSlider.js';
import { poleList } from '../poleList.js';
import { Loading } from '../loading.js';
import { CONFIG } from '../config/flashMessageConfig.js';

mapboxgl.accessToken = 'pk.eyJ1Ijoia29lbmhhYWdzbWEiLCJhIjoiY2w0OGptdnNoMGQ5dDNrcjJhdzB0NG5wMCJ9.l2fZnsgmtiTsrRW_f28CEQ';

const userLocationButton = document.querySelector('.getUserLocation');
const bottomMenu = document.querySelector('.buttomMenu');
const zoom = 8;
const maxMarkerValue = 10;
const maxMarkers = maxMarkerValue;

function setupMap(position) {
    // Add map to map container
    const map = new mapboxgl.Map({
        container: 'map',
        style: 'mapbox://styles/mapbox/streets-v11',
        center: [position.lng, position.lat],
        zoom: zoom,
    });

    const geocoder = new MapboxGeocoder({
        accessToken: mapboxgl.accessToken,
        placeholder: 'Zoek naar een plaats',
        mapboxgl: mapboxgl,
        bbox: [3.31497114423, 50.803721015, 7.09205325687, 53.5104033474],
        proximity: {
            longitude: 3.31497114423,
            latitude: 53.5104033474,
        },
        marker: false,
        flyTo: {
            zoom: zoom * 1.45,
        },
    });

    // Geocoder on search and found a location then ->
    geocoder.on('result', async (event) => {
        // Add geocoder to map (Location finder)
        const loadedMap = document.querySelector('#map');
        Loading.start(loadedMap);
        try {
            let coordinates = {};
            const plusMinus = 0.01;

            if (event.result.bbox === undefined || event.result.bbox === null || !event.result.bbox) {
                coordinates = {
                    lngF: event.result.center[0] - plusMinus,
                    lngS: event.result.center[0] + plusMinus,
                    latF: event.result.center[1] - plusMinus,
                    latS: event.result.center[1] + plusMinus,
                };
            } else {
                coordinates = {
                    lngF: event.result.bbox[0],
                    lngS: event.result.bbox[2],
                    latF: event.result.bbox[1],
                    latS: event.result.bbox[3],
                };
            }
            const response = await fetch(
                `/poles?lngF=${coordinates.lngF}&latF=${coordinates.latF}&lngS=${coordinates.lngS}&latS=${coordinates.latS}`,
            );
            const data = await response.json();

            drawRegion(map, coordinates, event.result.id);

            // TODO: Add state for no poles found
            if (!data || data === undefined || data.length === 0) return;

            // Add all other markers
            addMarkers(map, data.slice(0, maxMarkers));
            Loading.remove();
        } catch (error) {
            // Catch error if area was already searched for and return afterwards
            console.error(error);
            window.FlashMessage.error('The location you searched for is already loaded on the map');
            Loading.remove();
            return;
        }
    });

    map.on('load', async () => {
        try {
            const bigListButton = document.querySelector('.openMenu');
            const slider = document.querySelector('.slider');
            let clicked = 1;
            userLocationButton.style.display = 'flex';
            bottomMenu.style.display = 'flex';

            map.addControl(geocoder);

            slider.addEventListener('input', (event) => {
                event.preventDefault();
                timeSlider(map);
            });

            bigListButton.addEventListener('click', (event) => {
                event.preventDefault();
                const allMarkers = document.querySelectorAll('.custom-marker');
                if (allMarkers.length === 0) {
                    window.FlashMessage.warning('Voeg eerst laadpalen toe voordat je de lijst kan bekijken', CONFIG);
                    return;
                }
                clicked++;
                poleList(map, clicked, zoom, allMarkers);
            });

            userLocationButton.addEventListener('click', (event) => {
                event.preventDefault();
                const loadedMap = document.querySelector('#map');
                Loading.start(loadedMap);

                const setPosition = async (position) => {
                    const center = [position.coords.longitude, position.coords.latitude];

                    map.flyTo({
                        center: center,
                        essential: true,
                        zoom: zoom * 1.45,
                    });

                    addUserLocation(map, center);

                    let coordinates = {
                        lngF: position.coords.longitude - 0.01,
                        lngS: position.coords.longitude + 0.01,
                        latF: position.coords.latitude - 0.01,
                        latS: position.coords.latitude + 0.01,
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
                            break;

                        case error.POSITION_UNAVAILABLE:
                            window.FlashMessage.error('Location information is unavailable.');
                            break;

                        case error.TIMEOUT:
                            window.FlashMessage.error('The request to get user location timed out.');
                            break;

                        case error.UNKNOWN_ERROR:
                            window.FlashMessage.error('An unknown error occurred.');
                            break;
                    }
                };

                navigator.geolocation.getCurrentPosition(setPosition, errorLocation, {
                    enableHighAccuracy: true,
                });
            });
        } catch (e) {
            window.FlashMessage.error('Something went wrong while loading the map', CONFIG);
            console.error(e);
        }
    });
}

export { setupMap };
```

Tijdens de bespreking met de opdrachtgever van week 4 kwam er naar voren dat ze zelf nog nooit zo naar de data hadden gekeken en dat dit wat ik nu heb inzicht brengt in wat ze allemaal kunnen met de data.

In week 5 de afrondende week ben ik nog van plan om te zorgen dat gebruikers op de laadpunten kunnen klikken om meer details te kunnen zien over die specifieke paal, daarnaast wil ik ook nog het groene blok vullen met het beste laadmoment van die dag, dit kan nu omdat De Voorhoede een nieuwe query heeft geleverd waardoor we heel makkelijk zonder veel werk dat moment kunnen bepalen.

## Week 5
Week 5 is de week van het afronden, we zijn dinsdag daarmee begonnen met een eind demo voor De Voorhoede en de Green Caravan, hier lieten we nog even weten wat we precies hebben gedaan en wat nu uiteindelijk het eindproduct is geworden.

Op donderdag ben ik bezig geweest met het afronden van alle documentatie die nodig is, daarnaast heb ik nog even mijn zero state aangepast om te zorgen dat de applicatie duidelijk is voor bij de EXPO.

De vrijdag van deze week hebben we de EXPO op school en daarmee als alles goed gaat is het project daarmee afgerond