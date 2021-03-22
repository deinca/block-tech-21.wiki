Volgens Dler Ari is (Dler Ari, 2018) is scope gebaseerd op hoe je de boundaries manage. Zo heb je in JavaScript de local en de global boundaries. De local boundaries hebben toegang tot de variabelen binnen de functies. En de globale boundaries hebben toegang tot alles wat buiten boundaries zitten of terwijl functies en variabelen met objecten. De scopes global en local termen worden vaak gebruikt als je over Classes, functions en methods hebt.

Volgens de MDN website, kunnen de local(child) scopes toegang krijgen tot de globale variabelen maar niet omgekeerd. Je kan binnen een local scope ook verder nesten in child scopes. Binnen de child scopes kan je ook gebruik maken van de globale scopes en verder toepassen in de child scopes.

Het artikel van mevrouw Rascia (Rascia, 2018), heeft mij de inzicht gegeven dat ik op moet letten hoe ik de variabelen moet aanmaken. Met andere woorden als ik met scopes werk dan moet ik opletten hoe ik const en let gebruik. Zo kan ik een `const` gebruiken om een globale scope niet te kunnen veranderen in mijn hele project. Wil ik dit wel dan zal ik `let` moet gebruiken.

Een ander inzicht uit de artikel van Ivaylo Gerchev, is dat ik variabelen kan gebruiken binnen een local scope. Dit heet shadowing en betekent dat ik een globale variabel aan het veranderen ben, binnen mijn local scope (Ivaylo Gerchev, 2014). Het is ook belangrijk om te weten dat je tijdens het shadowing je variabel altijd moet declareren want anders maak je kans op errors in de toekomst.


### Voorbeeld in code
```js
// SCOPES

// Global Scpoe handling
const rKelly = 'R. Kelly';
const snoopDog = 'SnoopDog';


function worldWide() {
  // hieronder maak ik gebruik van de globale variabelen rKelly en snoopDog
  let snoopDogSay = snoopDog + ': This is the international gang homie!'; 
  let rKellySay = rKelly + ': I have a feat with ' + snoopDog;
  
  console.log(snoopDogSay);
  // -> "SnoopDog: This is the international gang homie!"
  console.log(rKellySay);
  // -> "R. Kelly: I have a feat with SnoopDog"
}

// Local Scope handling
function dutchWide() {
  // hieronder maak ik gebruik van de locale variabelen rKelly en snoopDog
  const lilKleine = 'Lil Kleine';
  let lilKleineZegt = lilKleine + ': Dit is de nationaal gang gappie!';
  
    // local child scope handling
    function featurings(){
      const boef = 'Boef';
      lilKleineZegt = lilKleine + ': Ik heb een featuring met ' + boef; // hier maakt ik gebruik van de van de local scope
      
      const boefZegt = boef + ': Ik zou wel een featuring willen met ' + snoopDog; // hier wordt een global variable gebruikt
      
      console.log(lilKleineZegt);
      // -> "Lil Kleine: Ik heb een featuring met Boef"
      console.log(boefZegt);
      // -> "Boef: Ik zou wel een featuring willen met SnoopDog"
    }
  
  console.log(lilKleineZegt);
  // -> "Lil Kleine: Dit is de nationaal gang gappie!"
  
  // Voer Local child scope uit
  featurings();
};

// Voer Global Scope uit
worldWide();

// Voer Local Scope uit
dutchWide();
```
#### Bronnen
Dler Ari. (2018, June 27). Learn these core JavaScript concepts in just a few minutes. FreeCodeCamp.org; [freeCodeCamp.org](http://freecodecamp.org/). [https://www.freecodecamp.org/news/learn-these-core-javascript-concepts-in-just-a-few-minutes-f7a16f42c1b0/](https://www.freecodecamp.org/news/learn-these-core-javascript-concepts-in-just-a-few-minutes-f7a16f42c1b0/)

Ivaylo Gerchev. (2014, December 2). Demystifying JavaScript Variable Scope and Hoisting. [Sitepoint.com](http://sitepoint.com/); SitePoint. [https://www.sitepoint.com/demystifying-javascript-variable-scope-hoisting/](https://www.sitepoint.com/demystifying-javascript-variable-scope-hoisting/)

Kevin Chisholm (2013, February 13).  What is the difference between scope and context in JavaScript. Blog:  [https://blog.kevinchisholm.com/javascript/difference-between-scope-and-context/#:~:text=Context](https://blog.kevinchisholm.com/javascript/difference-between-scope-and-context/#:~:text=Context) is related to objects,to which a function belongs.

Rascia, T. (2018, February 20). Understanding Variables, Scope, and Hoisting in JavaScript. DigitalOcean; DigitalOcean. [https://www.digitalocean.com/community/tutorials/understanding-variables-scope-hoisting-in-javascript#:~:text=Scope in JavaScript refers to,declared inside of a block](https://www.digitalocean.com/community/tutorials/understanding-variables-scope-hoisting-in-javascript#:~:text=Scope%20in%20JavaScript%20refers%20to,declared%20inside%20of%20a%20block)

‌Scope - MDN Web Docs Glossary: Definitions of Web-related terms | MDN. (2020, September 15). [Mozilla.org](http://mozilla.org/). [https://developer.mozilla.org/en-US/docs/Glossary/Scope](https://developer.mozilla.org/en-US/docs/Glossary/Scope)