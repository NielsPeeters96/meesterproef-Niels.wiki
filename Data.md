Door het dragen van het Hipper apparaatje de PAM wordt er data opgeslagen op de server. Onze opdracht is om voor deze data een dashboard te maken. Om dit te doen is het nodig om eens goed te kijken naar welke data we hebben. In de afbeelding hieronder staat een overzicht hoe de data eruit ziet. De data bestaat uit twee delen:

### PAM daily values
In de daily values is de data samengevat per dag.
In deze data is af te lezen hoeveel minuten de gebruiker heeft bewogen en met welke intensiteit.
In het voorbeeld is te zien dat deze gebruiker 59 minuten aan lichte activiteiten heeft gedaan.
Daarnaast heeft hij nog 8 minuten aan medium activiteiten gedaan en geen zware activiteiten.
De score die hij deze dag voor zijn activiteiten heeft gekregen is een 8.50.

### PAM epoch values (raw data)
Deze data is de ruwe data van het apparaat.
Het apparaat stuurt welke 15 minuten een update van de activiteiten.
In de score zie je een string van 192 karakters waarvan elke 2 karakters 15 minuten zijn.
De score van deze twee karakters geeft de beweging aan.

## Diagram
De twee data objecten zijn gelijk aan elkaar. Het is dezelfde gebruiker op dezelfde dag. Dus de ruwe data aan de rechterkant wordt vertaald naar het dagelijkse overzicht aan de linkerkant.

![](https://user-images.githubusercontent.com/55492381/118803983-5f6c1c00-b8a4-11eb-9f0d-2c60b0449d88.jpg)