# PAHASTI KESKEN, ÄLÄ TEE

## 1

[AppsForFinland-kilpailuun](http://www.apps4finland.fi) pari vuotta sitten osallistuneen [STOPPI-sovelluksen]( http://www.apps4finland.fi/kilpailutyo/stoppi/) toista päätoiminnallisuutta kuvaa seuraava vapaamuotoisena tekstinä kirjoitettu käyttötapaus:

> Matkustaja menee pysäkille, jolta haluaa päästä kyytiin tiettyyn bussiin. Matkustaja käynnistää sovelluksen matkapuhelimessaan. Puhelin tunnistaa pysäkin GPS-paikannusjärjestelmän avulla. Puhelin ilmoittaa sijaintinsa HSL:n verkkopalveluun, joka palauttaa puhelimelle listan pysäkille lähiaikoina saapuvista busseista. HSL:n verkkopalvelu siis tietää kaikkien bussien sijainnin, bussien säännöllisesti lähettämien GPS-paikannustietojen perusteella. Matkustaja valitsee puhelimen näytöllä näytetyistä busseista haluamansa ja painaa pysäytyspyyntönappia. HSL:n verkkopalvelu välittää pysäytyspyynnön bussille ja kertoo puhelimen sovellukselle bussin odotetun saapumisajan. Bussin karttapaikannuslaite osaa varottaa bussin kuljettajaa lähestyttäessä pysäkkiä, jolta on tehty pysähtymispyyntö. Näin bussin kuljettaja osaa vähentää nopeutta pysäkkiä lähestyttäessä. Puhelimen sovellus kysyy säännöllisin väliajoin HSL:n verkkopalvelulta bussin sijaintitiedot ja bussin ollessa lähestymässä pysäkkiä, sovellus ilmaisee asian matkustajalle.

Mallinna sekvenssikaaviona sovelluksen eri osapuolten (matkustaja, puhelin, GPS-palvelu, HSL-verkkopalvelu, bussin sovellus, bussin kuljettaja) käymä interaktio.

##  2

Ohjelmointikursseilla on tutustuttu hyödylliseen luokkaan <code>ArrayList</code>. ArrayList-luokan olioden voi ajatella olevan automaattisesti itseään kasvattavia vaihtelevanmittaisia taulukoita, joihin voidaan säilöä muita olioita. Lyhyesti ilmaistuna ArrayList-oliot ovat "oliosäiliöitä".

Etsi [Java-API:sta](http://docs.oracle.com/javase/8/docs/api/) luokka ArrayList.

Tutkitaan ArrayListin ominaisuuksia. Tällä kertaa ei kiinnitetä huomiota ArrayListin metodeihin vaan sen sijaintiin Java-API:n luokkahierarkiassa. Eli mikä on ArrayList:in yläluokka, mitä sisarluokkia (eli yliluokan muita aliluokkia) sillä on, mikä on ArrayListin yliluokan yliluokka, mitä serkkuluokkia ArrayListilla on, jne ...

**Erityisesti on syytä selvittää, mitä rajapintoja ArrayList mainitsee toteuttavansa? Mitä toteutettavissa rajapinnoissa luvataan?**

Piirrä tilanteesta luokkakaavio. Jos kaavio kasvaa liian isoksi, älä tunge kaikkea kuvaan. Metodinimiä ei kannata luokkakaavioon ainakaan montaa merkitä.
 
ArrayList ja muut oliosäiliöt liittyvät läheisesti kurssin _Tietorakenteet ja algoritmit_ aihepiiriin. Erilaisten "oliosäiliöiden" luokkaperhe on erittäin hyödyllinen. Kuten huomataan, on erilaisia säiliöluokkia todella suuri määrä. Joskus onkin haastavaa löytää parhaiten omiin tarpeisiin soveltuva luokka.

Ohjelmoinnin jatkokurssin [kolmannella viikolla](http://www.cs.helsinki.fi/group/java/s15-materiaali/viikko10/) tutustuttiin hieman ArrayListin tapaan toimivaan HashSet-luokkaan. **Miten HashSet sijoittuu Javan luokkahierarkiaan ArrayList:in suhteen? Mikä selittää sen, että HashSet:iä ja ArrayList:iä voi käyttää monin paikoin toistensa tilalla? Mitä eroavaisuuksia löytyy?**

## 3

Ohjelmoinnin jatkokurssilla myös <code>HashMap</code>:it ovat käyneet tutuksi. Tee sama HashMapien suhteen kuin mitä teit edellisessä tehtävässä ArrayListille, eli 

* Mitä HashMap mainitsee toteuttavansa, ja rajapinnoissa luvataan? 
* Mitä luokkia HashMap perii ja mitä ovat sen "sisarluokat"?
  * Erityisen kiinnostava näistä on TreeMap, miten se eroaa HashMap:ista

Tee myös HashMapin suhteista rajapintoihin ja muihin luokkiin luokkakaavio.

## 4

Hae koneellesi osoitteesta [https://github.com/mluukkai/OTM2015/tree/master/koodi/](https://github.com/mluukkai/OTM2015/tree/master/koodi/) löytyvä tiedosto [Palkanlaskenta.zip](https://github.com/mluukkai/OTM2015/tree/master/koodi/Palkanlaskenta.zip) ja pura se koneellesi. Zip-pakkauksesta purkautuu NetBeans-projekti, joka sisältää yrityksen palkanlaskentaa ja -maksuja hoitavan sovelluksen.

Tutustu sovelluksen toimintaan. Sovelluksella ei ole dokumentaatiota, mutta testit demonstroivat kuinka ohjelmiston tulisi toimia.

Sovelluksen koodin laatu jättää hieman toivomisen varaa, varsinkin kun tiedetään, että sovellusta on laajennettava lähiaikoina. Tiedetään, että sovelluksessa tulee kuukauden kuluttua olla ainakin seuraavat lisäominaisuudet:
* Henkilölle pitää pystyä asettamaan milloin tahaansa uusi palkka
* Ohjelmiston tulee pystyä palauttamaan työntekijöiden ja maksutapahtumien lista myös muissa kuin CSV-formaatissa, esim. JSON:ina

Uuden palkan asettamiselle on jo tehty testi <code>palkanMuuttuminenHuomioidaanMaksussa</code>, testi on kuitenkin tässä vaiheessa kommentoitu pois. Huomaa, että testin poiskommentoimiseksi riittää testin edessä olevan annotaation _@test_ poiskommentointi.

**Mallinna sovelluksen rakenne luokkakaaviona ja piirrä sekvenssikaavio tilanteesta, missä _main_-metodissa oleva koodi suoritetaan.**

**Huom:** sovellus "suorittaa" tilisiirron lähettämällä tilisiirtopyynnön osoitteeseen [https://otmpaymentinterface.herokuapp.com/](https://otmpaymentinterface.herokuapp.com/). Kun suoritat ohjelman ensimmäistä kertaa, tilisiirtopalvelulta kuluu hetki (noin 10 sek) käynnistymiseen. 

## 5

Luennoilla ja kalvoissa on mainittu 4 oliosuunnittelun periaatetta
* Single responsibility principle
* Program to interfaces, not to concrete implementations
* Favor composition over inheritance
* Riippuvuuksien minimointi

Luentomonisteessa mainituilla www-sivuilla  (esim. [https://sourcemaking.com/refactoring/smells](https://sourcemaking.com/refactoring/smells)) on lueteltu joukko _koodihajuja_ (engl. code smell), jotka ovat siis kooditasolla näkyviä merkkejä laiskasta ohjelmointityylistä tai huonosta oliosuunnittelusta. Koodihajut ja oliosuunnittelun periaatteet liittyvät läheisesti toisiinsa. Usein koodihajun taustalla on nimenomaan jonkun olionsuunnittelun periaatteen laiminlyönti.

**Listaa kaikki oliosuunnittelun periaatteita rikkovat kohdat ja koodihajut, joita löydät _palkanlaskentaohjelmistosta_.**

## 6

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

**Laajenna** ohjelmaa toteuttamalla metodi <code>uusiTuntipalkka</code> (jonka runko löytyy jo koodista). 
Ota testi <code>palkanMuuttuminenHuomioidaanMaksussa</code> pois kommenteista. Kriteeri laajentumisen onnistumiselle on se, että _kaikki_ testit menevät edelleen läpi.

Koodille tekemäsi refaktoroinnin eräänä onnistumisen kriteerinä voi pitää sitä, kuinka helppo tässä tehtävässä tapahtuva laajennus on.

