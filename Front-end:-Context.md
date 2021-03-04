Context gaat samen met de this keyword in de browser gaat deze keyword samen met de window en bij node.js is het global. Volgens Lukas Gisber Dubé  is context (this) alleen relevant als het binnen functie draait (freeCodeCamp.org, 2018). Dus om gebruik te maken van de context moet je een object hebben aangemaakt met daarin variabelen waardoor je met de this keyword toegang hebt tot alle properties binnen het (aangemaakt) object. Binnen zo een object kan constructors opvragen en manipuleren met de context keyword. Binnen zo een object kan je ook een pitfall maken waardoor je functies calls nestelt.

Als je this gebruikt kan je het gedrag van de uitvoering veranderen(Cunningham, 2020).  


#### Bronnen

L. G. Dubé (2018, December 21). How to understand the keyword this and context in JavaScript (L. G. Dubé, Ed.). FreeCodeCamp.org; freeCodeCamp.org. https://www.freecodecamp.org/news/how-to-understand-the-keyword-this-and-context-in-javascript-cd624c6b74b8/

Morr, R. (2013, August 16). Understanding Scope and Context in JavaScript | Ryan Morr. [Ryanmorr.com](http://ryanmorr.com/). [http://ryanmorr.com/understanding-scope-and-context-in-javascript/](http://ryanmorr.com/understanding-scope-and-context-in-javascript/)

Cunningham, L. (2020, November 7). Understanding Context in JS - The Startup - Medium. Medium; The Startup. [https://medium.com/swlh/understanding-context-in-js-eceb5ef1fa75](https://medium.com/swlh/understanding-context-in-js-eceb5ef1fa75)