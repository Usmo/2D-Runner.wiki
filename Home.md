Welcome to the 2D-Runner wiki!

Tänne tulisi wiki meidän pelistä, joka tehdään Unityn avulla.

Projektin alkuasennus ohjeet:

Tässä oletetaan, että git bash tai vastaava ohjelma on asennettu, ssh-avaimet luotu ja lisätty omalle github tilille.

1. lataa unity hub ja editorin 2021 lts versio (2021.3.9f)
2. Anna Asmolle github accounttisi email, jotta sinut voidaan lisätä as collaborator
3. Avaa git bash valitsemaasi kansioon projektia varten
4. Anna komento: 
git clone ssh git@github.com:Usmo/2D-Runner.git  **HUOM KOPIO SSH-LINKKI ÄLÄ HTTP:tä!!**
5. Hae unity hubissa Open project-nappulalla kyseinen projektikansio. Unity luultavasti avaa kyseisen projektin automaattisesti ja hetken aikaa latailee kaikki tarvittavat kirjastot ja paketit.
6. Ready to gouuu! Ensimmäisellä käynnistyksellä editori ei lataa mitään sceneä, eli sellainen pitää valita Scenes kansiosta.
7. EXTRA BONUS STEP: Lataa ja kokeile Unityn 2D esimerkkiprojektia, jotta saat pienen tarttumapinnan unityyn. Siitä voi myös myöhemmin ottaa hieman inspiraatiota omaan toteutukseen.
Esimerkkiprojekti löytyy unity hubista: klikkaa "New Project" ja valitse 2D Platformer Microgame

Wow:
!Meijän Dailyt tarkottaa kaks kertaa viikossa!
Käytetäänkö scrumia? Dailyt, sprintit, sprint reviews, sprintin kesto?
- jos käytössä sprint, mikä max määrä issueita per hlö sprintin aikana.
- tärkeet päätökset porukalla. democracy. Jos tasan tehdään coin flip.
- Mielellään kaksi dailyä viikon aikana. Voi olla joskus kolme. 9:30 keskiviikkoisin, sunnuntaisin klo 18. Dailyt käydään discordin voicechatin välityksellä ja tehdään Slackiin yhteenveto dailystä Bothan ohjeiden mukaan.
- 2 viikon sprintit. Sprint review, sprintin jälkeen keskiviikkoisin dailyn jälkeen 9:30->
- Featurebranchit nimetään issuenumeroiden mukaan. Merget rebase tyylillä. Katso https://www.atlassian.com/git/tutorials/merging-vs-rebasing
- Kahdesti viikossa yhteinen aika, jolloin ollan discordissa saatavilla voice channelissa. Tiistai: 9.30-12.00 Perjantai: 9.30-12.00


Dod:
Mikä on meidän mielestä valmis issue? Onko unit testit tehty? Koodikatselmointi? Testaako joku muu? Onko koodi dokumentoitu hyvin? Meneekö testit läpi?
- Unit testit luotu featurelle
- Koodi on tarkastettu toisen toimesta
- Koodin metodit on jotenkin dokumentoitu kommenteissa (esim koodiblokeittain)
- Featuren koodi läpäisee automaattiset testit

Technical stack:
Unity, GitHub, GitHub Actions.

