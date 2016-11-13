##Tehtävä 1##

![](https://github.com/mluukkai/otm2016/raw/master/img/malli2-1.png)


##Tehtävä 2##

Esimerkiksi:

###Käyttötapaus: Ilmoittautuminen###
* Tavoite: Oppilas ilmoittautuu haluamaansa ryhmään, oppilaan tiedot tuodaan opiskelijarekisteristä
* Käyttäjät: Oppilas, Opiskelijarekisteri
* Esiehto: Opiskelija löytyy opiskelijarekisteristä
* Jälkiehto: Opiskelija on merkitty ilmoittautuneeksi ryhmään ja opiskelijan tiedot on tuotu opiskelijarekisteristä

####Käyttötapauksen kulku####
1. Opiskelija aloittaa ryhmien tutkimisen
2. Järjestelmä näyttää opiskelijalle valittavissa olevat ryhmät
3. Opiskelijalle näytetään kurssi-ilmoittautumisnäkymä
4. Opiskelija valitsee haluamansa ryhmän
5. Järjestelmä pyytää opiskelijaa tunnistautumaan
6. Opiskelija syöttää tunnisteen (esim. opiskelijanumero) ja aktivoi ilmoittautumistoiminnon
7. Tunnisteen perusteella järjestelmä hakee opiskelijan tiedot opiskelijarekisteristä ja tallentaa ilmoittautumisen
8. Järjestelmä kertoo opiskelijalle ilmoittautumisen onnistumisesta

####Käyttötapauksen kulku, poikkeustapaus####
<ul>
<li>4a) Opiskelija ei voi ilmoittautua ryhmään joka on täynnä</li>
<li>7b) Opiskelijaa ei löydetä tunnisteen perusteella opiskelijarekisteristä, ilmoittautuminen epäonnistuu ja opiskelija palautetaan tunnistautumiseen</li>
</ul>

###Käyttötapaus: Vertaisarviointi###
* Tavoite: Oppilas tekee arvioinnin muiden ryhmäläistensä suoritumisesta kurssilla
* Käyttäjät: Oppilas
* Esiehto: Opiskelija on kurssilla ja kuuluu ryhmään, opiskelija on tunnistautunut järjestelmään
* Jälkiehto: Opiskelijan vertaisarviot on tallennettu

####Käyttötapauksen kulku####
1. Opiskelija aloittaa vertaisarvionnin
2. Järjestelmä näyttää opiskelijalle vertaisarvionäkymän
3. Opiskelija täyttää vertaisarvionnin ja aktivoi tallennuksen
4. Järjestelmä tarkistaa että vertaisarviointi on täytetty kokonaan
5. Vertaisarviointi tallennetaan järjestelmään
5. Järjestelmä ilmoittaa opiskelijalle tallennuksen onnistumisesta

####Käyttötapauksen kulku, poikkeustapaus####
<ul>
<li>4a) Vertaisarviontia ei ole tehty kaikilta osin, opiskelija palautetaan vertaisarviointinäkymään</li>
</ul>