# Week 1
**Samenvattingen**

* [Chapter 4: Data Structures: Objects and Arrays](https://github.com/deinca/block-tech-21/wiki/Front-end-(week-1):-Eloquent-JavaScript-H4-H13-H14#chapter-4-data-structures-objects-and-arrays)
* [Chapter 13: JavaScript And The Browser](https://github.com/deinca/block-tech-21/wiki/Front-end-(week-1):-Eloquent-JavaScript-H4-H13-H14#chapter-13-javascript-and-the-browser)
* [Chapter 14: The Document Object Model](https://github.com/deinca/block-tech-21/wiki/Front-end-(week-1):-Eloquent-JavaScript-H4-H13-H14#chapter-14-the-document-object-model)

## Chapter 4: Data Structures: Objects and Arrays

### Samenvatting 

Dit hoofdstuk gaat over hoe je JavaScript Objecten kan bewerken en kan maken. Een object bestaat uit een properties en values.  Deze objecten kunnen gekopieerd worden in een aparte variabelen en de properties kunnen ook veranderd/aangepast worden in een variabel. 

Daarnaast wordt er laten zien hoe je Array’s binnen en buiten een object kan gebruiken. Arrays houden values vast deze values kunnen numerieke values zijn maar ook strings zijn (strings hebben kunnen verschillende digits zijn en staant tussen dubbelle aanhallingstekens). De values worden onderscheiden met komma's en binnen de values kunnen ook objecten worden geplaatst. De values van een array kunnen veranderd/aangepast/opgeroepen/gefilterd worden met array-methods. Met de array values kunne worden berkend door de Math objects en hun JS properties te gebruiken.

Verder wordt er in dit hoofdstuk de JavaScript Object Notation gepresenteerd als een van de populairste formaat is in en buiten JavaScript. Deze formaat bestaat alleen uit Javascript Objecten en er worden geen functions gebruikt of comments binnen deze objecten. Dit formaat is ook beter bekend als de JSON formaat en kan gebruikt worden via JavaScript door de objecten property namen te veranderen in strings en vervolgens te parsen met de JSON object keys.

## Aantekeningen

### Datatypes
De datatypes zitten meestal in een array deze zien er als volgt uit:
`[1, 2, 3, 4, 5]`
In deze array staan alleen waardes op, deze kan je vervolgens oproepen door ze in een variabel te plaatsen waardoor je met de brackets een bepaalde waarde kan opvragen. Zie de voorbeeld hieronder:
```js
const waardes = [1, 2, 3, 4, 5] // de array heeft  6 digits/waardes 
console.log(waardes[1]) // haal de waarde 1 van de array
// -> 2
```
Het is belangrijk om te weten dat als je met waardes werkt dat de computer van 0 begint te tellen. Dit heet de zero-based counting. Hieronder heb ik een complexe voorbeeld erbij gezet. Als het begrijpt ben je de BOMB 💣 !
```js
let waardes = [1, 2, 3, 4];
let theNames = ["Deinca Yati", "Loquino Whitehood"];
console.log(theNames[waardes[0]] + ' '+ theNames[0]);
//-> Loquino Whitehood Deinca Yati
```
### Properties
Er zijn twee manieren om aan de (waardes) properties te komen, dat kan door:
* `waardes.x`  Hiermee roep je het letterlijke waarde op of een binding of een METHOD
* `waardes[x]` Hiermee roep je de waarde op van een array

### Methods
Properties die functies uitvoeren worden ook genoemd als METHODS

Bijvoorbeeld:
```js

let vijfOpeenRij = [1, 2, 3,] // dit is een array met waardes

vijfOpeenRij.push(4) 
// .push is een JavaScript METHOD, deze methode voegt een 4 in de bovenstaande array

vijfOpeenRij.push(5)

console.log(vijfOpeenRij.pop(5)) 
// .pop is een andere JS METHOD, deze methode laat alleen de 5 die is aangemaakt in de array. 

```

### Objects
Objecten kunnen verschillende properties(waardes) hebben en zitten tussen de accolades `{ }`. 
Hieronder leg ik een object uit:
```js
const ditIsEenObject = {
//binnen het Object vind je properties
name: “deinca”,
// dit een property van een object ( als je meerderde proerties erbij toe wil voegen dan zet je een ,  erbij 
age: 15,
// elk property heeft een naam : en een waarde (deze kan van alles zijn zelf een array)
events: [“lezen”, “muziek-luisteren”]
}
```
Als een property niet is beschreven zoals hierboven dan krijg je een `undefined` terug. 
Je kan altijd een property veranderen (ook al bestaat het niet in je object) door het volgende te doen:
```js
const ditIsEenObject = {
    name: 'deinca',
    legs: 5
};

ditIsEenObject.age = 10;

delete ditIsEenObject.legs; // Je kan ook een property verwijderen door de `delete` operate te gebruiken

console.log(ditIsEenObject.name);
//-> deinca

console.log(ditIsEenObject.age);
//-> 10

console.log(ditIsEenObject.events);
//-> Undefined

console.log('legs' in ditIsEenObject); // door de -in- operator te gebruiken heb ik gekeken of de property legs bestaat in het object
//-> false
```

Wil je kijken welke namen je object heeft dan gebruik je de function `Object.keys`.

Wil je de properties kopiëren van een object en dat toevoegen in een ander object dan gebruik je `Object.assign`

```js
const ditIsEenObject = {
    name: 'deinca',
    legs: 5
};

console.log(Object.keys(ditIsEenObject));
//-> ['name', 'legs']

console.log(Object.assign(ditIsEenObject, {age: 10, events: ['lezens', 'muziek-luisteren'],}));
//-> {name: 'deinca', legs: 5, age: 10, events: [ 'lezens', 'muziek-luisteren']}
```
Zoals je hierboven zag heb ik een een Array gebruikt binnen een object. Dit komt omdat je binnen een property van een object ook een specifieke Array kan aanmaken om een aantal waardes erbij toe te voegen. Maar je kan ook een Array aanmaken met verschillende objecten zoals hieronder:
```js
const ditIsEenObject = [
    {
    name: 'deinca',
    events: ['Lezen', 'Muziek-luisteren', 'Leren', 'Koken', 'Slapen']
    },
    { 
    name: 'loquino',
    events: ['Fitness', 'Rappen', 'Dealen', 'Drinken']
    }
    

];
console.log( ditIsEenObject[0].name + ' houdt van '  + ditIsEenObject[0].events);
//-> deinca houdt van Lezen,Muziek-luisteren,Leren,Koken,Slapen

console.log(ditIsEenObject[1].name + ' houdt van '  + ditIsEenObject[1].events);
//-> loquino houdt van Fitness,Rappen,Dealen,Drinken
```

### Mutiability
Objecten kunnen veranderd worden door twee manieren:
door ze letterlijk te kopiëren in een varibel
door een ze te los te veranderen door de `=` operator.
zie de voorbeeld hieronder:
```js

const object1 = { name: 'Pina Colada'};
const object2 = object1;
const object3 = { name:'Malibu'};
 
object3.name = 'Cocosnoot';
 
console.log(object2.name);
// -> Pina colada
 
console.log(object3.name);
// -> Malibu
```
🚨 alleenstaande `let name = 'string', 7 of || Boolean` zijn **geen** objects dus je kan ze niet veranderen zoals hierboven 🚨

### Array loops & Eigen data aanmaken
Hieronder heb ik een lege array aangemaakt waar alle data wordt ingeladen met de functie die eronder is gemaakt. De functie geeft een aantal parameters als property namen en waardes als jaren. Binnen de functie zeg ik dat de admin functie de personen array moet pakken en met de `.push` method de namen en jaren in een object moet gaat zetten. Dit maakt het mij mogelijk dat ik buiten de functies personen met namen en aantal jaren kan administreren 😃 'Ouuyeah! I am a real NERD 🤓'. 
Tot slot heb ik een loop `for (let/const values of array  ){}` erbij gezet, deze loop haalt de namen en jaren waardes van de personen array op console.log ze per property uit.

```js
const personen = [];

function admin(name, age){
    personen.push({name, age});

};

admin('deinca', 15);
admin('loquino', 10);

//ECMA6 JS  loop 
for (const admin of personen){
    console.log(`persoon ${admin.name} heeft ${admin.age} jaar`); //(`${hierin roep DYNAMIC VALUES op} en de rest wordt als een string weergegeven`) vergeet niet de `` te zetten. ECMA6 smart and fast coding :D!
}
//-> persoon deinca heeft 15 jaar
//-> persoon loquino heeft 10 jaar
```

### Arraylogy (Adding and Removing)
Waardes worden nu veranderd in values.
Er zijn een aantal manieren om values te veranderen zoals:

**METHODS**

* Add values: `dataArray.push //  voegt een value toe aan de array` 
* Remove values: `dataArray.pop // halt alleen een value op en de rest niet van de array`

* Add the first value: `dataArray.unshift // voegt een value toe aan het begin van de array `
* Remove and get the first value: `dataArray.shift // verwijderd en houdt de eerste value vast van de array`

* zoek de index cijfer van **links naar rechts** van de gevraagde value: 
```js
dataArray.indexOf(5) // hij kijk -> [1 2 3 4 -5-] en geeft de index cijfer terug dat is 4
```

* zoek de index value van **rechts naar links** van de gevraagde value: 
```js 
dataArray.lastIndexOf(7) 
// hij kijk [1, 2, 3, 4, 5, 6, -7-, 8, 9, 10]<- en geeft de index cijfer terug dat is 6 
//-> 6
// maar als de value [1, 5, 6, 3, -7-]<- dan geeft hij de index cijfer 4 terug 
//->4
```

* pak een aantal tussen de bepaalde index cijfers: `dataArray.slice(2, 5) //[1, 2, -3, 4, 5, 6-] //-> geeft deze values terug ['3', '4', '5', '6']`
* roep de values aan vanaf de aangegeven index cijfer: `dataArray.slice(4)// [1, 2, 3, 4, -5, 6-] //-> ['5', '6']`

* plak array values aan een bestaande array: `dataArray.concat('a', 'b', 'c') //-> ['1','2', '3', 'a', 'b', 'c']`

* Haal alle spatie, newlines, tabs, and similar characters: `dataArray.trim() // '        hola !' //->`

* Voeg een aantal values aan het begin van de string: `.padStart(3, "0"); //-> 006`

* Splits lange string in stukjes string: ` let zin = "ik heb lol" zin.split('') //-> 'ik' 'heb' 'lol'`

* Voeg bij digit value toe in een lange string: `let zin = "ik heb lol" zin.join('e') //-> "ike hebe lole"`

* Herhaal de value of string door: `dataArray.name.repeat(3) //-> deincadeincadeinca`

* Tel de aantal digits/values op: `dataArray.length //-> 3`

* Geef me een value/digit: `dataArray[1]//-> a`

### Rest parameters

* Geef mij alle values in de arrays terug: 
```js
let dataArray = [1, 2, 3];
let letterArray = ['a', 'b', 'c'];

console.log([...dataArray,...letterArray]); 
//->  [ 1, 2, 3, 'a', 'b', 'c' ]
```

### The Math object

Hieronder wordt de Math Object gebruikt om verschillen de methods uit te voeren zoals: 

`Math.max()` haal de grootste getaal uit de array

`Math.min()` haal de laagste getaal uit de array

`Math.sqrt()` geef mij de wortel van uit de array te halen

```js
let dataArray = [1, 2, 3];
let dataArrayTwee = [7, 8, 9];
let dataArrayDrie = [25, 10];
let letterArray = ['a', 'b', 'c'];

console.log([Math.max(...dataArray),...letterArray, Math.min(...dataArrayTwee), Math.sqrt(...dataArrayDrie)]);
-> [ 3, 'a', 'b', 'c', 7, 5 ]
```
Verder kunnen we denken ook aan:
`Math.cos()` `Math.sin()` `Math.tan()` `Math.PI` 

We kunnen ook een random getal nemen tussen de 0 en de 1:
`Math.random() // dit pakt een random getal tussen 0(inclusive) en 1(exclusive) en met`

**Values afronden**

Met de volgende codes kunnen we een getal: 

Afronden naar **benden** 

`Math.floor(Math.floor(1.26883730)); // rond het cijfer naar een heel getal //-> 1`

Afronden naar **boven**

`Math.floor(Math.ceil(1.26883730)); // rond het cijfer naar een heel getal //-> 2`

Afronden naar heet meest **dichtstbijzijnde** waarde

`console.log(Math.round(1.26883730));//  rond het cijfer naar een heel getal //-> 1 `

En mocht je de Math.random gebruiken en je wilt de exacte waarde willen weten dan doe je dit door Math.abs()

`console.log(Math.random(Math.abs()));`

### JSON (JavaScript Object Notation)
JSON is een van de popularise serialization-format (een format waarmmee je objecten kan verzenden en ontvangen tussen computers/consoles). Binnen deze format worden alleen data verzameld dus geen functies of iets dergelijks. 
Een JSON format maakt je zo aan file:
`data.js`

🚨 Alle property-namen moeten tussen dubbele aanhalingstekens worden geplaatst, en alleen eenvoudige gegevens expressies zijn toegestaan - geen functions, bindings of iets dergelijks. Opmerkingen zijn ook niet niet toegestaan in JSON. 🚨 

```json
{
  "naam":"deinca",
  "hobbys": ["Lezen", "Muziek", "luisteren", "Trainen"],
  "man": true,
  "vrouw": false
} 
```
Om deze data te gebruiken in JavaScript moet je het oproepen die doe je met de volgende functions:

`JSON.stringify({...});` dit zorgt dat de property namen in JSON in **string veranderen**.

`JSON.parse` dit zorgt ervoor dat de **values worden ontvangen** van de property namen die in strings zijn geworden.

Zoals hieronder:

```js
const jsonProperties = {
    object1:{name: "deinca", age: 13}, 
    object2:{name: "loquino", age: 15}
};
const zetDePropertiesNamenInStrings = JSON.stringify(jsonProperties); // name -> "name"
const geefMijDePropertyValue = JSON.parse(zetDePropertiesNamenInStrings); // {"name":-"deinca"-}

console.log(geefMijDePropertyValue.object1.name);
// -> deinca
```

## Chapter 13: JavaScript And The Browser

### Samenvatting 

Zonder Javascript had je niks aan de webbrowsers. JavaScript kan veel doen maar ook heel verwarrend werken in een browser.
Sinds 1980 begon het netwerk via internet waar je bit naar een andere computer kon versturen en ontvangen. Deze bits worden gewisseld via het Hypertext Transfer Protocol(HTTP). Deze bits worden dan weergegeven als een onderdeel van een web content. Als er op een web browser een bepaalde content wordt gevraagd dan wordt bron locatie en versie opgevraagd. zoals hieronder

`GET /index.html/HTTP/1.1. `

De TCP Transmission Control Protocol zorgt ervoor dat de bits op de juiste locatie wordt overgedragen. Zo staat een computer altijd te wachten(listening) voor een (geluid) of een commando of een bit om te ontvangen. Om verschillende (geluiden) te kunnen ontvangen moet de computer verschillende nummers geven aan elke (listener). Deze nummer zijn ports. Zo kunnen computers met elkaar verbonden worden en kunnen een server en een cliënt zijn voor elkaar.

Door de World Wid Web te gebruiken kunnen mensen hun computer open stellen voor de web hierdoor kunnen meerdere mensen een server en een client zijn. Elke computer kan een Uniform Resources Locator bezoeken en dingen op vragen. Deze URL bestaat uit:

`http://www.deinca.eu/index.html`

1. HTTP:// / HTTPS://

2. Server =  (IP Adres) Domeinnaam  

3. Path = Resources/locatiebestand /index.html

Deze URL worden weergegeven als webpagias in de webbrowsers. Deze paginas zijn gemaakt in een Hypertext markup lenguage formaat. Een HTML document bestaat uit tags die het structuur bepalen van text links headings en paragrafen. Binnen deze document wordt een de tag script gebruikt om JavaScript in te laden. Een JavaScript kan wonderlijke dingen doen maar kan ook gebruikt worden om in de computer te hacken daarom probeert elke browser dit te stoppen door een sandbox.

Tot slot bestonden er sinds 2003 steeds meer browsers die sneller, bugs-free en developers vriendelijk.


## Chapter 14: The Document Object Model

### Samenvatting 

Zodra de browser de webpagina wordt weergegeven dan zien we wij content die gestructureerd is door HTML en wordt bedient met JavaScript. In dit hoofdstuk wordt de Document Object Model gepresenteerd. Binnen de DOM vind je tags deze bepalen in welk gedeelte op block je in bevindt. Met JavaScript global binding object `document` kunnen we het hele HTML document manipuleren met de `documentElement`. Deze DOM tree structuur bestaan uit parents (nodes) en children (nodes). Elke dom node heeft een `nodeType` en elke children node zit in een array. Met JavaScript kan je node manipuleren door de volgende commando's te gebruiken:

`parentNode, childenode | firstChild, lastChild | previousChild, nextChild | children`

Met de JavaScript kunnen wij methodes gebruiken waarmee je een specifieke single node kan oproepen dit kan met een de:

* TAG `document.body.getElementsByTagName(“ ”)`,

* ID: `document.getElementById(“”)`,

* CLASS:`document.getElementsByClassName(“”)`.

Om nodes te veranderen, te verplaatsen of te vervangen kan je de volgende methodes gebruiken:

`document.body.appendChild(“”) // deze method zet de node child op het onderste plek`

`document.body.insertBefore(“”)`

`document.body.replaceChild(“”)`

Om een nodes aan te maken kunnen gebruik maken van de volgende methodes:

* document.createTextNode()

* document.createElement()

Als we een object hebben met data erin willen veranderen in een array dan doen we dat met de onderstaande code:

```js
let arrayish = {0: "one", 1: "two", length: 2};
let array = Array.from(arrayish);
console.log(array.map(s => s.toUpperCase()));
// → ["ONE", "TWO"] 

```

Binnen de DOM kunnen we ook een zelfgemaakte attribute make, zo een attribute roep je op met `getAttribute` en `setAtrribute` zoals hieronder: 

```html

<a data-dit-is-mijn-attribute=”mijnNode”> </a>

``` 

In de DOM zitten ook block en inline elementen deze hebben een bepaalde hoogte en breedte wat bepaald hoe de layout van een bepaalde content eruit ziet. Deze informatie kunnen wij in pixel met de volgende methods opvragen: 

`.clientWidth` en `.clientHeight`. Met de `.offsetHeight` kunnen het totale height opvragen van de content. Als wij de DOM aan het bewerken zijn met JavaScript moeten we onthouden dat de snelheid van de procedure sneller of langzamer kan zijn.

Met de `style:”background-color: balck;”` kunnen wij de style veranderen van een inline of een block element.

Het beste wat je moet gebruiken om de DOM te stylen is om een Cascacing Style Sheets aan te maken. Dit is een set van regels/codes zit binnen de node tag `<style>` . Zo kan je in deze node kan tags, Id en .classes aanroepen en bewerken. 

Je kan node en tag elementen selecteren door de `querySelector("h1") || querySelectorAll("h1") ` te gebruiken.
Om dingen te kunnen animeren via een javascript functie dan kunnen we het beste de `requestAnimationFrame()` function gebruiken.


### Bron
[Eloquent Javascript](https://eloquentjavascript.net/04_data.html)