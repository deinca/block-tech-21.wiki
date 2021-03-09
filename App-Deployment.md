![Heroku Visual](https://coralogix.com/wp-content/uploads/2020/05/Heroku-Monitoring-Logging-700x365.png)

> (Heroku Logs - The Complete Guide, 2020)

Voor het **deploy** van mijn applicatie wil ik gebruik maken van Heroku omdat ik niet een applicatie heb die ik commercieel maar ook niet officieel (international) wil en ga lanceren. Hiervoor heb ik een aantal bronnen gezocht en bezocht om mij hierop gaande weg te helpen.

## Heroku documentation bronnen
* [The Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli)
**Deploy App with Heroku in Spanish**

Deze bron heeft mij geholpen om mijn app te kunnen deploying in heroku
* [Node, Express y MongoDB Deployment a Heroku y MongoDB Atlas](https://www.youtube.com/watch?v=dr-vDIOw2As)
Met deze tutorial kon ik ver komen en alles goed begrijpen en te weten gekomen dat ik de `.env` variabelen heel specifiek moet instellen via heroku of de heroku CLI.

Maar er kwam een error H10 😠 🤯 ...

Hierdoor heeft het mij 7 uur gekost om dit **stapje** werkend te krijgen via heroku... ik heb daarom de volgende bronnen verzameld als legacy mocht er ooit iemand in de knoop komen kan ik deze heilige bronnen hierin delen omdat ze handig om te weten waarom het fout ging.

### Fixing error H10 on heroku

👍 Bronnen die **heel nuttig** waren 
**Procfile setting** (Allemaal Engels)
* [Deploy Node.JS Apps to Heroku](https://www.youtube.com/watch?v=AZNFox2CvBk)
* [Causes of Heroku H10-App Crashed Error And How To Solve Them | Top 3 error newbies always have](https://www.youtube.com/watch?v=68iCwSmSIvA)
* [Deploy your first App with Heroku and Node.js](https://www.youtube.com/watch?v=MxfxiR8TVNU&t=223s)

👎 Bronnen die wat minder relevant waren voor mij maar mij wel voor inspiratie hielp om verder te zoeken op bepaalde termen

* [Causes of Heroku H10-App Crashed Error And How To Solve Them](https://dev.to/lawrence_eagles/causes-of-heroku-h10-app-crashed-error-and-how-to-solve-them-3jnl#:~:text=This%20error%20is%20thrown%20in,App%20crashed%20error%20code%20message.)

* [Preparing a Codebase for Heroku Deployment](https://devcenter.heroku.com/articles/preparing-a-codebase-for-heroku-deployment)
niet veel aan de doc gehad van heroku zelf... maar goed..
* [https://devcenter.heroku.com/articles/error-codes#h10-app-crashed](https://devcenter.heroku.com/articles/error-codes#h10-app-crashed)
* [npm scripts](https://docs.npmjs.com/cli/v7/using-npm/scripts)

### Fixing error H13 on heroku
Ik kwam de volgende dag achter dat ik er connecties errors waren via mijn app hiervoor heb ik de onderstaande bronnen gebruikt om mijn connectie te verbeteren

* [TUTORIAL: Configuring Your IP Whitelist in MongoDB Atlas](https://www.youtube.com/watch?v=leNNivaQbDY)

* [Mongoose Connections](https://mongoosejs.com/docs/connections.html)

* [H13 issue github](https://github.com/Automattic/mongoose/issues/9732)

* [H13 - Connection closed without response](https://devcenter.heroku.com/articles/error-codes#h13-connection-closed-without-response)

### Fixing updating error
Ook kwam ik er achter dat ik een findAndModify parameter moest zetten bij de conection object in mijn index.js.
Dit heb ik opgelost door dit toe te voegen:
mongoose.connect(uri, { `useFindAndModify: false `}); 
* [Deprecation Warnings: findAndModify()](https://mongoosejs.com/docs/deprecations.html#findandmodify)

### Fixing uploading file middleware for mongoDb multer node.js
* [How to upload/store images in MongoDB using Node.js, Express & Multer](https://bezkoder.com/node-js-upload-store-images-mongodb/#Create_middleware_for_uploading_038_storing_image)

* [Heroku file upload](https://stackoverflow.com/questions/43336112/heroku-file-upload#:~:text=1%20Answer&text=Heroku's%20%22ephemeral%20filestystem%22%20is%20due,app%20restarts%20and%20multiple%20dynos.)

## In het kort
Het is belangrijk dat je kijkt naar:

je `package.json` -> chek of je `"start": "node index.js",` goed is ingesteld en of je de node enige versie heb staan.

je `.env` kijkt en daar je `URI_DATABASE` heb staan want die heb je nodig voor de env variabelen in heroku.

je index.js en kijk goed hoe je je .env PORT en HOST terug koppelt en zet het in variabelen 

je dat een `Profile` heb aangemaakt met  daarin letterlijk ZO! : `web: node index.js`

en dat je de variabelen in heroku goed de spelling checkt en of je niet overbodige onnodige fouten maakt bij het aanmaken van de env variabelen.