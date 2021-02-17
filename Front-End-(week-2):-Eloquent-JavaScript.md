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