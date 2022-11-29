Git komentojen järjestys.

Varmista että main on ajantasalla.
```git pull```

Luo uusi branch ja siirry sinne: ```git checkout -b <branchname>```
**Käytä nimenä pelkästään issuen numeroa. Esim. issue 5 olisi:** ```git checkout -b 5```

Tee muutokset Unityssä tai valitsemallasi koodieditorilla.

Lisää kaikki muutokset paikalliseen branchiin komennolla:
```git add .```

Lisää commit messageen **issuen numero** komennolla:
```git commit -m "#<issuenro> Commit message"```

**Esimerkiksi issuelle 5, komento olisi** ```git commit -m "#5 Change background color```

Voit nyt lisätä branchin remote repoon komennolla:
```git push```

Jos käytit edellämainittua komentoa mene seuraavaksi GitHubiin ja luo pull request.
Lisää pull requestille reviewer, assignee ja luo request.

Voit siirtyä takaisin main branchiin komennolla:
```git checkout main```

Muista päivittää paikallinen repo onnistuneen mergen jälkeen:
```git pull```


Jos kaikki menee metsään, etkä voi ladata muutoksia remotesta main branchiisi, voit poistaa **KAIKKI** paikalliset muutokset komennoilla:

```git reset –hard```
ja
```git clean -fxd```

Tämän jälkeen voit taas pyytää muutokset mainista komennolla ```git pull```


