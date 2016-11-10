# KESKEN, ÄLÄ TEE VIELÄ!!!

Tässä olevat tehtävät tehdään etukäteen. Laskareissa tehdään lisäksi paikanpäällä ryhmissä [täällä](https://github.com/mluukkai/OTM2016/wiki/Viikon-3-paikanpaalla-tehtavat)

**HUOM:** tällä ja tulevilla viikoilla tehtäviä ei palauteta vaan ne käsitellään ryhmittäin laskaritilaisuuden alkupuolella.

Tehtävät 1 ja 2 käsittelevät [viikon 2 kalvojen](https://github.com/mluukkai/OTM2016/tree/master/luennot/luento2.pdf?raw=true) asiaa. Tehtävät 3-6 käsittelevät [viikon 3 kalvojen](https://github.com/mluukkai/OTM2016/tree/master/luennot/luento3.pdf?raw=true) asiaa. Tehtävässä 7 tehdään yksikkötestejä.

## Tehtävien palauttaminen

Muut tehtävät (ellei tehtävässä muuta sanota) palautetaan tulemalla paikalle laskaritilaisuuteen.

### Ohjelmointitehtävät

Kurssin ohjelmointiin liittyvät tehtävät palautetaan TMC:n kautta.  Huom: Toisin kuin kurssilla muilla ohjelmointikursseilla, TMC ei tarkasta tämän kurssin tehtävien oikeellisuutta. Palauta tehtävä palvelimelle siinä vaiheessa kun tehtävä on mielestäsi valmis. Osa tehtävistä tarkastetaan myöhemmin.

**TMC-tehtävien deadline on perjantai 18.11. klo 23:59**

Jos et ole vielä asentanut TMC:tä, tee asennus seuraten Ohjelmoinnin perusteiden kurssisivun [https://www.cs.helsinki.fi/group/java/s16/](https://www.cs.helsinki.fi/group/java/s16/) ohjetta,

Valitse NetBeansin TMC-asetuksista palvelimeksi _https://tmc.mooc.fi/hy_ ja kurssiksi _hy-otm-s2016_. Kun teet käyttäjätunnusta TMC:hen, käytä opiskelijanumeroasi käyttäjätunnuksena.

## 1 

Oluen verkkomyynti sallitaan Suomessa vuodesta 2016 alkaen. Kumpula Biershopin toimitusjohtaja Arto Vihavainen haluaa avata verkkokaupan heti vuoden alussa ja on päättänyt pyytää meitä toimittamaan sovelluksen. Arton visio sovelluksesta on seuraava:

Haluamme markkinoille niin pian kuin mahdollista. Sen takia onkin tärkeää että ensin laitetaan kaupan perustoiminnallisuus kuntoon, lisätoimintoja ehdimme viritellä sivuille myöhemminkin.

Pääsivulle sijoitetaan firman logo sekä linkit yhteystietoihin ja itse kauppaan. Kaupassa näytetään lista ostettavissa olevista tuotteista. Jokaisesta tuotteesta näytetään nimi ja hinta. Klikkaamalla tuotetta voisi päästä tuotteen tarkempaan kuvaukseen, kuvauksen tiedot kannattaa hakea Ratebeer.com-sivun tarjoamasta verkkorajapinnasta. Toiminnallisuuden on tarkoitus olla normaalin webbi-kaupan kaltainen, eli klikkaamalla tuotteen yhteydessä olevaa nappia, menevät tuotteet asiakkaan ostoskoriin. Olisi hyvä jos ostoskorin saldo ja siellä olevat ostokset olisivat koko ajan näkyvillä. Jos jo korissa olevaa tuotetta laitetaan koriin lisää, kannattaa ne näyttää yhtenä "ostoksena", tyyliin "Lapin kulta, 24 pulloa".

Kun ostokset on kerätty koriin, pääsee asiakas kassalle nappia “maksa ostokset”~klikkaamalla. Kassalla ollessa ostoskorin sisältö näytetään. Kassalla ostoksia on mahdollista poistaa ostoskorista, koko kori on mahdollista tyhjentää tai voidaan myös palata takaisin tekemään lisää ostoksia. Kassalla ollessa asiakas täyttää sivulle osoitteensa ja luottokorttinumeron. Kun asiakas klikkaa “suorita maksu”, veloitetaan asiakkaan korttia ja ilmoitetaan jos veloitus onnistui. Asiakas saa sitten tuotteensa postitse kotiin. Jos luottokorttinumero on virheellinen tai maksu ei muusta syystä onnistu, ohjaa järjestelmä asiakkaan takaisin kassalle. Jos ostotapahtuma onnistuu, asiakas ohjataan pääsivulle. Ostoskori tietenkin tyhjenee kun ostokset on tehty onnistuneesti.

Sovellukselle tarvitaan myös erillinen hallintasivu, jonka kautta ylläpitäjän on mahdollista lisätä tuotteita ja niiden tietoja järjestelmään. Jokaisen tuotteen varastosaldo on tietenkin oleellista olla järjestelmällä tiedossa. Onnistuneen ostoksen tulee päivittää saldoa. Kun uusia tuotteita saapuu varastoon, ylläpitäjä kasvattaa saldoa.

Kaikki ostokset on siis pakko tehdä luottokortilla. Luottokorttimaksut tapahtuvat Luottokunnan verkkorajapintaa hyödyntäen. Asiakas ei tietenkään näe mitään, ohjelma hoitaa luottokunnan kanssa kommunikoimisen sisäisesti. Postituksia varten meillä on oma tietojärjestelmä. Verkkokauppa on siihen yhteydessä verkon välityksellä, ja jokaisesta onnistuneesta myyntitapahtumasta pitää lähteä tiedot (toimitusosoite ja ostetut tuotteet) postituksen tietojärjestelmään. Ylläpitäjän on hyvä päästä tarvittaessa näkemään lista kaikista luottokunnan kautta tehdyistä maksuista ja postitustietojärjestelmän kautta tehdyistä toimituksista.

* Tunnista verkkokaupan käyttäjät

## 2

Etsi verkkokaupan käyttötapaukset ja tee käyttötapauskaavio

* HUOM: kannattaa suosia pienen osatoiminnallisuuden sisältäviä käyttötapauksia, esim. "asiakas valitsee tuotteita ja täyttää laskutustietonsa ja suorittaa maksun" on liian monta toiminnallisuutta sisältävä käyttötapaus ja kannattaa jakaa useaan erilliseen käyttötapaukseen
  * Isompi toiminnallisuus koostetaan pienten käyttötapausten avulla
  * Pienelle käyttötapaukselle tulee merkitä esiehdoksi ne aiemmat käyttötapaukset jotka oletetaan suoritetuksi ennen kuin käyttötapaus voidaan suorittaa (esim. ostoksen voi poistaa ostoskorista vain jos siellä on jo ostos)
  * esiehdot voi listata erikseen tai merkata sopivalla tavalla käyttötapauskaavioon

## 3

Mallinna Ohjelmoinnin perusteiden tehtävän 89 Kello Java-koodi luokkakaaviona. Kellon koodi löytyy
[viime viikon laskareista](https://github.com/mluukkai/OTM2015/wiki/Viikon-1-kotitehtavat)

Tee luokkakaavio tarkasti (merkitse kaikki metodit ja attribuutit). Jatkossa riittää että luokkakaavioon merkataan kulloisenkin käyttötilanteen suhteen tärkeimmät metodit/attribuutit. Yleensä ei merkata kuin korkeintaan julkiset metodit ja attribuutit, ei aina niitäkään.

## 4

Mallinna Ohjelmoinnin jatkokurssin tehtävän 129 [Lastiruuma](http://www.cs.helsinki.fi/group/java/s15-materiaali/viikko8/#129tavara_matkalaukku_ja_lastiruuma) koodi luokkakaaviona.

``` java

public class Tavara {
    private String nimi;
    private int paino;
 
    public Tavara(String nimi, int paino) {
        this.nimi = nimi;
        this.paino = paino;
    }
 
    public String getNimi() {
        return this.nimi;
    }
 
    public int getPaino() {
        return this.paino;
    }
 
    @Override
    public String toString() {
        return this.nimi + ": (" + this.paino + " kg)";
    }
}

public class Matkalaukku {
    private int maksimipaino;
    private ArrayList<Tavara> tavarat;
 
    public Matkalaukku(int maksimipaino) {
        this.tavarat = new ArrayList<Tavara>();
        this.maksimipaino = maksimipaino;
    }
 
    public void lisaaTavara(Tavara tavara) {
        if (this.yhteispaino() + tavara.getPaino() > this.maksimipaino) {
            return;
        }
 
        this.tavarat.add(tavara);
    }
 
    public int yhteispaino() {
        int paino = 0;
        for (Tavara tavara : this.tavarat) {
            paino += tavara.getPaino();
        }
 
        return paino;
    }
 
    public void tulostaTavarat() {
        for (Tavara tavara : this.tavarat) {
            System.out.println(tavara);
        }
    }
 
    public Tavara raskainTavara() {
        Tavara raskain = null;
         
        for (Tavara tavara : this.tavarat) {
            if (raskain == null || raskain.getPaino() < tavara.getPaino()) {
                raskain = tavara;
            }
        }
 
        return raskain;
    }
 
    @Override
    public String toString() {
        if (this.tavarat.isEmpty()) {
            return "ei tavaroita (0 kg)";
        }
 
        if (this.tavarat.size() == 1) {
            return "1 tavara (" + this.yhteispaino() + " kg)";
        }
 
        return this.tavarat.size() + " tavaraa (" + this.yhteispaino() + " kg)";
    }
}


public class Lastiruuma {
    private ArrayList<Matkalaukku> matkalaukut;
    private int maksimipaino;
 
    public Lastiruuma(int maksimipaino) {
        this.maksimipaino = maksimipaino;
        this.matkalaukut = new ArrayList<Matkalaukku>();
    }
 
    public void lisaaMatkalaukku(Matkalaukku matkalaukku) {
        if (this.yhteispaino() + matkalaukku.yhteispaino() > maksimipaino) {
            return;
        }
 
        this.matkalaukut.add(matkalaukku);
    }
 
    public int yhteispaino() {
        int paino = 0;
        for (Matkalaukku laukku : this.matkalaukut) {
            paino += laukku.yhteispaino();
        }
 
        return paino;
    }
 
    public void tulostaTavarat() {
        for (Matkalaukku laukku : this.matkalaukut) {
            laukku.tulostaTavarat();
        }
    }
 
    @Override
    public String toString() {
        if (this.matkalaukut.isEmpty()) {
            return "ei matkalaukkuja (0 kg)";
        }
 
        if (this.matkalaukut.size() == 1) {
            return "1 matkalaukku (" + this.yhteispaino() + " kg)";
        }
 
        return this.matkalaukut.size() + " matkalaukkua (" + this.yhteispaino() + " kg)";
    }
}

```

## 5

Piirrä allaolevaa koodia vastaava luokkakaavio. Metodeja ja attribuutteja ei tarvitse merkitä kaavioon.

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
    private String omistaja;
    private double arvo;
    private int pvm;
    private int kk;
    
    public Matkakortti(String n){
        omistaja = n;  pvm = 0;  kk = 0;  arvo = 0;
    }         
    
    public void kasvataArvoa(double a){ arvo += a; }
    
    public void vahennaArvoa(double a){ arvo -= a; }
    
    public double getArvo(){ return arvo; }   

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
        if ( tyyppi == 0 ) hinta = RATIKKA;
        else if ( tyyppi ==1 ) hinta = HKL;
        else hinta = SEUTU;
                                
        if ( k.getArvo()<hinta ) return false;
        k.vahennaArvoa(hinta);
        
        return true;
    }     
}

public class HKLLaitehallinto {

    private ArrayList<Lataajalaite> lataajat;
    private ArrayList<Lukijalaite> lukijat;

    public HKLLaitehallinto() {
        lataajat = new ArrayList<>();
        lukijat = new ArrayList<>();
    }

    public void lisaaLataaja(Lataajalaite lataaja) {
        lataajat.add(lataaja);
    }

    public void lisaaLukija(Lukijalaite lukija) {
        lukijat.add(lukija);
    }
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

## 6

Piirrä edellisen tehtävän luokkakaavion mukainen oliokaavio, joka kuvaa main():in viimeisellä rivillä olevan tilanteen. 

## 7 

Seuraavassa on hieman modifioitu versio Ohjelmoinnin perusteiden tehtävästä 105 [Joukkueet ja pelaajat](https://www.cs.helsinki.fi/group/java/s16-materiaali/viikko5/#105joukkueet_ja_pelaajat). 

Tee kattavat testit luokalle _Joukkue_. Testit voivat olettaa, että luokka _Pelaaja_ toimii oikein.

**Tehtävä palautetaan TMC:n avulla.** Tee testit TMC:n testipohjassa valmiina olevaan testiluokkaan. Kun olet mielestäsi valmis, palauta tehtävä palvelimelle.

**Tämän tehtävän deadline on perjantai 18.11. klo 23:59**

Jos et jo tehny Netbeansiin nappia testien suorittamiseen tee se nyt [tätä ohjetta](https://github.com/mluukkai/OTM2016/wiki/Viikon-2-kotitehtavat#nappi-testien-suoritukseen) seuraten.

Jos et ole vielä tehnyt JUnit-testejä, katso ohjeita testien kirjoittamiseen [täältä](https://github.com/mluukkai/OTM2016/wiki/JUnit-ohje)



``` java
import java.util.ArrayList;
 
public class Joukkue {
    private String nimi;
    private ArrayList<Pelaaja> pelaajat;
    private int maksimikoko;
 
    public Joukkue(String nimi) {
        this.nimi = nimi;
        this.pelaajat = new ArrayList<Pelaaja>();
        this.maksimikoko = 5;
    }
 
    public String haeNimi() {
        return this.nimi;
    }
 
    public void lisaaPelaaja(Pelaaja pelaaja) {
        if (this.koko() >= this.maksimikoko) {
            return;
        }
 
        this.pelaajat.add(pelaaja);
    }
 
    public ArrayList<String> pelaajatMerkkijonolistana() {
        ArrayList<String> strings = new ArrayList<>();       

        for (Pelaaja pelaaja : this.pelaajat) {
            strings.add(pelaaja.toString());
        }

        return strings;
    }
 
    public void asetaMaksimikoko(int maksimikoko) {
        this.maksimikoko = maksimikoko;
    }
 
    public int koko() {
        return this.pelaajat.size();
    }
 
    public int maalit() {
        int maaleja = 0;
        for (Pelaaja pelaaja : this.pelaajat) {
            maaleja += pelaaja.maalit();
        }
 
        return maaleja;
    }
}
``` 

``` java
public class Pelaaja {
    private String nimi;
    private int maalit;
 
    public Pelaaja(String nimi) {
        this(nimi, 0);
    }
 
    public Pelaaja(String nimi, int maalit) {
        this.nimi = nimi;
        this.maalit = maalit;
    }
 
    public int maalit() {
        return this.maalit;
    }
 
    public String haeNimi() {
        return this.nimi;
    }
 
    @Override
    public String toString() {
        return this.nimi + ", maaleja " + this.maalit;
    }
}
``` 