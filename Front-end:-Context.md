Volgens Kevin Chisholm (2014), is de context een object. Dit object kan je vervolgens in een variabel worden gezet. Binnen dat object kan je de `.this` method gebruiken. De `.this` method kan je toepassen binnen een functie om een bepaalde property van het context object aanroepen. Als dit is opgezet kun je de functie uitvoeren door eerst de variabel-naam met en punt en de functie die je binnen object context heb gezet.

De context gaat dus samen met de `.this` keyword, in de browser draaid deze keyword samen in de window object en bij node.js is het de global(Cunningham, 2020). Volgens Lukas Gisber Dubé, is context (`.this`) alleen relevant als het binnen functie wordt gebruikt (freeCodeCamp.org, 2018). Hij laat ook zien hoe je de object context kan gebruiken om classes te maken om nieuwe object te genereren met een object context. Ook kan je binnen een context object nesten met allerlei functies of methods zoals Mosh laat zien in zijn tutorial(Programming with Mosh, 2018).

Zo presenteert Cunninham(2020), de CAB methods, wat staat voor Call Apply en Bind. Bij een Call haal je een bepaalde property van een context object. Bij Apply pas je een array waardes toe in een context object. Tot slot bij een Bind kunnen we meestal gebruiken voor event listeners want door de `.this` keyword kunnen we een object binden aan een functie hierdoor hebben wij een nieuw functie kunnen maken met de context dot notation.

### Voorbeeld code
```js
// Context concept

// Standaard 
const nellyInTheStudio = { // dit is het context object
   adlibs: 'So hot!', 
   rap: 'its getting hot in here',
   records: function() {
       console.log(this.rap);
        //-> "its getting hot in here"
       console.log(this.adlibs);
        //->"So hot!"
  }
}
nellyInTheStudio.records();


// Call Context  Method
const rapperName = function(){
 console.log('My real name is ' + this.name + ' I am ' + this.age + ' years old.');
  //-> "My real name is Cornell Haynes I am 46 years old."
};

const nelly = {
  name: 'Cornell Haynes',
  age: '46'
};

rapperName.call(nelly);


// Apply Context  Method
const nellysHits = function (a, b, c){
  console.log('The top 3 hits of Nelly are ' + a + ', ' + b + ' and ' + c + '.');
  // -> "The top 3 hits of Nelly are Dilemma, Ride with me and Just a dream."
};

let hits = ["Dilemma" , 'Ride with me' , 'Just a dream'];

nellysHits.apply(window, hits);

// Bind context Method
function recordLabel(){
  this; // this is verbonden aan het contract object
  console.log('Nelly has a contract with ' + this.name) 
  // -> "Nelly has a contract with Universal Music group"
}
let contract = {name:'Universal Music group'}; // Dit onject is verbonden met de this context in de function recordLabel() 
let makeContract = recordLabel.bind(contract); // Dit maakt het mogelijk dat de functie recordLabel() verbonden wordt met het contract object.
makeContract();

```

#### Bronnen

Cipriana. (2020, February 19). Difference between window (browser) and global (Node.js) objects. Stack Overflow. https://stackoverflow.com/questions/60298608/difference-between-window-browser-and-global-node-js-objects

Cunningham, L. (2020, November 7). Understanding Context in JS - The Startup - Medium. Medium; The Startup. [https://medium.com/swlh/understanding-context-in-js-eceb5ef1fa75](https://medium.com/swlh/understanding-context-in-js-eceb5ef1fa75)

Morr, R. (2013, August 16). Understanding Scope and Context in JavaScript | Ryan Morr. [Ryanmorr.com](http://ryanmorr.com/). [http://ryanmorr.com/understanding-scope-and-context-in-javascript/](http://ryanmorr.com/understanding-scope-and-context-in-javascript/)

L. G. Dubé (2018, December 21). How to understand the keyword this and context in JavaScript (L. G. Dubé, Ed.). FreeCodeCamp.org; freeCodeCamp.org. https://www.freecodecamp.org/news/how-to-understand-the-keyword-this-and-context-in-javascript-cd624c6b74b8/

Programming with Mosh. (2018). JavaScript this Keyword [YouTube Video]. In YouTube. https://www.youtube.com/watch?v=gvicrj31JOM&t=1s



