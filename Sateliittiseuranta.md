Jos haluat tehdä/palauttaa viikon 7 [tehtävän 7](https://github.com/mluukkai/OTM2016/wiki/Viikon-7-kotitehtavat), lataa koodi TMC:n kautta.

```java
public class Seuranta {
    List<Lintu> linnut;

    public Seuranta() {
        this.linnut = new ArrayList<>();
    }
    
    public void lisaaLintu(int tunnus, String nimi, String laji, String lajiLatinaksi, String lajinTiedot){
        for (Lintu lintu : linnut) {
            if ( lintu.getTunnus()==tunnus) {
                throw new IllegalArgumentException();
            }
        }
        Lintu lintu = new Lintu(tunnus, nimi, laji, lajinTiedot, lajiLatinaksi);
        linnut.add(lintu);
    }
    
    public void lisaaPisteet(int linnunTunnus, int[] xKordinaatit, int[] yKordinaatit){
        for (Lintu lintu : linnut) {
            if ( lintu.getTunnus()==linnunTunnus) {
                lintu.lisaaPisteet(xKordinaatit, yKordinaatit);
            }
        }
    }

    public void lisaaPiste(int linnunTunnus, int x, int y){
        for (Lintu lintu : linnut) {
            if ( lintu.getTunnus()==linnunTunnus) {
                lintu.lisaaPiste(x, y);
            }
        }        
    }
    
    public Lintu etelaisinVierailu() {
        int tunnus = -1;
        int etelaisinKordinaatti = Integer.MAX_VALUE;
        for (Lintu lintu : linnut) {
            if ( lintu.etelaisinPiste()[1]<etelaisinKordinaatti ) {
                etelaisinKordinaatti = lintu.etelaisinPiste()[1];
                tunnus = lintu.getTunnus();
            }
        }

        Lintu etsitty = null;
        for (Lintu lintu : linnut) {
            if ( lintu.getTunnus()==tunnus) {
                etsitty = lintu;
            }
        }         
        return etsitty;
    }
         
    public Lintu pohjoisinVierailu() {
        int tunnus = -1;
        int pohjoisinKordinaatti = Integer.MIN_VALUE;
        for (Lintu lintu : linnut) {
            if ( lintu.pohjoisinPiste()[1]>pohjoisinKordinaatti) {
                pohjoisinKordinaatti = lintu.pohjoisinPiste()[1];
                tunnus = lintu.getTunnus();
            }
        }
                
        Lintu etsitty = null;
        for (Lintu lintu : linnut) {
            if ( lintu.getTunnus()==tunnus) {
                etsitty = lintu;
            }
        }         
        return etsitty;
    }
          
    
    public Lintu pisimmanMatkanLiikkunut() {
        int tunnus = -1;
        double pisinMatka = -1;
        for (Lintu lintu : linnut) {
            if ( lintu.liikuttuMatka()>pisinMatka) {
                pisinMatka = lintu.liikuttuMatka();
                tunnus = lintu.getTunnus();
            }
        }        
        Lintu etsitty = null;
        for (Lintu lintu : linnut) {
            if ( lintu.getTunnus()==tunnus) {
                etsitty = lintu;
            }
        }         
        return etsitty;
    } 
    
}
```

```java
public class Lintu {
    private int tunnus;
    private String nimi;
    private String laji;
    private String lajinTiedot;
    private String lajiLatinaksi;
    private List<Integer> xKordinaatit;
    private List<Integer> yKordinaatit;
    
    public Lintu(int tunnus, String nimi, String laji, String lajinTiedot, String lajiLatinaksi) {
        this.tunnus = tunnus;
        this.nimi = nimi;
        this.laji = laji;
        this.lajinTiedot = lajinTiedot;
        this.lajiLatinaksi = lajiLatinaksi;
        this.xKordinaatit = new ArrayList<>();
        this.yKordinaatit = new ArrayList<>();
    }
 
    /*
    linnun yhden hetken sijainti ilmoitetaan (x,y)-kordinaattina
    x kasvaa itään päin ja y kasvaa pohjoiseen
     */
    public int getTunnus() {
        return tunnus;
    }
    
    public void lisaaPiste(int x, int y){
        xKordinaatit.add(x);
        yKordinaatit.add(y);
    }
    
    public void lisaaPisteet(int[] xt, int[] yt){
        for (int i = 0; i < xt.length; i++) {
        xKordinaatit.add(xt[i]);
        yKordinaatit.add(yt[i]);                       
        }
    }
    
    public double liikuttuMatka() {
        int matka = 0;
        for (int i = 0; i < xKordinaatit.size()-1; i++) {
            int dX = xKordinaatit.get(i)-xKordinaatit.get(i+1);
            int dY = yKordinaatit.get(i)-yKordinaatit.get(i+1);
            matka += Math.sqrt(dX*dX+dY*dY);
        }
        
        return matka;
    }    
    
    public int[] etelaisinPiste(){
        int etelaisin = Integer.MAX_VALUE;
        int indeksi = 0;
        for (int i = 0; i < yKordinaatit.size(); i++) {
            if ( yKordinaatit.get(i)<etelaisin ) {
                indeksi = i;
                etelaisin = yKordinaatit.get(i);
            }
        }
        
        int[] piste = new int[2];
        piste[0] = xKordinaatit.get(indeksi);
        piste[1] = yKordinaatit.get(indeksi); 
        return piste;
    } 
    
    public int[] pohjoisinPiste(){
        int pohjoisin = Integer.MIN_VALUE;
        int indeksi = 0;
        for (int i = 0; i < yKordinaatit.size(); i++) {
            if ( yKordinaatit.get(i)>pohjoisin ) {
                indeksi = i;
                pohjoisin = yKordinaatit.get(i);
            }
        }       
        
        int[] piste = new int[2];
        piste[0] = xKordinaatit.get(indeksi);
        piste[1] = yKordinaatit.get(indeksi);        
        return piste;
    } 

    @Override
    public String toString() {
        return nimi+ " ("+laji+", "+lajiLatinaksi+") havaintopisteitä "+xKordinaatit.size()+ " kpl";
    }
        
}
```

```java
public class Main {

    public static void main(String[] args) {
        Seuranta s = new Seuranta();
        s.lisaaLintu(1, "Heikki", "Lokki", "Laridae", "Rantalintujen eli kahlaajalintujen lahkoon (Charadriformes) kuuluva heimo, josta Suomessa tavataan hyvin yleisesti 8 lajia kolmesta eri suvusta. Maailmanlaajuisesti lokkien heimoon kuuluu lähes 70 lajia 15 eri suvusta.");
        s.lisaaLintu(2, "Liisa", "Lokki", "Laridae", "Rantalintujen eli kahlaajalintujen lahkoon (Charadriformes) kuuluva heimo, josta Suomessa tavataan hyvin yleisesti 8 lajia kolmesta eri suvusta. Maailmanlaajuisesti lokkien heimoon kuuluu lähes 70 lajia 15 eri suvusta.");
        s.lisaaLintu(3, "Olli", "Haukka", "Accipitridae", "Päiväpetolintujen lahkoon (Accipitriformes) kuuluva heimo. (Toinen lahkon Suomessa tavattavista heimoista on jalohaukat.) Suomessa haukkojen heimoon kuuluvat molemmat maassamme tavattavat kotkat, useat haukat sekä sääksi ja piekana.");
    
        int[] x1 = {0, 3, -1, -3, 3};
        int[] y1 = {0, 2, 1, 5, 8};
        s.lisaaPisteet(1, x1, y1);
        
        int[] x2 = {0, 2, 24};
        int[] y2 = {0, -7, 4};        
        s.lisaaPisteet(2, x2, y2);  

        s.lisaaPiste(3, 1, 1); 
        s.lisaaPiste(3, 2, 1); 
        s.lisaaPiste(3, 1, 2); 
        s.lisaaPiste(3, 2, -1); 
        s.lisaaPiste(3, 1, -1); 
        s.lisaaPiste(3, -3, 1); 
    
        System.out.println("pohjoisimmassa kävi:");
        System.out.println(s.pohjoisinVierailu());
     
        System.out.println("\neteläisimmässä kävi:");
        System.out.println(s.etelaisinVierailu());
    
        System.out.println("\npisimmän matkan teki:");
        System.out.println(s.pisimmanMatkanLiikkunut());
    }
    
}
```

Testit

```java

package fi.helsinki.cs.sateliittiseuranta;

import org.junit.Before;
import org.junit.Test;
import static org.junit.Assert.*;

import org.junit.Before;
import org.junit.Test;
import static org.junit.Assert.*;

public class SateliittiseurantaTest {
    
    Seuranta s;
    
    @Before
    public void setUp() {
        s = new Seuranta();
        s.lisaaLintu(1, "Heikki", "Lokki", "Laridae", "Rantalintujen eli kahlaajalintujen lahkoon (Charadriformes) kuuluva heimo, josta Suomessa tavataan hyvin yleisesti 8 lajia kolmesta eri suvusta. Maailmanlaajuisesti lokkien heimoon kuuluu lähes 70 lajia 15 eri suvusta.");
        s.lisaaLintu(2, "Liisa", "Lokki", "Laridae", "Rantalintujen eli kahlaajalintujen lahkoon (Charadriformes) kuuluva heimo, josta Suomessa tavataan hyvin yleisesti 8 lajia kolmesta eri suvusta. Maailmanlaajuisesti lokkien heimoon kuuluu lähes 70 lajia 15 eri suvusta.");
        s.lisaaLintu(3, "Olli", "Haukka", "Accipitridae", "Päiväpetolintujen lahkoon (Accipitriformes) kuuluva heimo. (Toinen lahkon Suomessa tavattavista heimoista on jalohaukat.) Suomessa haukkojen heimoon kuuluvat molemmat maassamme tavattavat kotkat, useat haukat sekä sääksi ja piekana.");
    
        int[] x1 = {0, 3, -1, -3, 3};
        int[] y1 = {0, 2, 1, 5, 8};
        s.lisaaPisteet(1, x1, y1);
        
        int[] x2 = {0, 2, 24};
        int[] y2 = {0, -7, 4};        
        s.lisaaPisteet(2, x2, y2);  

        s.lisaaPiste(3, 1, 1); 
        s.lisaaPiste(3, 2, 1); 
        s.lisaaPiste(3, 1, 2); 
        s.lisaaPiste(3, 2, -1); 
        s.lisaaPiste(3, 1, -1); 
        s.lisaaPiste(3, -3, 1);         
    }
    
    @Test
    public void pohjoisin(){
        Lintu lintu = s.pohjoisinVierailu();
        assertEquals(1, lintu.getTunnus());
    }
    
    @Test
    public void etelaisin(){
        Lintu lintu = s.etelaisinVierailu();
        assertEquals(2, lintu.getTunnus());
    }
    
    @Test
    public void pisinMatka(){
        Lintu lintu = s.pisimmanMatkanLiikkunut();
        assertEquals(2, lintu.getTunnus());
    }    
}
```