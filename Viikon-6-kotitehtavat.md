# PAHASTI KESKEN, ÄLÄ TEE

## 1 

huuto.net tai airb'n'b

## 2  

Hae koneellesi osoitteesta [https://github.com/mluukkai/OTM2015/tree/master/koodi/](https://github.com/mluukkai/OTM2015/tree/master/koodi/) löytyvä tiedosto [Palkanlaskenta.zip](https://github.com/mluukkai/OTM2015/tree/master/koodi/Palkanlaskenta.zip) ja pura se koneellesi. Zip-pakkauksesta purkautuu NetBeans-projekti, joka sisältää yrityksen palkanlaskentaa ja -maksuja hoitavan sovelluksen.

Tutustu sovelluksen toimintaan. Sovelluksella ei ole dokumentaatiota, mutta testit demonstroivat kuinka ohjelmiston tulisi toimia.

Sovelluksen koodin laatu jättää hieman toivomisen varaa, varsinkin kun tiedetään, että sovellusta on laajennettava lähiaikoina. Tiedetään, että sovelluksessa tulee kuukauden kuluttua olla ainakin seuraavat lisäominaisuudet:
* Henkilölle pitää pystyä asettamaan milloin tahaansa uusi palkka
* Ohjelmiston tulee pystyä palauttamaan työntekijöiden ja maksutapahtumien lista myös muissa kuin CSV-formaatissa, esim. JSON:ina

Uuden palkan asettamiselle on jo tehty testi <code>palkanMuuttuminenHuomioidaanMaksussa</code>, testi on kuitenkin tässä vaiheessa kommentoitu pois. Huomaa, että testin poiskommentoimiseksi riittää testin edessä olevan annotaation _@test_ poiskommentointi.

**Mallinna sovelluksen rakenne luokkakaaviona**

**Huom:** sovellus "suorittaa" tilisiirron lähettämällä tilisiirtopyynnön osoitteeseen [https://otmpaymentinterface.herokuapp.com/](https://otmpaymentinterface.herokuapp.com/). Kun suoritat ohjelman ensimmäistä kertaa, tilisiirtopalvelulta kuluu hetki (noin 10 sek) käynnistymiseen. 

## 3

**Piirrä sekvenssikaavio tilanteesta, missä edellisen tehtävän _main_-metodissa oleva koodi suoritetaan.**

## 4

Luennoilla ja kalvoissa on mainittu 4 oliosuunnittelun periaatetta
* Single responsibility principle
* Program to interfaces, not to concrete implementations
* Favor composition over inheritance
* Riippuvuuksien minimointi

Luentomonisteessa mainituilla www-sivuilla  (esim. [https://sourcemaking.com/refactoring/smells](https://sourcemaking.com/refactoring/smells)) on lueteltu joukko _koodihajuja_ (engl. code smell), jotka ovat siis kooditasolla näkyviä merkkejä laiskasta ohjelmointityylistä tai huonosta oliosuunnittelusta. Koodihajut ja oliosuunnittelun periaatteet liittyvät läheisesti toisiinsa. Usein koodihajun taustalla on nimenomaan jonkun olionsuunnittelun periaatteen laiminlyönti.

**Listaa kaikki oliosuunnittelun periaatteita rikkovat kohdat ja koodihajut, joita löydät _palkanlaskentaohjelmistosta_.**

## 5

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

## 6

**Laajenna** ohjelmaa toteuttamalla metodi <code>uusiTuntipalkka</code> (jonka runko löytyy jo koodista). 
Ota testi <code>palkanMuuttuminenHuomioidaanMaksussa</code> pois kommenteista. Kriteeri laajentumisen onnistumiselle on se, että _kaikki_ testit menevät edelleen läpi.

Koodille tekemäsi refaktoroinnin eräänä onnistumisen kriteerinä voi pitää sitä, kuinka helppo tässä tehtävässä tapahtuva laajennus on.

## 7

Tee mahdollisimman kattavat testit [viikon 2 tehtävän 5](https://github.com/mluukkai/OTM2015/wiki/Viikon-2-kotitehtavat#5) luokille _Matkakortti_ ja _Kioski_. Kioskin joudut testaamaan siten, että tutkit että se luo oikeanlaisia matkakortteja.

## 8

Testaa myös edelliseen tehtävään liittyvät luokat _Lataajalaite_ ja _Lukijalaite_.

## 9

testi luokalle jossa poikkeus