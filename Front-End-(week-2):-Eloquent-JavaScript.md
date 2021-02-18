## Chapter 15: Handling Events
### Samenvatting
Om een events te kunnen tracken/handle als je ergens op click bijvoorbeeld dan kan je het beste de  `.addEventListener(‘event’,  function())` method gebruiken.  Samen met de `let tagEllement = document.querySelector(“tag ellement”)` method kun je meer event handlers aan de DOM node(tag) toevoegen. Je kan ook de event(s) handler(s) verwijderen door `.removeEventListener(‘event’,  function())` te gebruiken.
Verder kan je aan een event handler een object argument doorgeven in een string waardoor die een bepaalde type handeling kan luisteren, die in een array is gezet.

Event handler kunnen zich binnen een content element (tag) verspreiden. Om dit te laten stop gebruik je dan `.stopPropagation(“”)` method. Dit kan je gebruiken als je een button hebt die binnen een clickable element zit. Met de target kan je de event handeling specifieker bepalen. 
De event handler kunnen ook functies uitvoeren als er een bepaalde toets op je toetsenbord wordt gedrukt `keyup || keydown`. 
Wil je specifieke event handeling uitvoeren moet je de `.clientY || .clientX` gebruiken. Wil je de muis gebruiken om een iets laten schuiven dan gebruik je `mousemove`.

Voor touchscreen is er andere event types, hiervoor gebruik je `”touchstart”` `”touchemove”` en `”touchend”`.
Je hebt ook een scroll event type handler, wat geld voor het scrollen binnen een pagina.
Voor formulier kan je  event type `“focus ” / “blur”` gebruiken om bepaalde handelingen uit te voeren deze actief of inactief is.
Je kan een de event types `load` `beforeload` samen met returnValue propety gebruiken om een pagina eerst te laten laden en of een pagina laten herstarten.

Aparte javascript bestanden hebben geen interacties met de main javascript zo kan je het beste met de event handlers en event loops.

Het beste manier om een timer te maken volgen EJS is door een `setInterval` `clearInterval te gebruiken`

Tot slot is het belangrijk om te weten dat je `setTimeout()` en `clearTimeout()` kan gebruiken, bij de event handlers, om de snelheid van je website niet te belemmeren.


## Chapter 18: HTTP and Forms
### Samenvatting
Wanneer er een URL wordt bezoekt via de browser dan gebeurt er de volgende:
* de browser
 1. browser kijkt of de adres bestaat en is aangesloten aan server
 2. maakt hij contact met een TCP connectie met een http port
 3. als de server bestaat wordt wordt de browser en de server verbonden

* de server
 1. de server ontvangt de request
 2. de server zendt een response met de verbindings-info als `HEAD` en de HTML document als`BODY`

Zo wordt er GET resources(file) method gebruikt, naast deze methode heb je ook:

* `POST`:  verstuurd informatie terug aan de cliënt.
* `PUT`:  maar een update door een bestand de vervangen of aan te maken.
* `DELET` :  is een request om een bepaalde data te verwijderen  en kan zijn dat de server het weigeren.

Binnen de HEAD worden de volgende gegeven doorgegeven aan de client:
* Versie, status 200> ok 400> fout 500>error, grote bestand, type bestand  en datum.

Bij formulieren gebruik je de `POST` method.

Met de `Fetch` functie geeft je een `promise` met de specifieke informatie die je aan de server hebt aangevraagd.

De browser kan on beschermen voor script dat wordt opgevraagd naar een andere domain. Dit wordt weergegeven in `HEAD`.

De HTTP kan ook bepaalde bewaren in de client dit heet caching resources.

HTTPS is een manier om je domain adres te  certificeren zodat er geen misbruik kan worden gemaakt van jouw domeinnaam. 

De meeste gebruikte attributes binnen een input form volgens EJS zijn:
* `text` - `password` - `checkbox` - `file` - `radio`

en de meest gebruikte form tags zijn : 
* `<textarea>`  `<select>`

Binnen de een form kan er een `focus ` en een `blur ` toegepast worden.

Alle formuliervelden kunnen worden uitgeschakeld worden met de attributen `disabled`

Door de fomulier velden een naam te geven kan je ze laten gebruiken als een array met nummer en namen.
`<input type="text" name="name"><br>`

Bij een formulier submit kan je een event `preventDefault()`function toepassen als je een input veld wilt opslaan dit kan gebruiksvriendelijk zijn voor de eindgebruiker.

Binnen een textveld kan je de cursor (Type indicator) van plaats veranderen door de volgende properties: `selectionStart ` `selectionStart `

Je kan een input zetten binnen een label.

Binnen een select formulier veld kan je meerderen kiezen door multipele te gebruiken.

Met een attribute `<input type="file">` 

Je kan in de browser gebruik maken van de gelimiteerde `localStorage ` object, dit maakt het mogelijk dat je mogelijke functies blijft draaien als je iets anders aan het doen ben binnen de ruimte of een formulier.
Naast de `localStorage` heb je de `sectionStorage`

