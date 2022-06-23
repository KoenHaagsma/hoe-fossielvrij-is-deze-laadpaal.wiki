## Web app from scratch
### Rubric
| Deficiency | Criterion | Improvement |
|:--|:--|:--|
|  | *User Interface* - you design, build and test the user interface by applying interface design principles |  |
|  | *Code structure* - you write modular, consistent and efficient HTML, CSS and JavaScript code by applying structure and best practices. You manage state for the application and the UI |  |
|  | *Data management* - you understand how you can work with an external API using asynchronous code. You can retrieve data, manipulate and dynamically convert it to structured html |  |
|  | *Project* - your app is working and published on GitHub Pages. Your project is thoroughly documented in the `README.md` file in your repository.  |  |

1. Deze interface heb zelf gebouwd en gemaakt daarnaast getest tijdens de weekle check-ups, de interface netjes uitgebouwd en gezorgd dat hij goed werkt op het scherm dat ik gebruik bij de EXPO. Daarnaast design principle toegepast bijv: <br>
Forms follows function<br>
Het designen van de UI vond ik wel lastig, het meeste design is gekomen uit de feedback tijdens de reviews op school en de check-ins bij de Voorhoede.

2. De code is netjes gestructureerd en gemoduleerd, had nog meer gekunt maar vanwege tijdskwestie niet nog meer gedaan, door het moduleren heb ik geprobeerd om zoveel mogelijk DRY te schrijven.

3. Meerdere API's gebruikt en ingeladen, daarnaast ook mijn eigen server gebruikt om data in te laden, de data ordt async ingeladen en gemanipuleerd zodat ik alleen naar de client stuur wat ik nodig heb.

4. De app is gepubliceerd via Heroku en werkt netjes online, de readme is compleet en onderbouwt wat de app is, daarnaast in de wiki uitgebreid geschreven over het process en de code

## Progressive web apps
### Rubric
| Deficiency | Criterion | Improvement |
|:--|:--|:--|
|  | *Project* Your app is published and can be accessed using the browser. Your project is thoroughly documented in the `README.md` file in your repository. Included are an explanation of client- server rendering, an activity diagram including the Service Worker and a list of enhancements to optimize the critical render path implemented your app. |  |
|  |*Serverside rendering* You’ve implemented serverside rendering and have articulated how it works and why you should want it. |  |
|  |*Service Worker* You’ve implemented a usefull Service Worker and show it’s working in an activity diagram. |  |
|  |*Critical render path* You’ve enhanced the critical render path for a better runtime or percieved performance in multiple ways and have described how you managed to do this. |  |

1. De app is helemaal gedocumenteerd en netjes beschreven, daarnaast niet gewerkt aan de documentatie van client- en serverside rendering, activity diagram en een service worker uitleg, dit omdat het niet nodig was voor de meesterproef.

2. De app is deels serverside en deels clientside, de map die wordt geladen wordt compleet client side ingeladen en de punten die geplot worden is allemaal client side, de data die ik nodig heb en de fetches doe ik allemaal op de server om toch de client te ontlasten, hierdoor is er weinig delay tussen het laden van de map en het laden van alle punten. Ik vind zelf dat ik dit heel goed heb toegepast, de client wordt zoveel mogelijk ontlast en alle data manipulatie wordt gedaan op de server.

3. Ik heb een service worker gebruikt om afbeeldingen te cachen die ik nodig heb, daarnaast cache ik de homepagina zodat die niet nog een keer ingeladen moet worden. Ik vind zelf dat de service worker nog niet helemaal goed werkt omdat ik de offline pagina maar niet aan de praat kreeg, ik ontvang de fetch events waarop die zou moeten catchen maar het lukt me alsnog niet, daarnaast werken de rest van de functionaliteiten van de service worker wel.

4. Ik heb niet echt nagedacht over de critical render path, dit omdat de applicatie zwaar afhangt van internet doordat ik Mapbox gebruik, mapbox fetched constant stukjes van de map waardoor een critical render path lastig wordt.

## Browser technologies
Tijdens browser technologies gingen we kijken naar progressive enhancement vanuit HTML verder enhancen naar CSS naar JS, we houden hiermee rekening met telefoons, internet, browsers. Die nog niet alles ondersteunen en waardoor sommige technieken niet werken.

Tijdens dit project heb ik me daar niet echt op gefocused, dit omdat ik mapbox gebruikt, nu ik erover nadenk had het wel gekunt, doormiddel van alleen een lijst in laden van de locatie zijn/haar gebruiker zorg ik ervoor dat ik geen mapbox hoef te gebruiken. Daarnaast wordt dat lastig omdat ik wel de locatie van de gebruiker nodig heb en dat gaat via de navigator geolocation api wat ook JS is.

## Human centered design
### Rubric
| Ontoereikend  | Criteria  |  Verbetering |
|---|---|---|
|  | Readme - In de beschrijving van het project staat de opdracht uitgelegd, is het probleem duidelijk beschreven en hoe het probleem is opgelost. | | 
|  | Design Principles - Student laat zien hoe de Exclusive Design Principles zijn toegepast in het ontwerp. De principes study situation, prioritise identity, ignore conventions en add nonsense zijn goed uitgelegd. Aan de hand van de principes wordt duidelijk gemaakt hoe deze hebben bijgedragen aan het verbeteren van het ontwerp. | | 
|  | User Needs - Er is een user scenario geschreven dat aansluit bij de identiteit van de test persoon. Er is een duidelijk en volledig user scenario geschreven dat antwoord geeft op de 4 w-vragen: Who? What? How? en Why? | | 
|  | Testen - Er is minimaal drie keer getest. Er is een verslaglegging van de tests gedaan waarin de test-opzet wordt behandeld en er is een duidelijke conclusie beschreven met do's en dont's over hoe je goed kan testen. | | 
|  | Testresultaten - Aan de hand van de tests wordt duidelijk gemaakt hoe deze hebben bijgedragen aan het verbeteren van het ontwerp of hoe dit een volgende keer beter of anders kan. | | 

1. Project is uitgelegd en beschreven.
2. Tijdens dit project heb ik niet extreem buiten de lijntjes getekend, dit omdat ik graag wou dat de basis van het project goed stond. Daarnaast was het designen van die basis al heel wat en zijn daar nog veel meer dingen die ik wil proberen en maken. Ik had nog wel wat nonsense kunnen toevoegen om misschien tot een uniek idee te komen, maar zoals hiervoor besproken niet aan toegekomen.
3. De user scenario is niet uitgeschreven maar naarmate het project verliep steeds duidelijker wat de gebruiker wilt en wie de gebruiker nou uiteindelijk is. 
4. Testen hebben we vooral gedaan tijdens de weekly check-ins daarnaast ook tijdens de reviews, uiteindelijk alles wat daar is uitgekomen heb ik neergezet in [Projects](https://github.com/KoenHaagsma/hoe-fossielvrij-is-deze-laadpaal/projects?type=beta) dit om alles bij te houden en te beslissen wat ik wel ga doen en niet ga doen.
5. Test resultaten staan in [Projects](https://github.com/KoenHaagsma/hoe-fossielvrij-is-deze-laadpaal/projects?type=beta)

## Real time web

| Deficiency | Criterion | Improvement |
|:--|:--|:--|
|  | *Project* Your app is working and published on Heroku. Your project is thoroughly documented in the `README.md` file in your repository. Included are a description of the data-lifecycle, real-time events and external data source used by your app. |  |
|  | *Complexity* You’ve implemented enough real-time functionality for us to test your comprehension of the subject. A lot of functionality is self-written. You are able to manipulate online examples live. |  |
|  | *Client-server interaction* By interacting with the app, a user can influence the data model of the server in real time by directly modifying data OR by influencing API requests between server and source. The student has set up the data manipulations. |  |
|  | *Data management* The server maintains a data model and each client is continuously updated with the correct data. |  |
|  | *Multi-user support* Multiple clients can connect to the server. Interaction works as expected and is not dependent on the number of clients. You can explain how your app approaches this. |  |

1. De app werkt op Heroku, daarnaast is het project gedocumenteerd en volledig.
2. Ik heb wel nagedacht om real time functionaliteit toe te voegen maar dat ging dan alleen over de locatie van de gebruiker, dit uiteindelijk niet toegepast om te zorgen dat de gebruiker met een druk op de knop de eigen locatie kan zoeken. Dus geen real time functies toegevoegd.
3. De real time interactie is er niet dus die manipuleert ook geen data, daarnaast kan de gebruiker wel data manipuleren door verschillende locaties op te zoeken en of de eigen locatie te veranderen.
4. Data management is niet toegepast omdat er geen multiple client support is die met elkaar interactie kunnen hebben.
5. Hetzelfde geld als hierboven bij punt 4.

## CSS to the rescue
### Rubric
[CSS Rubric](https://cmda-minor-web.github.io/css-to-the-rescue-2122/beoordelingsformulier.html)

Zelf vind ik dat ik veel meer had kunnen doen met CSS, zo had ik met CSS de kleur van de markers kunnen veranderen ipv voor elke kleur een andere marker te maken, daarnaast vind ik wel dat ik de CSS netjes heb gestructureerd en qua styling alles netjes heb gemaakt.

Ook heb ik voor het menu dat omhoog klapt mooie transitions gebruikt, daardoor wordt de ervaring wat smoother.

Tijdens het project heb ik ook nog geëxperimenteerd met scroll-snap, om te zorgen dat de lijst onderin samen met Intersection Observer optimaal werkt, er kan met scroll snap namelijk maar één element maar tegelijk worden getoont, dus als je slide snapt hij naar een ander element.

Ik vind zelf dat ik er meer aan had kunnen doen zoals hierboven, ik heb het meeste met Javascript gedaan en niet nagedacht over wat ik eventueel had kunnen vervangen met CSS, misschien ook omdat ik het snel weet hoe ik het moet doen met JS maar niet met CSS.
