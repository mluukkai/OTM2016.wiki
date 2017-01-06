Jos kokeesi arvostelussa oli jotain epäselvää ota suoraan yhteyttä sen tarkistaneeseen ohjaajaan. 

# Tehtävä 1 (Tarkastaja: Valtteri)

# Tehtävä 2 (Tarkastaja: Atte)

##a)

![Teht 2a malli](https://github.com/mluukkai/OTM2016/blob/master/img/koe/malli-2a.png)

Täysiin pisteisiin:
* Mallivastauksen luokat mallinnettu
 * Pääohjelmaa ei ollut tarpeen mallintaa.
* Suhteet (=viivat) luokkien välillä oikeat
* Kytkentärajoiteet oikein

Virheistä kaaviossa rokotettiin pisteitä tapauskohtaisesti. Yksi pienempi virhe ei välttämättä aiheuttanut pisteiden menetystä, mutta kaksi pientä virhettä rokotti jo pisteitä. 

Yleisiä virheitä:
* Virheellinen osallistumisrajoite. Näistä yleisin oli väite, että kuhunkin käyttäjään liittyy vain yksi arvio.
* Puuttuva osallistumisrajoite
* Puuttuva yhteys (esim. arviosta käyttäjään)
* Väärä yhteys (esim. galleriasta arvioon)
* Osallistumisrajoitteet väärin päin (esim. merkitty että yksi arvio liittyy moneen kuvaan)
* Yhteyden (tavallinen viiva) sijaan käytetty virheellisesti riippuvuutta (nuolellinen katkoviiva)
* Kuvagallerian ja käyttäjän/kuvan välinen yhteys merkitty niin, että sama käyttäjä-/kuva**olio** voisi kuulua 
useampaan galleriaan. Tämä ei ole ohjelmakoodin perusteella kuitenkaan mahdollista.
* Komposition väärinkäyttö (ks. kurssimonisteesta milloin kompositiota saa käyttää).
* Paaohjelman ja Kuvagallerian välinen **yhteys**. Riippuvuusmerkintä tai Paaohjelman kokonaan poisjättö olivat sallitut ratkaisut.
* Vääränsuuntaiset yhteyksien suuntanuolet. (Suuntanuolten poisjättäminen oli OK).

##b)

![Teht 2b malli](https://github.com/mluukkai/OTM2016/blob/master/img/koe/malli-2b.png)


Täysiin pisteisiin vaiheet oltava mallnnettu oikein:
* Galleriaolion luonti, käyttäjien rekisteröinti ja kuvan lataus (1p)
* Arvioiden lisäys (1,5p)
 * 0,5p arvioiden luonnista
 * 0,5p markon nimen hakeminen lisättäessä toista arviota
 * 0,5p minnan nimen hakeminen lisättäessä toista arviota
* Arvioiden keskiarvon hakeminen (1,5p)
 * Kutsut ja palautus-arvot oikein (0,5p)
 * Esitetty getArvio-kutsujen teko Arvio-olioille (1p)

Yleisiä virheitä:
* Nuolet lähtevät väärästä paikasta tai päättyvät vääriin paikkoihin
* Mapin metodit ajateltu Käyttäjän metodeina. 
* virheellinen metodikutsu, esimerkiksi nuoli muotoa: ---System.out.println("keskiarvo on: " + galleria.kuvanArvioidenKeskiarvo("uusipyora"))-->.
* Lisättäessä toista arviota, ei edellisen arvioijan nimeä haettu
* Lisättäessä toista arviota, nykyisen arvioijan nimeä ei haettu
* Alt/Opt/Loop väärinkäytetty
* Saman luokan olioita ei erotettu

Kunkin virheen sakotus pisteistä tapauskohtainen, yllämainituista virheistä menetti kuitenkin tyypillisesti 0,5 pistettä per virhe.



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
