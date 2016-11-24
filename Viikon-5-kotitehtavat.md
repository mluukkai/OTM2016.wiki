# PAHASTI KESKEN, ÄLÄ TEE


Tässä olevat tehtävät tehdään etukäteen. Laskareissa tehdään lisäksi paikanpäällä ryhmissä [täällä](https://github.com/mluukkai/OTM2016/wiki/Viikon-4-paikanpaalla-tehtavat) oleva tehtävä

Tehtävät 1 ja 2 liittyvät [neljännen luennon](../raw/master/luennot/luento4.pdf?raw=true) kalvoihin. Tehtävät 3-7 liittyvät  [viidennen luennon](../raw/master/luennot/luento5.pdf?raw=true) kalvoihin.

## Tehtävien palauttaminen

Viikon kaikki tehtävät palautetaan tulemalla paikalle laskaritilaisuuteen.

## 1

Laajennetaan edellisellä viikolla aloitettua monopolin luokkamallia. Ota pohjaksi oma toissaviikkoinen ratkaisusi tai esimerkkivastaus.

Voit olettaa, että kyseessä on tietokonepelinä toteutettava monopoli.

Seuraavassa asioita, jotka pitäisi tulla mallissa esille.

Ruutuja on useampaa eri tyyppiä:
* aloitusruutu
* vankila
* sattuma ja yhteismaa
* asemat ja laitokset
* normaalit kadut (joihin liittyy nimi)

Monopolipelin täytyy tuntea sekä aloitusruudun että vankilan sijainti.

Jokaiseen ruutuun liittyy jokin toiminto. 

Sattuma- ja yhteismaaruutuihin liittyy kortteja, joihin kuhunkin liittyy joku toiminto. 

Toimintoja on useanlaisia. Ei ole vielä tarvetta tarkentaa toiminnon laatua.

Normaaleille kaduille voi rakentaa korkeintaan 4 taloa tai yhden hotellin. Kadun voi omistaa joku pelaajista. Pelaajilla on rahaa. 

## 2

[Toisissa laskareissa](https://github.com/mluukkai/OTM2015/wiki/Viikon-2-kotitehtavat) oli tehtävänä laatia käyttötapausmalli Ohjelmistotuotantoprojektin hallinnointia tukevaan järjestelmään.

Tee järjestelmää vastaava määrittelyvaiheen luokkakaavio.

Etene samaan tapaan kuin luennon elokuvateatteri- ja kampaamoesimerkeissä, eli etsi ensin luokkakandidaatit keräämällä viikon 2 laskareissa olevassa tehtäväkuvauksessa esiintyvät substantiivit. Karsi sen jälkeen ylimääräiset luokkakandidaatit, eli attribuutit, synonyymit, tekemistä tarkoittavat sanat ja asiaan kuulumattomat. Tämän jälkeen mieti minkälaisia yhteyksiä luokkien olioilla on. Lopuksi tarkenna yhteydet osallistumisrajoitteilla sekä nimeä yhteydet ja roolit tarvittaessa. 

Huomioi luennon 3 kalvon 31 toteamus:

> yleensä ei jakseta kerätä kaikkia substantiiveja vaan tehdään esim. synonyymien ja tekemistä tarkoittavien sanojen karsinta samalla kun "kunnollisten" substantiivien etsintä etenee

Muista keskittyä olioiden välisiin pysyviin yhteyksiin. **Älä yritä sisällyttää toiminnallisuutta luokkakaavioon** (vrt luennon 3 kalvo 26 ja luennon 4 kalvo 22).

## 3 

Tarkastellaan edelliseltä viikolta tuttua [matkakorttiohjelmaa](https://github.com/mluukkai/OTM2015/wiki/Viikon-2-kotitehtavat#5). Tällä kertaa tehtävänä on kuvata sekvenssikaaviona main-metodin suorituksen aikaansaama toiminnallisuus. 

``` java
public class Kioski {
    public Matkakortti ostaMatkakortti(String nimi) {
        Matkakortti uusiKortti = new Matkakortti(nimi);                        
        return uusiKortti;
    }
    
    public Matkakortti ostaMatkakortti(String nimi, int arvo) {
        Matkakortti uusiKortti = new Matkakortti(nimi);                      
        uusiKortti.kasvataArvoa(arvo);
        return uusiKortti;
    }       
}


public class Matkakortti {
    String omistaja;
    double arvo;
    int pvm;
    int kk;
    
    public Matkakortti(String n){
        omistaja = n;  
        pvm = 0;  
        kk = 0;  
        arvo = 0;
    }         
    
    public void kasvataArvoa(double a){ 
        arvo += a; 
    }
    
    public void vahennaArvoa(double a){ 
        arvo -= a; 
    }
    
    public double getArvo(){ 
        return arvo; 
    }   

    public void uusiAika(int p, int k){
        kk = k;
        pvm = p;
    }    
}


public class Lataajalaite {
    public void lataaArvoa(Matkakortti k, double a) {
        k.kasvataArvoa(a);
    }
    
    public void lataaAikaa(Matkakortti k, int pvm, int kk) {
        k.uusiAika(pvm, kk);
    }
}



public class Lukijalaite {
    private double RATIKKA = 1.5;
    private double HKL = 2.1;
    private double SEUTU = 3.5;
    
    public boolean ostaLippu(Matkakortti k, int tyyppi){
        double hinta = 0;
        if ( tyyppi == 0 ) {
            hinta = RATIKKA;
        } else if ( tyyppi ==1 ) {
            hinta = HKL;
        } else {
            hinta = SEUTU;
        }                        
        
        if ( k.getArvo()<hinta ) { 
            return false;
        }
        k.vahennaArvoa(hinta);
        
        return true;
    }     
}

public class HKLLaitehallinto { 
        ArrayList<Lataajalaite> lataajat = new ArrayList();
        ArrayList<Lukijalaite> lukijat = new ArrayList();

        lisaaLataaja(Lataajalaite lataaja){ lataajat.add(lataaja); }

        lisaaLukija(Lukijalaite lukija){ lukijat.add(lukija); }
}

public class Main {
    public static void main(String[] args) {
        HKLLaitehallinto laitehallinto = new HKLLaitehallinto();

        Lataajalaite rautatietori = new Lataajalaite();
        Lukijalaite ratikka6 = new Lukijalaite();
        Lukijalaite bussi244 = new Lukijalaite();   

        laitehallinto.lisaaLataaja(rautatietori);
        laitehallinto.lisaaLukija(ratikka6);
        laitehallinto.lisaaLukija(bussi244);
        
        Kioski lippuLuukku = new Kioski();
        Matkakortti artonKortti = lippuLuukku.ostaMatkakortti("Arto");

        rautatietori.lataaArvoa(artonKortti, 3);
        
        ratikka6.ostaLippu(artonKortti, 0);
        bussi244.ostaLippu(artonKortti, 2);   
    }
}
```

Muista, että sekvenssikaaviossa tulee tulla ilmi kaikki mainin suorituksen aikaansaamat olioiden luomiset ja metodien kutsut!

## 4

[Viime viikon laskareissa](https://github.com/mluukkai/OTM2015/wiki/Viikon-2-kotitehtavat#4) teimme luokkakaavion ohjelmoinnin jatkokurssin ensimmäisen viikon tehtävästä “Tavara, Matkalaukku ja Lastiruuma”. Jatketaan saman ohjelman mallintamista. Kuvaa sekvenssikaaviona mitä ohjelmassa tapahtuu kun alla olevan main-metodi suoritetaan:

``` java

public class Main {
    public static void main(String[] args) {
        Tavara kirja = new Tavara("Aapiskukko", 2);
        Tavara puhelin = new Tavara("Nokia 3210", 1);
        Tavara tiiliskivi = new Tavara("tiiliskivi", 4);

        Matkalaukku matinLaukku = new Matkalaukku(10);
        matinLaukku.lisaaTavara(kirja);
        matinLaukku.lisaaTavara(puhelin);

        Matkalaukku pekanLaukku = new Matkalaukku(10);
        pekanLaukku.lisaaTavara(tiiliskivi);

        Lastiruuma lastiruuma = new Lastiruuma(1000);
        lastiruuma.lisaaMatkalaukku(matinLaukku);
        lastiruuma.lisaaMatkalaukku(pekanLaukku);

        System.out.println("Ruuman matkalaukuissa on seuraavat tavarat:");
        lastiruuma.tulostaTavarat();
    }
}
```

Muista, että sekvenssikaaviossa tulee tulla ilmi kaikki mainin suorituksen aikaansaamat olioiden luomiset ja metodien kutsut!

## 5

[AppsForFinland-kilpailuun](http://www.apps4finland.fi) pari vuotta sitten osallistuneen [STOPPI-sovelluksen]( http://www.apps4finland.fi/kilpailutyo/stoppi/) toista päätoiminnallisuutta kuvaa seuraava vapaamuotoisena tekstinä kirjoitettu käyttötapaus:

> Matkustaja menee pysäkille, jolta haluaa päästä kyytiin tiettyyn bussiin. Matkustaja käynnistää sovelluksen matkapuhelimessaan. Puhelin tunnistaa pysäkin GPS-paikannusjärjestelmän avulla. Puhelin ilmoittaa sijaintinsa HSL:n verkkopalveluun, joka palauttaa puhelimelle listan pysäkille lähiaikoina saapuvista busseista. HSL:n verkkopalvelu siis tietää kaikkien bussien sijainnin, bussien säännöllisesti lähettämien GPS-paikannustietojen perusteella. Matkustaja valitsee puhelimen näytöllä näytetyistä busseista haluamansa ja painaa pysäytyspyyntönappia. HSL:n verkkopalvelu välittää pysäytyspyynnön bussille ja kertoo puhelimen sovellukselle bussin odotetun saapumisajan. Bussin karttapaikannuslaite osaa varottaa bussin kuljettajaa lähestyttäessä pysäkkiä, jolta on tehty pysähtymispyyntö. Näin bussin kuljettaja osaa vähentää nopeutta pysäkkiä lähestyttäessä. Puhelimen sovellus kysyy säännöllisin väliajoin HSL:n verkkopalvelulta bussin sijaintitiedot ja bussin ollessa lähestymässä pysäkkiä, sovellus ilmaisee asian matkustajalle.

Mallinna sekvenssikaaviona sovelluksen eri osapuolten (matkustaja, puhelin, GPS-palvelu, HSL-verkkopalvelu, bussin sovellus, bussin kuljettaja) käymä interaktio.

## 6 tilakaavio tai kommunikaatiokaavio

Kolmekerroksisessa talossa on hissi. Hississä on liikkumista varten painikkeet ylös ja alas sekä painikkeet auki ja kiinni oven kontrolloimista varten. Ovi aukeaa automaattisesti kerrokseen tultaessa, mutta ei kuitenkaan pysy ikuisesti auki. Kummassakin kerroksessa on painike, jolla hissin voi tilata. Jos hissi on jo kerroksessa mutta ovi on kiinni, avaa tilauspainike oven. Mallinna hissin toiminta tilakaaviona.

Kaksikerroksisessa talossa on hissi. Hississä on liikkumista varten painikkeet ylös ja alas sekä painikkeet auki ja kiinni oven kontrolloimista varten. Ovi aukeaa automaattisesti kerrokseen tultaessa, mutta ei kuitenkaan pysy ikuisesti auki. Kummassakin kerroksessa on painike, jolla hissin voi tilata. Jos hissi on jo kerroksessa mutta ovi on kiinni, avaa tilauspainike oven. Hissi voi milloin tahansa hajota. Hajoaminen on tietysti kaikkein ikävintä tilanteessa jossa
hissi jää kerrosten väliin. Hajoamistilanteessa kutsutaan korjaaja hississä olevalla hälyytys-painikkeella. Korjauksen jälkeen hissi toimii taas. Mallinna hissin toiminta tilakaaviona.

## 7

Yliopiston henkilöstön työmatkoja tehdessä noudatetaan seuraavanlaista käytäntöä. Työntekijän on ennen matkaa tehtävä matka-anomus. Anomukset käsittelee työntekijän esimies. Jos anomus hyväksytään, voi työntekijä tehdä matkanvarauspyynnön yliopiston matkatoimistolle, varauspyynnössä kerrotaan matkakohde ja toivotut matkapäivät. Matkatoimisto tarjoaa työntekijälle matkaa, eli esim tiettyjä lentoja ja hotellivarausta. Jos työntekijä hyväksyy tarjouksen, varaa matkatoimisto matkan ja lähettää työntekijälle liput. Jos työntekijä ei hyväksy varausta sellaisenaan, voi hän tehdä tarkennetun varauspyynnön.

Matkan jälkeen työntekijä tekee matkalaskun ja lähettää sen esimiehelle hyväksyttäväksi. Työntekijä myös skannaa kaikki matkaan liittyvät kuitit ja lähettää ne kansliaan. Siinä vaiheessa kun kanslia saa esimieheltä tiedon että matkalasku on hyväksytty ja työntekijä on toimittanut kansialle kaikki kuitit skannattuna, käsittelee kanslia matkalaskun ja pyytää talousosastoa maksamaan matkakulut työntekijälle.

Kuvaa työmatkaan liittyvät toimet aktiviteettikaaviona. Käytä kaaviossasi kaistoja, jotka havainnollistavat kuka on vastuussa mistäkin työvaiheesta.

