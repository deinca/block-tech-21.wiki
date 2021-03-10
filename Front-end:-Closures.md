Als je met closures werk kan je functies uitvoeren waarbij je gebruik kan maken van de variabelen van de globale scope en outer functie. Binnen de inner functie/closure kan je een bepaalde taak of gedrag programmeren of variabelen en functies verder nesten (Closures - JavaScript | MDN, 2021). Zo kun je het gedrag van een functie uitbreiden.

Het is belangrijk om te weten dat de closure het mogelijk maakt dat je outer functie altijd blijft draaien. Volgens Yazeed Bzadough komt dit omdat de outer functie in een call stack wordt gezet en de functies van boven naar beneden worden gelezen door de JavaScript. Als de outer function niet een closure heeft dan zal JavaScript de functie eenmalig uitvoeren (2019). Dit kan handig zijn om de gedrag van een outer functie te beperken.

Zo neemt Yazeed Bzadough een bankrekening als voorbeeld. Closures kan je gebruiken om functies uit te laten voeren om vervolgens ze niet meer beschikbaar te stellen in de outer function (2019).

Closures kunnen ook gebruikt worden samen met een loop om over een bepaalde data heen te gaan om vervolgens een verandering te brengen in een website bijvoorbeeld. Dit zijn een paar belangrijke voorbeelden die ik handig vond er zijn andere manieren en voorbeelden waar je closure kan gebruiken maar dat is niet zo relevant voor mij op dit moment.

Tot slot de inzicht dat ik heb gekregen door de bronnen dat ik heb gelezen is dat je een manier van denken krijgt om je code gedrag op abstracter manier te programmeren.

**Bronnen**

Dler Ari. (2018, June 27). Learn these core JavaScript concepts in just a few minutes. [FreeCodeCamp.org](http://freecodecamp.org/); [freeCodeCamp.org](http://freecodecamp.org/). [https://www.freecodecamp.org/news/learn-these-core-javascript-concepts-in-just-a-few-minutes-f7a16f42c1b0/](https://www.freecodecamp.org/news/learn-these-core-javascript-concepts-in-just-a-few-minutes-f7a16f42c1b0/)

Dler Ari. (2018, June 27). Learn these core JavaScript concepts in just a few minutes. [FreeCodeCamp.org](http://freecodecamp.org/); [freeCodeCamp.org](http://freecodecamp.org/). [https://www.freecodecamp.org/news/learn-these-core-javascript-concepts-in-just-a-few-minutes-f7a16f42c1b0/](https://www.freecodecamp.org/news/learn-these-core-javascript-concepts-in-just-a-few-minutes-f7a16f42c1b0/)

Tamal Anwar Chowdhury. (2019, March 4). JavaScript Closure Quickly Explained - Frontend Weekly - Medium. Medium; Frontend Weekly. [https://medium.com/front-end-weekly/javascript-closure-quickly-explained-345db340243c](https://medium.com/front-end-weekly/javascript-closure-quickly-explained-345db340243c)

Yazeed Bzadough. (2019, August 7). Learn JavaScript Closures in 6 Minutes. [FreeCodeCamp.org](http://freecodecamp.org/); [freeCodeCamp.org](http://freecodecamp.org/). [https://www.freecodecamp.org/news/learn-javascript-closures-in-n-minutes/](https://www.freecodecamp.org/news/learn-javascript-closures-in-n-minutes/)