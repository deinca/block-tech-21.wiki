# Werken met Git en Github
Hieronder heb ik een korte uitleg voor mezelf gezet om te kunnen werken met Git en Github om via de CLI.

Allereerst moeten we kijken of we verbonden zijn met onze Github account:
* `git config --global user.name`
* `git config --global user.email`

Zorg ervoor dat je:
* 1. je repo cloned `git clone name-rapo or URL`
* 1. je in de geclonede folder zit `cd name-file`
* 2. je de informatie pull `git pull name-repo or URL`
* 3. je alle bestanden bij de bewerking door eerst te controleren met `git status` of toegeven als bestanden niet toegevoegd zijn door: `git add .` alle bestande of één  `git add FILENAME`
* 4. geef je bewerkingen aan door `git commit -m "Your modifications" -m "Your description"`
* 5. als je klaar bent met al die stappen kan je via de CLI je werk **pushen** door `git push name-rapo or GIT-URL`

Bronnen voor beginners
* [hello-word getting-started github](https://guides.github.com/activities/hello-world/)
* [Documentation github](https://guides.github.com/features/wikis/#creating-your-wiki)
* [Github git-flow uitleg](https://guides.github.com/introduction/flow/)