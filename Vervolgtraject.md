## Installatie
Zorg ervoor dat Node JS, Express, MongooseDB en D3 geïnstalleerd is. Daarnaast raad ik Visual Studio Code aan voor het coderen. [Hier](https://code.visualstudio.com/) kun je dit downloaden. Hieronder een aantal stappen voor de installatie om de code te clonen, vervolgens de benodigde pakketten te installeren en daarna kun je beginnen met coderen.

1. Clone this repo  
    ```bash
    git clone https://github.com/NielsPeeters96/meesterproef-Niels.git
    ```   

2. install packages  
    ```bash
    npm install
    ```
    
3. install Mongoose  
    ```bash
    npm install mongoose
    ```

4. install MongoDB
    ```bash
    npm install mongodb --save
    ```

## Log-in systeem
Binnen de tijd ben ik niet toegekomen aan een log-in systeem. Er kan een registratie/login formulier opgesteld worden die gekoppeld wordt met MongooseDB waar de user name en wachtwoord in worden opgeslagen met de bijbehorende informatie. Let hierbij wel op dat Hipper veel gegevens niet mag opslaan vanwege privacy rechten. Deze link geeft uitleg over hoe je een log-in systeem kan maken binnen Node JS: https://betterprogramming.pub/build-a-login-system-in-node-js-f1ba2abd19a

![Signin](https://cdn.dribbble.com/users/952958/screenshots/6371155/2_4x.png?compress=1&resize=1200x900)

## D3 grafiek
Er is momenteel één lijn grafiek geïmplementeerd met D3. De bestanden Index.JS en pamscore.ejs zorgen ervoor dat deze op de plek komt te staan waar die nu staat. Op dit moment is er een andere API ingesteld op de grafiek, omdat wij geen gebruik konden maken van de API van Hipper. De bedoeling is natuurlijk dat de dagelijkse scores in deze grafiek komt te staan. Verander bovenin de API link naar de API link van Hipper, vervolgens vind je onderin mij var line wat er op de x en y as komt te staan. Dit moeten elementen uit jullie eigen API zijn dus bijvoorbeeld date en values wat er nu ook in de grafiek staat. Daarnaast is het handig om een knop te maken waarin 1 week achteruit en vooruit genavigeerd kan worden dat de data dus wisselt naar 1 week terug om te kijken welke scores je toen had gehaald.

1. API
    ```bash
    const api = 'https://api.coindesk.com/v1/bpi/historical/close.json?start=2017-12-31&end=2018-04-01';
    ```    

2. X & Y as
    ```bash
    var line = d3.line()
    .x(function(d) { return x(d.date)})
    .y(function(d) { return y(d.value)})
    x.domain(d3.extent(data, function(d) { return d.date }));
    y.domain(d3.extent(data, function(d) { return d.value }));
    ```   

[Hier](https://www.tutorialsteacher.com/d3js/create-bar-chart-using-d3js) één resource bij hulp voor het maken van een staafdiagram

De volgende stap die ik zou doen binnen dit proces was om een knop bij de grafiek te zetten om de grafiek te veranderen in een staafdiagram dat de revalidant zelf kan aanklikken wat hij of zij het overzichtelijkst vindt. Daarbij is het ook belangrijk dat de revalidant kan aanklikken of zij de informatie van alleen deze week willen zien of bijvoorbeeld een maandelijks overzicht om te kijken of het steeds beter gaat.

## Doelen instellen
Het kopje doelen instellen staat er alleen nog statisch. Uiteindelijk is de bedoeling dat wanneer je deze doelen samen met je therapeut instelt dat ze voor 1 week vast staan en daarna weer opnieuw ingesteld kunnen worden. Wanneer je dit instelt moeten de rondjes op de dashboard pagina deze waarde overnemen. Daarnaast is het belangrijk dat het PAM apparaat per user gekoppeld wordt met de website, omdat je anders geen waarde hebt die je kunt vergelijken met je doel. 

![Doelstelling](https://github.com/NielsPeeters96/meesterproef-Niels/blob/main/public/images/doelstelling.png?raw=true)

De interface van deze pagina is ook nog beperkt en biedt veel mogelijkheden om verbetert te worden, kijk [hier](https://github.com/NielsPeeters96/meesterproef-Niels/wiki/Inspiratie)bijvoorbeeld bij de voorbeelden die ik heb laten zien bij inspiratie.

## Navigatie
De navigatie is momenteel een SVG bestand die ik heb gedownload en als afbeelding heb geïmplementeerd. Later is het natuurlijk de bedoeling dat dit met CSS en icoontjes wordt gedaan, zodat je dit altijd kunt aanpassen mochten er meer pagina's bijkomen of juist pagina's verdwijnen. Ik heb een navigatie balk over de afbeelding gezet met linkjes naar andere pagina's.

![Navigatie](https://github.com/NielsPeeters96/meesterproef-Niels/blob/main/public/images/Navigatie.png?raw=true)

## MongoDB
Er moet een inlog systeem gemaakt worden in MongoDB waar de user in opgeslagen wordt en het wachtwoord beveiligd wordt. Daarnaast is het de bedoeling om het doel dat samen met de therapeut op de pagina doelen hier ook in op te slaan en die vervolgens uit te lezen in het dashboard, zodat het rondje elke week veranderd naar het doel wat is ingesteld. Als dit is gebeurd kan in de grafiek ook een doelenlijn komen te staan die aangeeft welke dagen je het wel hebt gehaald en welke niet. Daarnaast moeten de scores ook dagelijks bijgehouden worden om deze in de toekomst ook in het logboek te kunnen tonen.

## Activiteiten
Hier staan momenteel eigenlijk alleen plaatjes met een mooie scroll-animatie. Mijn insteek is dat gebruikers hier gemotiveerd van raken en graag op zo'n plaatje willen klikken. In de toekomst is het de bedoeling dat wanneer er op zo'n plaatje geklikt wordt je kunt invoeren hoe de activiteit is gegaan wat vervolgens ook in het logboek wordt getoond als notitie. Als de revalidant weinig heeft bewogen en dat te zien is in de grafiek kunnen zij samen met de therapeut kijken waarom dat was, misschien wel door een blessure of omdat een activiteit toch nog te zwaar was.

## Serviceworker & Manifest
Omdat het design op tablet is gemaakt en voor vooral ouderen is het handig om de applicatie te kunnen downloaden en niet steeds een site hoeft in te typen in de browser. Door de serviceworker en het manifest in te richten kunnen ouderen de applicatie op de tablet zetten en hoeven zij alleen op het icoontje te drukken om de applicatie te openen. Het is de bedoeling om een serviceworker.js bestand te maken en manifest.webmanifest. In het bestand **Serviceworker.js komt de volgende code:**

    ```bash
       const CORE_CACHE = "site-static";
       const assets = [
       "/",
       "/css/index.css",
       "/img/logo.png",
       "/img/Movie1.jpg",
       "/offline",];
       
       self.addEventListener("install", (event) => {
       console.log("install");
       event.waitUntil(
       caches.open(CORE_CACHE).then((cache) => {
       return cache.addAll(assets).then(() => self.skipWaiting());
    }));});
      self.addEventListener("activate", () => {
      console.log("active");});
      self.addEventListener("fetch", (event) => {
      console.log("fetch event for: ", event.request.url);
      event.respondWith(
      caches.open(CORE_CACHE).then(cache => {
        return cache.match(event.request)
        .then(response => {
          if(response) {
            return response
          }
          return fetch(event.request)
          .then(response => {
            cache.put(event.request, response.clone())
            return response
          })
        }).catch((err) => {
          return caches.open(CORE_CACHE).then(cache => cache.match("/offline"))
        })
      })
      )
    })
    ```  

**In het manifest bestand komt de volgende code:**

    ```bash
    "theme_color": "#333333",
    "background_color": "#fff",
    "display": "standalone",
    "scope": "/",
    "start_url": "/",
    "name": "Hipper",
    "short_name": "Hipper",
    "icons": [
            "src": "images/app_icon/icon-192x192.png",
            "sizes": "192x192",
            "type": "image/png"

            "src": "images/app_icon/icon-256x256.png",
            "sizes": "256x256",
            "type": "image/png"
        },
        {
            "src": "images/app_icon/icon-384x384.png",
            "sizes": "384x384",
            "type": "image/png"
        },
        {
            "src": "images/app_icon/icon-512x512.png",
            "sizes": "512x512",
            "type": "image/png"
        }
    ]
}
    ```  

Dit zijn plaatjes die wanneer je de applicatie download op je scherm komen te staan, dus hierbij komt het logo van Hipper op de tablet te staan met daarbij hoe groot het plaatje is.

## Responsive
Op dit moment had ik ervoor gekozen om een design voor Tablet te maken omdat daar de meeste gebruikers op zitten. Natuurlijk is het van belang om de applicatie ook nog uit te breiden naar een desktop versie maar iedere revalidant en therapeut beschikt over een tablet vandaar dat ik het eerst daarop gefocust heb. Dit zou wel de volgende stap zijn om naar toe te werken, ik heb hier zelf te weinig tijd voor gehad.