Hoisting is een verborgen gedrag die je niet kan zien als je aan het programmeren bent in je code in JavaScript. Hoisting is niks anders dan een functie of een variabel die de voortgang krijgt om als eerst te worden uitgevoerd of te worden opgeroepen binnen het globale scope(Ivaylo Gerchev, 2014).

Om de psychologie achter de Hoisting concept te begrijpen is het van belang dat we variabelen en functies kunnen declareren en initialiseren. We moeten ook weten dat  we variabelen kunnen aanmaken met de volgende keywords; JS5 `var` JS6 `let` en `const`(Rascia, 2018).

Zo kan je het hoisten concept toepassen als je variabelen hebt aangemaakt met de keyword `var`. Deze variabel declareer je zonder een taak te geven dus het moet geen value bevatten want die kan je later in je code aanmaken zodat de value als eerst kan worden uitgevoerd met de hoisting concept(Ivaylo Gerchev, 2014). Deze hoisting manier kan niet worden toegepast als je de variabel hebt gedeclareerd met een `let` of `const`(Rascia, 2018). 

Het hoisting kan je ook toepassen bij functies die niet in een variabelen zijn gezet. Dit heet vogels Ivaylo Gerchev functies declareren, doe je dit wel dan ben je een functie aan het initialiseren( MDN, 2021 & Rascia, 2018) en kan je het hosting concept niet gebruiken. De inzicht die heb gekregen om een functie te kunnen hoist-en vind ik handiger omdat je dan de macht hebt om te kiezen welke functie je als eerst wilt laten uitvoeren dus psychisch je functie bovenaan boven andere functie te kunnen plaatsen zodat die eerder wordt gerund dan de anderen.

Dit lijkt mij handig om bijvoorbeeld een functie snel te testen en kijken of hij het doet of bij een progressive enhancement principe dat je een bepaalde functie wilt laten uitvoeren terwijl de andere functie al ingelezen zijn.

### Voorbeeld code

```js
// HOISTING CONCEPT

myName = 'Deinca'; 
// omdat deze variable is al aangemaakt onderaan kan ik deze nu oproepen en veranderen en als eerste uitvoeren
console.log(myName);

hoistThisToo(); 
// Hiermee heis ik de functie hoistThisToo zodat deze als tweede kan worden uitgevoerd

hoistThis();
// Hiermee heis ik de functie hoistThis zodat deze als derde kan worden uitgevoerd


var cantBeHoisted =  () => {console.log('i am not hoisted')};
// Deze functie zit is gedeclareerd in een varibale dus kan niet worden 
// opgehesen maar ik kan hem altijd hieronder uitvoeren en wordt dus als laatste uitgevoerd
cantBeHoisted();


function hoistThis(){
  console.log('i am hoisted 1');
  
}

function hoistThisToo(){
  console.log('i am hoisted 2');
  
}

var myName;
```


**Bronnen**

Ivaylo Gerchev. (2014, December 2). Demystifying JavaScript Variable Scope and Hoisting. Sitepoint.com; SitePoint. [https://www.sitepoint.com/demystifying-javascript-variable-scope-hoisting/](https://www.sitepoint.com/demystifying-javascript-variable-scope-hoisting/)

Hoisting - MDN Web Docs Glossary: Definitions of Web-related terms | MDN. (2021, February 19). Mozilla.org. [https://developer.mozilla.org/en-US/docs/Glossary/Hoisting](https://developer.mozilla.org/en-US/docs/Glossary/Hoisting)

Rascia, T. (2018, February 20). Understanding Variables, Scope, and Hoisting in JavaScript. DigitalOcean; DigitalOcean. [https://www.digitalocean.com/community/tutorials/understanding-variables-scope-hoisting-in-javascript#:~:text=Scope%20in%20JavaScript%20refers%20to,declared%20inside%20of%20a%20block](https://www.digitalocean.com/community/tutorials/understanding-variables-scope-hoisting-in-javascript#:~:text=Scope%20in%20JavaScript%20refers%20to,declared%20inside%20of%20a%20block)

Raunaq Sachdev. (2018, January 22). Hoisting in Javascript - Frontend Weekly - Medium. Medium; Frontend Weekly. [https://medium.com/front-end-weekly/hoisting-in-javascript-e049dc9bf086](https://medium.com/front-end-weekly/hoisting-in-javascript-e049dc9bf086)