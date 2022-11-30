Welcome to the 2D-Runner wiki!

Latest playable build can be found here: https://usmo.github.io/2D-Runner/

Projektin alkuasennus ohjeet tiimiläisille:

Tässä oletetaan, että git bash tai vastaava ohjelma on asennettu, ssh-avaimet luotu ja lisätty omalle github tilille.

1. lataa unity hub ja editorin 2021 lts versio (2021.3.9f)
2. Anna Asmolle github accounttisi email, jotta sinut voidaan lisätä as collaborator
3. Avaa git bash valitsemaasi kansioon projektia varten
4. Anna komento: 
git clone ssh git@github.com:Usmo/2D-Runner.git
5. Hae unity hubissa Open project-nappulalla kyseinen projektikansio. Unity luultavasti avaa kyseisen projektin automaattisesti ja hetken aikaa latailee kaikki tarvittavat kirjastot ja paketit.
6. Ready to gouuu! Ensimmäisellä käynnistyksellä editori ei lataa mitään sceneä, eli sellainen pitää valita Scenes kansiosta. Tässä tapauksessa Unityn tiedostohallinnassa kaksoisklikkaa SampleScene nimistä tiedostoa Assets/Scenes/ kansiossa.
7. EXTRA BONUS STEP: Lataa ja kokeile Unityn 2D esimerkkiprojektia, jotta saat pienen tarttumapinnan unityyn. Siitä voi myös myöhemmin ottaa hieman inspiraatiota omaan toteutukseen.
Esimerkkiprojekti löytyy unity hubista: klikkaa "New Project" ja valitse 2D Platformer Microgame

Wow:
- Sprintin aikana väh. 2 issueta per hlö.
- Tärkeät päätökset demokraattisesti porukalla. Jos menee tasan tehdään coin flip.
- Kaksi daily-tyyppistä tapaamista viikon aikana. Klo 9:30 keskiviikkoisin ja sunnuntaisin klo 18. Dailyt käydään discordin voicechatin välityksellä ja tehdään Slackiin yhteenveto dailystä Bothan ohjeiden mukaan.
- Sprintin kesto 2 viikkoa. Sprint review tehdään sprintin jälkeen keskiviikkoisin dailyn jälkeen 9:30->
- Featurebranchit nimetään issuenumeroiden mukaan. Merget rebase tyylillä. Katso https://www.atlassian.com/git/tutorials/merging-vs-rebasing
- Commit-viesteissä annetaan kyseisen issuen viite, johon commit liittyy.
- Lisäksi kahdesti viikossa yhteinen aika, jolloin ollaan saatavilla discordin voice channelissa. Tiistaisin: klo 9.30-12.00 Perjantaisin: klo 9.30-12.00


Dod:
- Unit testit luotu featurelle
- Koodi on tarkastettu toisen tiimiläisen toimesta
- Koodin metodit on jotenkin dokumentoitu kommenteissa (esim koodiblokeittain)
- Featuren koodi läpäisee automaattiset testit

Technical stack:
Unity, GitHub, GitHub Actions.

Project requirements can be found here: [Project Requirements](https://github.com/Usmo/2D-Runner/wiki/Project-Requirements)
