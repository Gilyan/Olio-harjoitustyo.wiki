K: - animaatiot toimimaan jotenkin, kuvat vaihtumaan oikeilla hetkillä -> evoluutio oikein

J: - kun ikä on x ja kaikki laskurit on 80+, jos lihaa enemmän -> lihis, jos kasviksia -> kasvis

J: - pallopeli kuntoon

J: - peleistä pisteet oikein pääpelin puolelle

M: - poista settingsit

J/M/K: - koodin siivous


KOMMENTOINTI KUNTOON KAIKILTA PERKELE

- Oliogotchin animaatiot on toteutettu xamlissa käyttäen Storyboardia (ObjectAnimationsUsingKeyFrames)

- Alunperin oli tarkoitus toteuttaa Image-objektin animointi c# puolella päivittämällä siihen uusi kuva 
määritellyin väliajoin, mutta se osoittautui todella työlääksi, sillä aika ei ollut sama kaikkien framejen
välillä // ja helvetti niiden add.children paskojen kanssa plus kaikkia piti sitten kutsua erikseen ja ja ja... 40 riviä koodia yhteen 10 kuvan animaatioon :D

- Olion animaatio koostuu siis useasta erillisestä kuvasta 

- GameView.xamlissa on Image-tyypin kenttä, johon päivitetään ikkunaa ladatessa olion tyyppiä vastaava
animaatio (haetaan olio-luokan edustajan string tyyppinen muuttuja Ani, joka on samalla x:key arvo sen tyypin animaation kutsuntaan). 

- Kaikki animaatiot on määritelty Window.Resources:in alle, jotta niitä voidaan kutsua haluttuina hetkinä koodin puolelta GameView.xaml.cs tiedostossa. // eikä kannata yrittää mistään muualta koska joutuu ensin määrittelemaan sen polun resursseihin...

- Käytetään kahta Storyboard muuttujaa: käynnistettäessä ladattavaa sb-nimistä, sekä evo-niminen muuttuja, joka otetaan käyttöön sb-muuttujan sijaan Evolve-nappia painettaessa. Alkuperäinen sb Storyboard pysäytetään ja sen jälkeen Image-kenttään alustetaan ja otetaan käyttöön uusi evo- niminen Storyboard muuttuja. Storyboardin lähdettä (source) ei pysty muuttamaan dynaamisesti (siksi kaksi muuttujaa). // Ei vaan pysty. Tuli kokeiltua rankasti (ಥ﹏ಥ)

- Evolve-nappia painamalla Oliogotchin otus kehittyy seuraavaan muotoon sen syömän ruuan perusteella:
jos se on syönyt enimmäkseen lihaa, siitä tulee lihansyöjä
kasviksia syöttämällä siitä tulee kasvinsyöjä
jos sekä lihaa että kasviksia on syötetty suunnilleen yhtä paljon, siitä tulee sekasyöjä

- Evolve -nappi on näkyvissä ainoastaan silloin, kun olio on perusmuodossaan (slime) ja sillä on kaikissa kolmessa pääarvossaan (Happiness, Hunger, Cleanliness) yli 60 pistettä. Nappi piilotetaan, jos arvot laskevat tämän alapuolelle tai olio muuttaa muotoaan.
