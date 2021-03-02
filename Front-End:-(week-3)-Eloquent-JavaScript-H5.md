## Higher-Order Functions

**Abstractions vocabulary** verbergt en geeft ons de mogelijkheid om over problemen in een abstracte en hogere level te praten en te interpreteren. Dus niet concreet en gedetailleerd maar kort abstracte en krachtige woorden gebruiken. 
In code is dit wat abstracter maar je kan de voorbeeld hieronder nemen:
Wij willen een array met string van 5 units, hiervoor gebruiken een we een repeat function met daarin een arrow function die de strings vijf maal gaat aanmaken en in de array stopt.
```js
let labels = [];
repeat(5, i => labels.push(`Unit ${i + 1}`));
console.log(labels);
// → ["Unit 1", "Unit 2", "Unit 3", "Unit 4", "Unit 5"]
```
Deze functies zijn gemaakt met High-Oder Functions, omdat we een functie gebruiken binnen een functie. Deze functies kunnen argumenten vasthouden door ze te ontvangen of te returnen. Binnen zo een functie kunnen we ook abstracte code typen zodat de code kort en krachtig is.

High-Order Functions zijn praktisch als je dat wilt filteren van een array obejct, dit wordt volgens ESJ meestal met een `for each` loop en met de `filter` method uitgevoerd. Er wordt ook laten zien dat je deze twee methods kan gebruiken binnen een `map` method. Hiermee transformeer je je resultaat zodat je nog specifieker kan filteren door de data heen.

Naast de High-Order function `filter` en `map`  is ook een `reduce`. Dit helpt ons om array values om te zetten in een value.

Er is ook een High-Order function `some` method dat een een tester nodig heeft om een value/object terug te krijgt als dat  `true` binnen de data.

De for/of loop is gemaakt om problemen te vermijden van de UTF-16, dit zijn characters die meer dan twee units nodig hebben, zoals de emoji. (Met kunnen we de code opvragen van een emoji character`codePointAt(0)`.)

Tot slot als wij de aantal willen weten wat van bepaalde groepen in een data kunnen gebruik maken van de `countBy(items, groupName){}`.

#### Bronnen
Programming with Mosh. (2018). JavaScript Array Reduce [YouTube Video]. In YouTube. [https://www.youtube.com/watch?v=g1C40tDP0Bk](https://www.youtube.com/watch?v=g1C40tDP0Bk)
