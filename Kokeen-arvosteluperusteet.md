Jos kokeesi arvostelussa oli jotain epäselvää ota suoraan yhteyttä sen tarkistaneeseen ohjaajaan. 

# Tehtävä 1 (Tarkastaja: Valtteri)

# Tehtävä 2 (Tarkastaja: Atte)

##a) (3p)
![Teht 2a malli](https://github.com/mluukkai/OTM2016/blob/master/img/koe/malli-2a.png)

Paaohjelmaa ei ollut tarpeen kuvata. Mallivastauksen kompositiot (mustat salmiakit) sai korvata ykkösillä.

**Täysiin pisteisiin:**
* Mallivastauksen luokat mallinnettu
 * Pääohjelmaa ei ollut tarpeen mallintaa.
* Suhteet (=viivat) luokkien välillä oikeat
* Kytkentärajoiteet oikein

Virheistä kaaviossa rokotettiin pisteitä tapauskohtaisesti. Yksi pienempi virhe ei välttämättä aiheuttanut pisteiden menetystä, mutta useampi pieni virhe laski jo pisteitä. 

**Yleisiä virheitä:**
* Virheet kytkentärajoitteissa:
 * Virheellinen kytkentärajoite. Näistä yleisin oli väite, että kuhunkin käyttäjään liittyy vain yksi arvio.
 * Puuttuva kytkentärajoite
 * Väärin päin (esim. merkitty että yksi arvio liittyy moneen kuvaan eikä toisinpäin)
* Virheet yhteyksissä
 * Puuttuva yhteys (esim. arviosta käyttäjään)
 * Väärä yhteys (esim. galleriasta arvioon)
 * Yhteyden (tavallinen viiva) sijaan käytetty virheellisesti riippuvuutta (nuolellinen katkoviiva)
 * Kuvagallerian ja käyttäjän/kuvan välinen yhteys merkitty niin, että sama käyttäjä-/kuva**olio** voisi kuulua 
useampaan galleriaan. Tämä ei ole ohjelmakoodin perusteella kuitenkaan mahdollista.
* Komposition väärinkäyttö (ks. kurssimonisteesta milloin kompositiota saa käyttää).
* Paaohjelman ja Kuvagallerian välinen **yhteys** (vrt. riippuvuus).

##b) (4p)
![Teht 2b malli](https://github.com/mluukkai/OTM2016/blob/master/img/koe/malli-2b.png)

Arvioiden hakemiseen ei tarvinnut käyttää looppia, kutsujen auki kirjoittaminen oli yhtä oikein.

**Täysiin pisteisiin kolme vaihetta oltava mallinnettu:**
* Galleriaolion luonti, käyttäjien rekisteröinti ja kuvan lataus (1p)
* Arvioiden lisäys (1,5p)
 * 0,5p arvioiden luonnista
 * 0,5p markon nimen hakeminen lisättäessä toista arviota
 * 0,5p minnan nimen hakeminen lisättäessä toista arviota
* Arvioiden keskiarvon hakeminen
 * 0,5p kutsuista galleriaan ja kuvaan
 * 1p getArvio()-kutsuista kummallekin arviolle, loopilla tai ilman

**Yleisiä virheitä:**
* Erinäisiä syntaksivirheitä. Nuolet lähtivät väärästä paikasta tai päätyivät vääriin paikkoihin, metodikutsut väärin tai puuttuivat kokonaan ja saman luokan olioiden erottelemattomuus. Näistä sakotettiin tapauskohtaisesti virheen vakavuuden ja kattavuuden perusteella.
 * Yleisin virhe oli Mapin ja Listin metodien esittäminen Käyttäjän, Kuvan ja Arvion metodeina, mistä sakotettiin 0,5p jos muuten oikein
* Virheet ja puutteet lisaaArvio()-kutsuissa, katso ylempää mitä tarvittiin kyseisen vaiheen täysiin pisteisiin.
* Alt/Opt/Loop väärinkäytetty, mutta muuten oikeat kutsut (-0,5p)
* Saman luokan olioita ei eroteltu mutta oikeat kutsut esiintyivät. (-0,5p)

# Tehtävä 3 (Tarkastaja: Olli-Pekka)
![Teht 3 malli](https://github.com/mluukkai/OTM2016/blob/master/img/koe/matkayhtio.png)

**Arvostelussa rokotetaan jos...**
 * mallivastauksessa olevat luokat eivät ole läsnä (osa voi olla parametreinä, mutta ei suositeltavaa).
 * Yhteyksien luokkien välillä tulee olla oikein (on hyvä, että mallista näkyy, että kulttuurimatkaan liittyy aina ainakin yksi opastettu kierros, kuten tekstissä tarkennettiin!
 * periminen on toteutettu kehnosti tai sitä ei ole ollenkaan.
  * On selkeää, että jumppatuokio ja opastettu kierros ovat molemmat ohjelmia, eli niiden tulisi luokkina toteuttaa yläluokka Ohjelma (tai järjestetty ohjelma yms)
 * kytkentärajoitteet puuttuvat tai ovat väärin.

# Tehtävä 4 (Tarkastaja: Olli-Pekka)
![Teht 4 malli](https://github.com/mluukkai/OTM2016/blob/master/img/koe/mehtosen-taksi.png)

Käyttötapausmallista saa täydet pisteet jos se on siististi piirretty noudattaen kurssilla esitettyjä käytäntöjä ja käyttötapauksen kulku on muotoiltu helposti luettavaan muotoon. 

**Arvostelussa rokotetaan jos...**
* kaikki tarvittavat käyttötapaukset eivät ole sekä kaaviossa, että käyttötapausmallin tekstuaalisessa osassa.
* jokaiselle käyttötapaukselle ei ole merkitty selkeästi käyttäjiä ja esiehtoja (mainittu erikseen tehtävässä!).
* tekstissä esitetyt esiehdot eivät ole toteutuneet käyttötapausmallissa (esimerkiksi Kuskille ajopyynnön merkitseminen vaatii, että hän on "... tarpeeksi lähellä ja jonka tila on merkitty vapaaksi")
