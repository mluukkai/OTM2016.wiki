# KESKEN ÄLÄ TEE


Tässä olevat tehtävät tehdään etukäteen. Laskareissa tehdään lisäksi paikanpäällä ryhmissä [täällä](https://github.com/mluukkai/OTM2016/wiki/Viikon-3-paikanpaalla-tehtavat) oleva tehtävä

Tehtävät 1-5 liittyvät olio- ja luokkakaavioihin eli [kolmannen luennon](../raw/master/luennot/luento3.pdf?raw=true) kalvoihin. Tehtävässä 5 voi olla apua [neljännen luennon](../raw/master/luennot/luento3.pdf?raw=true) kalvoista 1-xx.

## 1.

Monopoli ks. esim. [http://fi.wikipedia.org/wiki/Monopoli_(peli)](http://fi.wikipedia.org/wiki/Monopoli_(peli)) on varmasti kaikkien tuntema lautapeli. Tehdään alustava luokkakaavio, joka kuvaa peliä. Kaaviota tarkennetaan ehkä myöhemmin. Tässä vaiheessa kyseessä voisi olla oikeastaan minkä tahansa nopalla pelattavan lautapelin karkean tason luokkakaavio. Oikeassa monopolissahan on rahaa, taloja, hotelleja ym, mutta unohdetaan ne nyt. 

Pelin kuvaus siinä tarkkuudessa, mikä meitä nyt kiinnostaa, on seuraavassa:

Monopolia pelataan käyttäen kahta noppaa. Pelaajia on vähintään 2 ja enintään 8. Peliä pelataan pelilaudalla joita on yksi. Pelilauta sisältää 40 ruutua. kukin ruutu tietää, mikä on sitä seuraava ruutu pelilaudalla. Kullakin pelaajalla on yksi pelinappula. Pelinappula sijaitsee aina yhdessä ruudussa. (Pelinappula siis etenee ruudusta toiseen pelin kuluessa.)

Voit olettaa, että luokat ovat pelilauta, ruutu, pelinappula, pelaaja, noppa ja itse kokonaisuutta mallintava monopoliPeli.

Huomaa että isompia luokkamalleja kannattaa tehdä pala kerrallaan. Piirrä ensin vaikkapa kaikki luokat paperille. Mieti yhteyksiä esim. kahden luokan välillä kerrallaan. 

## 2

Pizzeriassa voi tilata annoksia, jotka ovat joko kebab- tai pizza- annoksia. Annokseen kuuluu aina jokin juoma. Pizzoissa on 2 - 5 täytettä, joiden perusteella pizzoja täytyy pystyä etsimään verkkosivulta. Täyte voi olla joko perinteinen täyte tai päivämäärän mukaan määräytyvä sesonki-täyte, jota on saatavissa vain tiettynä aikana. Joikaisen tilauksen yhteydessä asiakkaalle merkitään leima, joka oikeuttaa 25\% alennukseen kun leimoja on kertynyt yhteensä viisi kappaletta.


## 3.

Tarkastellaan seuraavaa yliopiston kursseihin, niiden esitietovaatimuksiin, kurssitoteutuksiin sekä opettajiin liittyvä tilannetta.

Kurssilla voi olla esitietovaatimuksina useampi muu kurssi. Välttämättä esitietovaatimuksia ei ole. Kurssilla on opintopistemäärä ja nimi. Kurssin (esim. Ohjelmoinnin jatkokurssi) tiettyä luennointikertaa (esim. ohja-syksy14, ohja-syksy15, . . . ) sanotaan kurssitoteutukseksi. Kurssitoteutukseen kuuluu 1 tai 2 koetta, kokeilla on aika ja paikka. Kurssitoteutuksella on alkamis- ja päättymisaika, luentoajat ja luentopaikka. Kurssitoteutus sisältää harjoitusryhmiä. Harjoitusryhmällä on kokoontumisaika ja paikka. Jokaisella ryhmällä on ohjaajana yksi tai useampi henkilökunnan jäsen. Myös kurssitoteutuksen luennoijana on yksi henkilökunnan jäsen. Henkilökunnan jäsen voi olla usean ryhmän ohjaajana tai usean kurssitoteutuksen luennoijana.

Mallinna tilanne luokkakaaviona. Voit olettaa, että luokat ovat kurssi, kurssitoteutus, koe, harjoitusryhmä ja henkilökunnan jäsen. Muut tekstissä mainitut käsitteet eivät siis ole luokkia vaan yhteyksiä, yhteyden rooleja tai attribuutteja.

## 4.
 
Piirrä edellisen tehtävän luokkakaavion mukainen oliokaavio, joka kuvaa tilanteen kurssien Ohjelmoinnin perusteet, Ohjelmistotekniikan menetelmät ja Johdatus tietojenkäsittelytieteeseen sekä niiden tämän syksyn toteutusten osalta. Kaikkia laskariryhmiä ja opettajia ei tarvitse oliokaaviossa huomioida.

## 5

Elokuvatietokantaan tallennetaan tietoja eri tuotantoyhtiöiden elokuvista. Elokuvalle määritetään aina sen nimi, kategoria (esim. animaatio, toiminta, seikkailu), pituus minuutteina, ikärajoitus (esim. K-13) ja lyhyt kuvaus sen juonesta. Elokuva voi olla jatko-osa toiselle elokuvalle. Elokuvaan liittyy myös lista sen tekijöistä, eli näyttelijöistä, ohjaajista ja käsikirjoittajista. Sama näyttelijä voi esiintyä elokuvassa useammassa roolissa, mutta samassa roolissa ei koskaan esiinny useampia kuin yksi näyttelijä (esim. ``Paul lapsena`` ja ``Paul aikuisena`` ovat eri rooleja). Käsikirjoittajat ja ohjaajat voivat myös näytellä elokuvissa. Kaikista elokuvan tekijöistä tallennetaan elokuvatietokantaan nimi ja syntymävuosi, sekä lista elokuvista, jota he ovat olleet tekemässä, mutta näyttelijöistä tallennetaan lisäksi lista palkinnoista, joita he ovat voittaneet tietystä roolisuorituksesta elokuvassa.

## 6

Testaus, exeption

## 7

Testaus, xxx