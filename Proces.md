# Proces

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