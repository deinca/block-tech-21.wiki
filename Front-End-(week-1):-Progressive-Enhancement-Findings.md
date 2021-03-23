Progressive Enhancement is een methode/manier om een website te maken op de meest efficiënte manier en is bedoeld dat de ervaring wordt verbeterd, versimpeld en toegankelijk is voor elke soort gebruiker. Het wordt niet alleen gericht op de gebruiksvriendelijkheid maar ook naar een zo goed mogelijk functionele component/feature. 
Progressive Enhancement maakt je met The Basics of Web Technologies (dat is de Document Object Model en zijn objecten in JavaScript zijn de grote onderdelen hiervan). Dit gebruiken we om de blauwdruk te maken zodat andere mensen die jou component een complexe taak uit kunnen voeren of eraan bouwen. 

De Progressive Enhancement past je toe in drie lagen, elke laag is afhankelijk van elkaar. Deze lagen ga ik onderbouwen door mijn feature gebruiken en onderdelen van een taart als metaphor.

![Proggresive Enhancement metafore Cake from shopify](https://cdn.shopify.com/s/files/1/0533/2089/files/partners_blog_progressive_enhancement_hero_e1db29d2-6a0e-4df9-8ed9-5888d27940e0.gif?v=1487161323&width=1024)

## Laag 1 HTML = Cake
Zo begin je eerst met een nette en kloppend semantische HTML te bouwen. Dit zorgt ervoor dat de website toegankelijk is voor mensen met een beperking (zoals slechtziende blinde, dooven of motorische stoornissen) en robotachtige gebruikers (zoals screenreaders, zoekmachines en artificial intelligence).

### Voorbeeld van mijn platte html
De gebruikers kunnen altijd gebruik maken van mijn profiel pagina om een profiel aan te maken zonder CSS en Client-Javascript.

![Platte HTML Feature Deiver](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/9fb3acc0-0746-4607-8b1a-c9ded451a6d3/Platte_html.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210323%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210323T002048Z&X-Amz-Expires=86400&X-Amz-Signature=1c0b45d2520808e3d9802ec446efffa1f4cc44bfabc6f108f3823798b346c8b7&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Platte_html.png%22)
[Gif-bestand Bekijken](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/4b291f2b-bd5b-4db3-9782-5407b76507c9/Platte-html-faster.gif?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210323%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210323T042749Z&X-Amz-Expires=86400&X-Amz-Signature=10923efd6063af2ff219756a5fa0f835cd6b2e304c0921e04b28e740383e3822&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Platte-html-faster.gif%22)
> Gebruik de sneltoetsen `ctrl` of `cmd` om de pagina in een aparte tabblad te openen. 

#### Code inzien
Zie mijn code:
<details><summary>CLICK ME</summary>
<p>

```html
<body>
   <header>
      <h1> <a href="/home">iCu matching app</a></h1>
      <nav>
         <h2>Menu</h2>
         <ul>
            <li> <a href="/home">Gamers </a></li>
            <li> <a href="/matches">Matches</a></li>
            <li> <a href="/profile">Profiel Bewerken</a></li>
         </ul>
      </nav>
   </header>
   <main>
      <article>
         <h2 class="content-center">Profiel pagina</h2>
         <p class="content-center">Hallo iCu Gast! om te kunnen matchen met andere gamers, is het nodig dat je hieronder je gegevens aan ons door geeft. </p>
      </article>
      <article class="form-box">
         <h2>Profiel gegevens bewerken</h2>
         <form id="profile-form" action="/profile" method="post" enctype="multipart/form-data">
            <h3>Stel een profiel foto in:</h3>
            <p><label for="image">Profiel foto uploaden:  <span id="imageSpace"><img class="ava-prvu" src="/static/images/def-gamer.png" id="avatarPreview" alt="Avatar preview"></span><input id="image" type="file" name="filename" accept="image/*" required=""></label></p>
            <h3>Stel je profielnaam in:</h3>
            <p><label for="name">Vul je naam:  <input type="text" id="name" name="username" placeholder="Voorbeeld Naam"></label></p>
            <h3>Stel je favoriete game in:</h3>
            <p>
               <label for="games">
                  Kies uit: 
                  <select id="games" name="game" required="">
                     <option value="" selected="">Voorbeeld Game... </option>
                     <option>Apex</option>
                     <option>Tekken</option>
                     <option>COD Warzone</option>
                     <option>Mortal Combat</option>
                     <option>Leage of Legends</option>
                  </select>
               </label>
            </p>
            <h3>Stel je favoriete character in:</h3>
            <p><label for="favmain">Vul de naam van je favorite character:  <input id="favmain" type="text" name="character" placeholder="Voorbeeld Character"></label></p>
            <section>
               <p><button class="button massage" type="submit" id="extraCheck">Opslaan</button><span class="hide" id="massage"></span></p>
            </section>
         </form>
      </article>
   </main>
   <footer>
      <p>Copyright iCu 2021</p>
   </footer>
   <script src="/static/public/functions.js"></script>
</body>
```
</p>
</details>


## Laag 2 CSS = Glazuur 
De tweede laag is gericht op een gebruiksvriendelijke presentatie van een website. Deze document moet ook begrijpelijk zijn voor de gebruikers die het willen bewerken.

### Voorbeeld van mijn feature met CSS
Door CSS pas ik toe zodat de eind gebruiker een beter layout krijgt te zien.
 
![Voorbeeld van mijn feature met CSS](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/e880406c-2c8c-484b-ac2a-9947ddfbf717/Platte_css.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210323%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210323T003341Z&X-Amz-Expires=86400&X-Amz-Signature=91503b4f6608e9bb372b16a709125cc4b897b01c3047a90c5e2b97ff6f8acc45&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Platte_css.png%22)
[Gif-bestand Bekijken](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/b0925992-9f48-4797-ae89-12ff1d4258e9/Platte-css-faster.gif?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210323%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210323T042838Z&X-Amz-Expires=86400&X-Amz-Signature=8f79d99778891dc61ac9ce1b45f626524873e5ae6bd8fc097a322c34e017581e&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Platte-css-faster.gif%22)


#### Code inzien
Zie code door hier [te klikken](https://github.com/deinca/block-tech-21/blob/main/static/public/styles.css)
> Gebruik de sneltoetsen `ctrl` of `cmd` om de pagina in een aparte tabblad te openen. 


## Laag 3 JavaScript = Kaarsjes en toppings
Bij deze laag wordt er (Client)JavaScript gebruikt om de enhancement te verbeteren door aan de eindgebruiker de mogelijkheid te geven dat ze een bepaalde functionaliteiten kunnen uitvoeren die hun ervaring verbeterd (door de interactie te versimpelen of dynamisch te maken). Dit is puur gemaakt voor een eindgebruiker die geen beperkingen hebben.

### Voorbeeld van mijn feature met toegepaste PE Client JS
In mijn geval heb ik de client JavaScript gebruikt om de eindgebruikers te helpen zodat ze het profiel formulier zo goed mogelijk in te vullen voordat het opgeslagen wordt in de database. De feature kan nu dynamischer gebruikt worden doordat de gebruiker een interactie ziet tijdens het invullen van het formulier. De gebruiker krijgt de net geüploade foto te zien en de gebruiker wordt met een bericht vriendelijk gevraagd om alle velden in te vullen. Tijdens het invullen van een veld in de formulier wordt de gebruiker begeleid met de kleur groen als hij een veld goed heeft ingevuld. Als de veld niet is ingevuld of niet geldig is dan wordt dit de kleur rood aangegeven.

![Voorbeeld van mijn feature met P.E. javascript](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/d696a6fd-b930-4d7e-9258-7304120d97f1/PE_JS.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210323%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210323T004854Z&X-Amz-Expires=86400&X-Amz-Signature=62eebca5e4c0b1a853bce966108c9cf5079d5c0ef1e76a5bec0ca91059bb8e67&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22PE_JS.png%22) 
[Gif-bestand Bekijken](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/c1354d2f-23ac-417d-b8fa-a0156e8d9d8c/Pe-js-v2.gif?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210323%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210323T042845Z&X-Amz-Expires=86400&X-Amz-Signature=94d292f9bd6e24f4e0f174e857b0ae702c7e21f6decf6bfbfe058debea152d6f&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Pe-js-v2.gif%22)


#### Code inzien
Zie code door op het volgen te klikken: [JavaScript](https://github.com/deinca/block-tech-21/blob/main/static/public/functions.js)
> Gebruik de sneltoetsen `ctrl` of `cmd` om de pagina in een aparte tabblad te openen. 

### Mijn feature bezoeken
U kan de app zelf bezoeken door op volgende link te klikken: [Feature uitproberen](https://icu-app.herokuapp.com/profile).

### Bronnen

[Dwyer, S](https://www.smashingmagazine.com/author/sam-dwyer/). (2009, 22 april). Progressive Enhancement: What It Is, And How To Use It? SMASHING MAGAZINE. [https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/](https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/)

Veroude, S. (2015). Ontwikkelen met progressive enhancement · Fronteers. [Fronteers.nl](http://fronteers.nl/). [https://fronteers.nl/blog/2015/05/ontwikkelen-met-progressive-enhancement](https://fronteers.nl/blog/2015/05/ontwikkelen-met-progressive-enhancement)

Craig, W. (2011, February 11). Progressive Enhancement 101: Overview and Best Practices. WebFX Blog. https://www.webfx.com/blog/web-design/progressive-enhancement/