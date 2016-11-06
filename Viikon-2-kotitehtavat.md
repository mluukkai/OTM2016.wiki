Tässä olevat tehtävät tehdään etukäteen. Laskareissa tehdään lisäksi paikanpäällä ryhmissä [täällä](https://github.com/mluukkai/OTM2016/wiki/Viikon-2-paikanpaalla-tehtavat)

**HUOM:** tällä ja tulevilla viikoilla tehtäviä ei palauteta vaan ne käsitellään ryhmittäin laskaritilaisuuden alkupuolella.

Tehtävät 1 ja 2 käsittelevät [viikon 2 kalvojen](https://github.com/mluukkai/OTM2016/tree/master/luennot/luento2.pdf?raw=true) 17-44 asiaa. Tehtävissä 3-4 tutustutaan komentorivin käyttöön. Tehtävissä 5-7 tehdään [viikon 1 laskareista](https://github.com/mluukkai/OTM2016/wiki/Viikon-1-paikanpaalla-tehtavat) tuttuja yksikkötestejä.

## Tehtävien palauttaminen

Muut tehtävät (ellei tehtävässä muuta sanota) palautetaan tulemalla paikalle laskaritilaisuuteen.

### Ohjelmointitehtävät

Kurssin ohjelmointiin liittyvät tehtävät palautetaan TMC:n kautta.  Huom: Toisin kuin kurssilla muilla ohjelmointikursseilla, TMC ei tarkasta tämän kurssin tehtävien oikeellisuutta. Palauta tehtävä palvelimelle siinä vaiheessa kun tehtävä on mielestäsi valmis. Osa tehtävistä tarkastetaan myöhemmin.

**TMC-tehtävien deadline on perjantai 11.11. klo 23:59**

Jos et ole vielä asentanut TMC:tä, tee asennus seuraten Ohjelmoinnin perusteiden kurssisivun [https://www.cs.helsinki.fi/group/java/s16/](https://www.cs.helsinki.fi/group/java/s16/) ohjetta,

Valitse NetBeansin TMC-asetuksista palvelimeksi _https://tmc.mooc.fi/hy_ ja kurssiksi _hy-otm-s2016_. Kun teet käyttäjätunnusta TMC:hen, käytä opiskelijanumeroasi käyttäjätunnuksena.

### Nappi testien suoritukseen

Kurssin testaustehtäviä varten kannattaa Netbeansiin lisätä aktiivisen projektin testit suorittava nappi. Kyseessä on samanlainen "musta silmä" kuin TMC-pluginin lisäämä testien suoritusnappi. TMC:n lisäämä nappi ajaa toki myös testit, mutta sen myös ehdottaa aina testien läpi mennessä tehtävien palauttamista palvelimelle. Tarkoitus on kuitenkin tehdä palautus vasta kun kaikki testit ovat valmiina.

Lisää testausnappi painamalla työkalupalkin kohdalla hiiren oikeaa nappia ja valitsemalla Customize, ja etsimällä nappi avautuvalta listalta:

![](https://github.com/mluukkai/otm2016/raw/master/img/lh2-1.png)


## 1

Tietojenkäsittelytieteen laitoksen ohjelmistotuotantoprojektien hallinnointia varten tarvitaan tietojärjestelmä, jonka tulisi tukea seuraavanlaista toiminnallisuutta.

> Ennen lukukauden alkua asiakkaat lähettävät perustettaville ryhmille tehtäväkuvauksia, jotka vastuuhenkilö laittaa ilmoittautumisen alkaessa näkyville. Kukin opiskelija ilmoittautuu johonkin ryhmään. Ilmoittautumisen yhteydessä opiskelijan tiedot (mm. opiskelijanumero ja sähköposti-osoite) siirretään yliopiston opiskelijarekisteristä järjestelmään. Kurssin puolessa välissä sekä lopussa opiskelijat suorittavat vertaisarvioinnin. Kummassakin vertaisarvioinnissa opiskelijat vastaavat useampaan kysymykseen, jotka vastuuhenkilö on laatinut. Jokaisessa kysymyksessä opiskelija antaa vastauksen koskien jokaista ryhmänsä jäsentä (kysymys voisi olla esim. "arvioi ohjelmointitaito skaalalla 1 - 5"). Kunkin ryhmän ohjaaja näkee ryhmäläistensä tekemät vertaisarviot. Projektien päätyttyä ryhmän asiakas laatii ryhmää koskevan loppuarvion. Loppuarvio sekä kaikkien ryhmien jäsenten tekemät vertaisarviot ovat vastuuhenkilön luettavissa.

Tunnista tietojärjestelmän käyttäjät ja mieti minkälaisia käyttötapauksia järjestelmällä tulisi olla. Käyttötapauksesta riittää mainita nimi ja mahdolliset esiehdot. Tee myös käyttötapauskaavio.

## 2

Kuvaa edellisen tehtävän käyttötapauksista __kaksi__ tarkemmalla tasolla. 

Käytä kuvaamiseen Alistair Cockburnin käyttötapauspohjaa, joka löytyy osoitteesta [http://www.cs.helsinki.fi/u/mluukkai/ohmas10/usecase.pdf](http://www.cs.helsinki.fi/u/mluukkai/ohmas10/usecase.pdf), tai samaa tyyliä kun viikon 1 luentokalvon sivulla 44 olevan käyttötapauksen __Opiskelija ilmoittautuu kurssille__,  yhteydessä on käytetty.

## 3 

Graafisten käyttöliittymien olemassaolosta huolimatta ohjelmistoalalla on edelleen erittäin tärkeää hallita komentorivin eli terminaalin käyttö. 

Opettele käyttämään "riittävästi" komentoriviä (ks. alla oleva lista). Opettelu käy ehkä helpoiten tekemällä osoitteessa [https://www.codecademy.com/learn/learn-the-command-line](https://www.codecademy.com/learn/learn-the-command-line) olevan onlinekurssin kaksi ensimmäistä osaa _Navigating the File System_ ja _Viewing and Changing the File System_

Tämän tehtävän jälkeen sinun tulisi hallita seuraavat asiat:
* käsitteet
  * root directory
  * home directory
  * parent directory
  * child directory
  * working directory
  * .. ja *
* ja osata käyttää komentoja
  * pwd
  * cd
  * ls, ls -a, ls -l, ls -t
  * mkdir
  * touch
  * cp
  * rm, rm -r
  * mv

Tulet tarvitsemaan komentorivin käyttötaitoja tällä kurssilla ja muutenkin opinnoissasi.

Tehtävää ei palauteta mitenkään. Voit merkitä tehtävän, jos osaat yllä luetellut asiat.

## 4

Ota ssh-yhteys linuxpalvelimeen _melkki.cs.helsinki.fi_, _melkinpaasi.cs.helsinki.fi_ tai _melkinkari.cs.helsinki.fi_. Linuxilla ja macilla yhteys otetaan komentoriviltä komennolla _ssh kayttajatunnus@palvelimenosoite_. Windowsilla ssh-yhteyden ottaminen onnistuu esimerkiksi [putty:llä](http://www.putty.org).

Kirjauduttuasi laitoksen palvelimelle, tee seuraavat toimenpiteet:
* luo kotihakemistoosi hakemisto _kurssit_
* luo hakemistolle _kurssit_ alihakemisto _otm2016_
* ja luomallesi hakemistolle aluhakemisto _viikko2_
* mene kotihakemostoosi ja luo sen alle hakemisto _temp_
* mene hakemistoon _temp_
* hae osoitteessa _https://www.cs.helsinki.fi/u/mluukkai/otm2016/Unicafe.zip_ oleva tiedosto [wget](https://en.wikipedia.org/wiki/Wget)-ohjelmalla
  * wget toimii siten, että sille annetaan ladattava tiedosto parametriksi
* haettu tiedosto on _zip-paketti_, pura se _unzip_-ohjelmalla
  * myös unzip tomii siten, että sille annetaan purettava tiedosto parametriksi
* komennon suorittamisen jälkeen hakemistoon on ilmestynyt hakemisto _Unicafe_
* siirrä hakemisto hakemiston _kurssit/otm2016/viikko2_ alihakemistoksi
* poista zip-paketti
* poista hakemisto _temp_
* mene nyt uudessa paikassa olevaan hakemistoon _Unicafe_
* suorita komento _mvn clean_
  * jos näen rivien joukossa ilmoituksen _BUILD SUCCESS_ on tehtävä tehty

Paikanpäällä tehtävissä laskareissa tutustutaan komentoon _mvn_

## 5

Tee mahdollisimman kattavat testit Ohjelmoinnin perusteiden tehtävän 92 luokalle [Lukutilasto](http://www.cs.helsinki.fi/group/java/s16-materiaali/viikko4/#92lukutilasto)

**Tehtävä palautetaan TMC:n avulla.** Tee testit TMC:n testipohjassa valmiina olevaan testiluokkaan. Kun olet mielestäsi valmis, palauta tehtävä palvelimelle.

**TMC-tehtävien deadline on perjantai 11.11. klo 23:59**

Jos et jo tehny Netbeansiin nappia testien suorittamiseen tee se nyt [tätä ohjetta](https://github.com/mluukkai/OTM2016/wiki/Viikon-2-kotitehtavat#nappi-testien-suoritukseen) seuraten.

Jos et ollut paikalla ensimmäisen viikon laskareissa, katso ohjeita testien kirjoittamiseen [täältä](https://github.com/mluukkai/OTM2016/wiki/JUnit-ohje)

**Huom:** double-tyyppisiä lukuja vertaillessa tulee assertEquals-komennosta käyttää kolmeparametrista versiota:

``` java
public void testi() {
    double tulos = testattavaMetodi();
    double odotettu = 1,25;

    assertEquals(odotettu, tulos, 0.001);
}
```
Kolmantena parametrina assertEquals -komentoon annetaan mittaustarkkuus. Syy tälle on doublella laskemisessa syntyvät pyöristysvirheet.

## 6

Tee mahdollisimman kattavat testit Ohjelmoinnin perusteiden tehtävän 102 luokalle [Asunto](https://www.cs.helsinki.fi/group/java/s16-materiaali/viikko5/#102asuntovertailu)

Huomaa, että JUnitissa on myös vertailumetodit *assertTrue* ja *assertFalse*, joita voi käyttää *boolean*-tyyppisten metodien paluuarvojen oikeellisuuden varmistamiseen.

**Tehtävä palautetaan TMC:n avulla.** Tee testit TMC:n testipohjassa valmiina olevaan testiluokkaan. Kun olet mielestäsi valmis, palauta tehtävä palvelimelle.

## 7

Tee mahdollisimman kattavat testit Ohjelmoinnin perusteiden tehtävän 110 luokalle [Paivays](https://www.cs.helsinki.fi/group/java/s16-materiaali/viikko6/#110paivays)

Muista, että on tärkeää testata tarkasti "rajatapaukset". Metodissa _etene_ on useita testauksen kannalta kriittisiä rajatapauksia, jotka on syytä kattaa testein:
* eteneminen siten, että kuukausi vaihtuu
* eteneminen siten, että vuosi vaihtuu

Testit voivat olettaa, että Paiva-oliot alustetaan siten, että _kuukausi_ ja _paiva_ saavat järkevät arvot, eli esim. kuukauden arvo on väliltä 1-12.

**Tehtävä palautetaan TMC:n avulla.** Tee testit TMC:n testipohjassa valmiina olevaan testiluokkaan. Kun olet mielestäsi valmis, palauta tehtävä palvelimelle.