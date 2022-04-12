
![1200px-Sass_Logo_Color svg](https://user-images.githubusercontent.com/90356313/162958187-8a9b37d9-2aa1-4820-ae55-d6fed26a2b23.png)

Tijdens dit project maak ik gebruik van [sass](https://sass-lang.com/). Sass is een css extenstion die het styling van je projecten makkelijker maakt door middelen aan te bieden zoals variablen, nesting en inline imports. Deze worden dan makkelijk weer omgezet naar css script, zonder daar verder zelf iets voor te doen.

Voordelen zijn: dat je makkelijker overzicht kan houden van de styling van je project met weinig tot geen classes en id's. 

## Setup
Om Sass of scss te kunnen gebruiken moet er wel een script voor worden opgezet. Dit kun je doen door;
```
"scss": "node-sass --watch scss/app.scss -o static/css --output-style compressed"
```
toe te voegen aan je package.json file. Dit script kun je dan aanroepen elke keer als je aan de styling gaat werken met;
```
npm run scss
```
Wat dit doet is dat het een apart app.scss aanmaakt waar je deze versie van je styling in kunt maken. Dit zet scss automatisch op naar een script die waarschijnlijk in je static/public folder staat.
<img width="1243" alt="Screenshot 2022-04-12 at 2 05 18 PM" src="https://user-images.githubusercontent.com/90356313/162958892-be18abb3-040e-4ac7-9296-00090e165cf5.png">

