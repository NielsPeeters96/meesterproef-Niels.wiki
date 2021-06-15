## Installatie
Zorg ervoor dat Node JS, Express, MongooseDB en D3 geïnstalleerd is. Daarnaast raad ik Visual Studio Code aan voor het coderen. [Hier](https://code.visualstudio.com/) kun je dit downloaden. Hieronder een aantal stappen voor de installatie om de code te clonen, vervolgens de benodigde pakketten te installeren en daarna kun je beginnen met coderen.

1. Clone this repo  
    ```bash
    git clone https://github.com/NielsPeeters96/meesterproef-2021.git
    ```   

2. install packages  
    ```bash
    npm install
    ```
    
3. install Mongoose  
    ```bash
    npm install mongoose
    ```
## Log-in systeem

## D3 grafiek
Er is momenteel één lijn grafiek geïmplementeerd met D3. De bestanden Index.JS en pamscore.ejs zorgen ervoor dat deze op de plek komt te staan waar die nu staat. Op dit moment is er een andere API ingesteld op de grafiek, omdat wij geen gebruik konden maken van de API van Hipper. De bedoeling is natuurlijk dat de dagelijkse scores in deze grafiek komt te staan. Verander bovenin de API link naar de API link van Hipper, vervolgens vind je onderin mij var line wat er op de x en y as komt te staan. Dit moeten elementen uit jullie eigen API zijn dus bijvoorbeeld date en values wat er nu ook in de grafiek staat.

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

## Navigatie

## MongooseDB

