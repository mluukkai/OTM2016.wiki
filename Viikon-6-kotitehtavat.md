# PAHASTI KESKEN, ÄLÄ TEE

## Tehtävien palauttaminen

Tehtävät 1-5 palautetaan tulemalla paikalle laskaritilaisuuteen.

### Ohjelmointitehtävät

Ohjelmointiin liittyvät tehtävät 6, 7 ja 8 palautetaan TMC:n kautta.  Huom: Toisin kuin kurssilla muilla ohjelmointikursseilla, TMC ei tarkasta tämän kurssin tehtävien oikeellisuutta. Palauta tehtävä palvelimelle siinä vaiheessa kun tehtävä on mielestäsi valmis. Osa tehtävistä tarkastetaan myöhemmin.

**TMC-tehtävien deadline on perjantai 2.12. klo 23:59**

##  1

Takaisinmallinna **luokkakaaviona** ohjelmoinnin jatkokurssin neljänen viikon [tehtävänä 156](http://www.cs.helsinki.fi/group/java/s15-materiaali/viikko11/#156maatilasimulaattori) ollut Maatilasimulaattori. Ohjelmakoodi [täällä](https://github.com/mluukkai/OTM2015/wiki/Maatilasimulaattori)

## 2

Kuvaa sekvenssikaaviona mitä Maatilalla tapahtuu kun seuraava koodi suoritetaan:

``` java
        Maatila maatila = new Maatila("Esko", new Navetta(new Maitosailio()));
        // voit ajatella edellisen sekvenssikaaviossa seuraavanlaiseksi:
        // Maitosailio maitosailio = new Maitosailio(); 
        // Navetta navetta = new Navetta(maitosailio);
        // Maatila maatila = new Maatila( navetta );

        Lypsyrobotti robo = new Lypsyrobotti();
        maatila.asennaNavettaanLypsyrobootti(robo);

        Lehma lehma1 = new Lehma();
        Lehma lehma2 = new Lehma();

        maatila.lisaaLehma(lehma1);
        maatila.lisaaLehma(lehma2);

        maatila.eleleTunti();

        maatila.hoidaLehmat();

        System.out.println(maatila);
```

## 3

Tarkastellaan _yrityksen palkanlaskentaa ja -maksuja hoitavaa_ sovellusta.

Saat sovelluksen koodin ladattua TMC:n avulla. Koodi löytyy myös kurssin  [GitHub-repositorioista]()

Tutustu sovelluksen toimintaan. Sovelluksella ei ole dokumentaatiota, mutta testit demonstroivat kuinka ohjelmiston tulisi toimia.

Sovelluksen koodin laatu jättää hieman toivomisen varaa, varsinkin kun tiedetään, että sovellusta on laajennettava lähiaikoina. Tiedetään, että sovelluksessa tulee kuukauden kuluttua olla ainakin seuraavat lisäominaisuudet:
* Henkilölle pitää pystyä asettamaan milloin tahaansa uusi palkka
* Ohjelmiston tulee pystyä palauttamaan työntekijöiden ja maksutapahtumien lista myös muissa kuin CSV-formaatissa, esim. [JSON:ina](http://www.w3schools.com/js/js_json_intro.asp)

Uuden palkan asettamiselle on jo tehty testi <code>palkanMuuttuminenHuomioidaanMaksussa</code>, testi on kuitenkin tässä vaiheessa kommentoitu pois. Huomaa, että testin poiskommentoimiseksi riittää testin edessä olevan annotaation _@test_ poiskommentointi.

**Mallinna sovelluksen rakenne luokkakaaviona**

**Huom:** sovellus "suorittaa" tilisiirron lähettämällä tilisiirtopyynnön osoitteeseen [https://otmpaymentinterface.herokuapp.com/](https://otmpaymentinterface.herokuapp.com/). Kun suoritat ohjelman ensimmäistä kertaa, tilisiirtopalvelulta kuluu hetki (noin 10 sek) käynnistymiseen. 

## 4

**Piirrä sekvenssikaavio tilanteesta, missä edellisen tehtävän _main_-metodissa oleva koodi suoritetaan.**

## 5

Luennoilla ja kalvoissa on mainittu 4 oliosuunnittelun periaatetta
* Single responsibility principle
* Program to interfaces, not to concrete implementations
* Favor composition over inheritance
* Riippuvuuksien minimointi

Luentomonisteessa mainituilla www-sivuilla  (esim. [https://sourcemaking.com/refactoring/smells](https://sourcemaking.com/refactoring/smells)) on lueteltu joukko _koodihajuja_ (engl. code smell), jotka ovat siis kooditasolla näkyviä merkkejä laiskasta ohjelmointityylistä tai huonosta oliosuunnittelusta. Koodihajut ja oliosuunnittelun periaatteet liittyvät läheisesti toisiinsa. Usein koodihajun taustalla on nimenomaan jonkun olionsuunnittelun periaatteen laiminlyönti.

**Listaa kaikki oliosuunnittelun periaatteita rikkovat kohdat ja koodihajut, joita löydät _palkanlaskentaohjelmistosta_.**

## 6

**Tehtävä palautetaan TMC:n avulla.** Kun olet mielestäsi valmis, palauta tehtävä palvelimelle.

**TMC-tehtävien deadline on perjantai 2.12. klo 23:59**

**Refaktoroi palkanlaskenta mahdollisimman siistiksi.** Koodin toiminnallisuuden ei tule muuttua, eli pidä huoli siitä että et riko testejä!

Yritä tehdä refaktorointi mahdollisimman pienin, koko ajan ohjelman ehjänä pitävin askelin.

Jos jokin testi hajoaa, ja et heti näe missä vika, lienee helpointa "reprodusoida" rikki mennyt asia mainissa. Esim. jos testi <code>tuntienLisaaminenTyontekijalle</code> hajoaa, katso testin koodia:

```java
    @Test
    public void tuntienLisaaminenTyontekijalle(){
        p.lisaaTyontekija(1,"Arto", "123 456", "mannerheimintie","ar@to.fi","040-12345",10);
   
        p.lisaaTunnit(1, 5);
        assertEquals(0, p.maksuhistoria("csv").size());
        
        p.maksaPalkat();
        assertEquals(1, p.maksuhistoria("csv").size()); 
        
        List<String> odotettu = new ArrayList<>();
        odotettu.add(toCSV("Arto", "123 456", "50"));
        assertContent(odotettu,p.maksuhistoria("csv"));        
    }   
```

ja "kopioi" oleellisilta osin koodi mainiin:

```java
    public static void main(String[] args) {
        Palkanlaskenta p = new Palkanlaskenta();
        p.lisaaTyontekija(1,"Arto", "123 456", "mannerheimintie","ar@to.fi","040-12345",10);
   
        p.lisaaTunnit(1, 5);

        // varmista että tulostuu 0
        System.out.println(p.maksuhistoria("csv").size());
        
        p.maksaPalkat();

        List<String> tulos = p.maksuhistoria("csv");

        // varmista että tulostuu 1        
        System.out.println(tulos);       
 
        // varmista, että lista tulos sisältää merkkijonon "Arto;123 456;50"
   }
```

Näin debuggaus muuttunee helpommaksi.

## 7

**Tehtävä palautetaan TMC:n avulla.** Kun olet mielestäsi valmis, palauta tehtävä palvelimelle.

**TMC-tehtävien deadline on perjantai 2.12. klo 23:59**

**Laajenna** ohjelmaa toteuttamalla metodi <code>uusiTuntipalkka</code> (jonka runko löytyy jo koodista). 
Ota testi <code>palkanMuuttuminenHuomioidaanMaksussa</code> pois kommenteista. Kriteeri laajentumisen onnistumiselle on se, että _kaikki_ testit menevät edelleen läpi.

Koodille tekemäsi refaktoroinnin eräänä onnistumisen kriteerinä voi pitää sitä, kuinka helppo tässä tehtävässä tapahtuva laajennus on.

## 8

**Tehtävä palautetaan TMC:n avulla.** Tee testit TMC:n testipohjassa valmiina olevaan testiluokkaan. Kun olet mielestäsi valmis, palauta tehtävä palvelimelle.

**TMC-tehtävien deadline on perjantai 2.12. klo 23:59**

Testi exceptionin sisältävälle koodille