# DRAFT

Tässä olevat tehtävät tehdään etukäteen. Laskareissa tehdään lisäksi paikanpäällä ryhmissä [täällä](https://github.com/HY-TKTL/OTM2012/wiki/Viikon-2-paikanpaalla-tehtavat)

**HUOM:** tällä ja tulevilla viikoilla tehtäviä ei palauteta vaan ne käsitellään ryhmittäin laskaritilaisuuden alkupuolella.

Tehtävät 1 ja 2 käsittelevät [viikon 1 kalvojen](https://github.com/mluukkai/OTM2015/tree/master/luennot/luento1.pdf?raw=true) 38-67 asiaa. Tehtäviät 3-6 käsittelevät viikon 2 asiaa, erityisesti kannattaa kerrata 
[kalvot 14-34 ja 45-49](https://github.com/mluukkai/OTM2015/tree/master/luennot/luento2.pdf?raw=true)

## tehtävien palauttaminen

Muut tehtävät (ellei tehtävässä muuta sanota) palautetaan tulemalla paikalle laskaritilaisuuteen.

### Ohjelmointitehtävät

Kurssin ohjelmointiin liittyvät tehtävät palautetaan TMC:n kautta.  Huom! Toisin kuin kurssilla muilla ohjelmointikursseilla, TMC ei tarkasta tämän kurssin tehtävien oikeellisuutta. Palauta tehtävä palvelimelle siinä vaiheessa kun tehtävä on mielestäsi valmis. Osa tehtävistä tarkastetaan myöhemmin.

Jos et ole vielä asentanut TMC:tä, tee asennus seuraten Ohjelmoinnin perusteiden kurssisivun [https://www.cs.helsinki.fi/group/java/s16/](https://www.cs.helsinki.fi/group/java/s16/) ohjetta,

Valitse NetBeansin TMC-asetuksista palvelimeksi _https://tmc.mooc.fi/hy_ ja kurssiksi _hy-otm-s2016_ Kun teet käyttäjätunnusta TMC:hen, käytä opiskelijanumeroasi käyttäjätunnuksena.

### Nappi testien suoritukseen

Kurssin testaustehtäviä varten kannattaa Netbeansiin lisätä aktiivisen projektin testit suorittava nappi. Kyseessä on samanlainen "musta silmä" kuin TMC-pluginin lisäämä testien suoritusnappi. TMC:n lisäämä nappi ajaa toki myös testit, mutta sen myös ehdottaa aina testien läpimennessä tehtävien palauttamista palvelimelle. Tarkoitus on kuitenkin tehdä palautus vasta kun kaikki testit ovat valmiina.

Lisää testiausnappi painamalla työkalupalkin kohdalla hiiren oikeaa nappia ja valitsemalla Customize, ja etsimällä nappi avautuvalta listalta:

![](https://github.com/mluukkai/otm2016/raw/master/img/lh2-1.png)

### muut tehtävät

## 1

Tietojenkäsittelytieteen laitoksen ohjelmistotuotantoprojektien hallinnointia varten tarvitaan tietojärjestelmä, jonka tulisi tukea seuraavanlaista toiminnallisuutta.

> Ennen lukukauden alkua asiakkaat lähettävät perustettaville ryhmille tehtäväkuvauksia, jotka vastuuhenkilö laittaa ilmoittautumisen alkaessa näkyville. Kukin opiskelija ilmottautuu johonkin ryhmään. Ilmoittautumisen yhteydessä opiskelijan tiedot (mm. opiskelijanumero ja email-osoite) siirretään yliopiston opiskelijarekisteristä järjestelmään. Kurssin puolessa välissä sekä lopussa opiskelijat suorittavat vertaisarvioinnin. Kummassakin vertaisarvioinnissa opiskelijat vastaavat useampaan kysymykseen, jotka vastuuhenkilö on laatinut. Jokaisessa kysymyksessä opiskelija antaa vastauksen koskien jokaista ryhmänsä jäsentä (kysymys voisi olla esim. "arvioi ohjelmointitaito skaalalla 1-5"). Kunkin ryhmän ohjaaja näkee ryhmäläistensä tekemät vertaisarviot. Projektien päätyttyä ryhmän asiakas laatii ryhmää koskevan loppuarvion. Loppuarvio sekä kaikkien ryhmien jäsenten tekemät vertaisarviot ovat vastuuhenkilön luettavissa.

Tunnista tietojärjestelmän käyttäjät ja mieti minkälaisia käyttötapauksia järjestelmällä tulisi olla. Käyttötapauksesta riittää mainita nimi ja mahdolliset esiehdot. Tee myös käyttötapauskaavio.

## 2

Kuvaa edellisen tehtävän käyttötapauksista __kaksi__ tarkemmalla tasolla. 

Käytä kuvaamiseen Alistair Cockburnin käyttötapauspohjaa, joka löytyy osoitteesta [http://www.cs.helsinki.fi/u/mluukkai/ohmas10/usecase.pdf](http://www.cs.helsinki.fi/u/mluukkai/ohmas10/usecase.pdf),  tai samaa tyyliä kun viikon 1 luentokalvon sivulla 44 olevan käyttötapauksen  __Opiskelija ilmoittautuu kurssille__  yhteydessä on käytetty.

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

komentorivitehtävä
* kirjaudu melkkiin/melkinpaateen
* luo kotihakemistosi alle hakemistot ...
* mene hakemistoon xx
* hae internetistä koodi komennolla ..
* pura pakkaus komennolla
* mene hakemistoon ... kopioi tiedosto kotihakemistoosi
* kopioi hakemisto hakemistoon ..

## 5

Tee mahdollisimman kattavat testit Ohjelmoinnin perusteiden tehtävän 90 luokalle [Lukutilasto](http://www.cs.helsinki.fi/group/java/s15-materiaali/viikko4/#90lukutilasto)

**Tehtävä palautetaan TMC:n avulla.** Tee testit TMC:n testipohjassa valmiina olevaan testiluokkaan. Kun olet mielestäsi valmis, palauta tehtävä palvelimelle.

Jos et ollut paikalla ensimmäisen viikon laskareissa, katso ohjeita testien kirjoittamiseen [täältä](https://github.com/mluukkai/OTM2016/wiki/JUnit-ohje)

**Huom:** double-tyyppisiä lukuja vertaillessa tulee assertEquals-komennosta käyttää kolmeparametrista versiota:

``` java
public void testi() {
    double tulos = testattavaMetodi();
    double odotettu = 1,25;

    assertEquals(odotettu, tulos, 0.001);
}
```
Kolmantena parametrina assertEquals-komentoon annetaan mittaustarkkuus. Syy tälle on doublella laskemisessa syntyvät pyöristysvirheet.

## 6

Tee mahdollisimman kattavat testit Ohjelmoinnin perusteiden tehtävän 102 luokalle [Asunto](https://www.cs.helsinki.fi/group/java/s16-materiaali/viikko5/#102asuntovertailu)

Huomaa, että JUnitissa on myös vertailumetodit *assertTrue* ja *assertFalse*, joita voi käyttää *boolean*-tyyppisten metodien paluuarvojen oikeellisuuden varmistamiseen.

**Tehtävä palautetaan TMC:n avulla.** Tee testit TMC:n testipohjassa valmiina olevaan testiluokkaan. Kun olet mielestäsi valmis, palauta tehtävä palvelimelle.

## 7

Tee mahdollisimman kattavat testit Ohjelmoinnin perusteiden tehtävän 110 luokalle [Paivays](https://www.cs.helsinki.fi/group/java/s16-materiaali/viikko6/#110paivays)

Muista, että on tärkeää testata tarkasti "rajatapaukset". Metodissa _etene_ on useita testauksen kannalta kriittisiä rajatapauksia, jotka on syytä kattaa testein:
* eteneminen siten, että kuukausi vaihtuu
* eteneminen siten, että vuosi vaihtuu

**Tehtävä palautetaan TMC:n avulla.** Tee testit TMC:n testipohjassa valmiina olevaan testiluokkaan. Kun olet mielestäsi valmis, palauta tehtävä palvelimelle.