## huomioita viime viikosta 

### tab complete

Komentoriviä käyttäessä kannattaa ehdottomasti totutella _tab-completen_ käyttöön. _Tab_ on näppäin, joka näyttää suunilleen seuraavalta

![](https://github.com/mluukkai/otm2016/raw/master/img/tab.jpg)

Tab:ia painamalla voit komentorivillä täydentää kirjoittamasi komennon nimen tai parametrin. Esim. jos olet siirtymässä hakemistoon nimeltään _ohjelmistotekniikanmenetelmatsyksy2016_, riittää, että kirjoitat <code>cd oh</code> ja painat tabia. Jos hakemistossasi ei ole muita tiedostoja tai hakemistoja, jotka alkavat merkeillä _oh_, nimi täydentyy. Jos on, niin voit joutua kirjoittamaan merkin tai kaksi lisää.

Myös komentojen nimet voi täydentää tab-completella. Esim. haluat avat _chromium-browser_ web-selaimen komentoriviltä, riittää että kirjoitat <code>chro</code> ja painat tabia. Komennon nimi täydentyy.

Ei pidä myöskään unohtaa _nuolta ylöspäin_. Sen avulla voit selata aiemmin kirjoittamiasi komentoja.

### yhtäaikaiset terminaalit / terminaalin tabit

Suurin osa näytti pitävän edellisellä viikolla vain yhtä terminaali-ikkunaa kerrallaan auki. Useissa tilanteissa työtehosi moninkertaistuu, jos avaat useita terminaaleja näytöllä tai avaat yhteen terminaaliin useita "tabeja" eli välilehtiä. Uuden tabin saat avautumaan painamalla yhtä aikaa _ctrl_, _shift_ ja _t_ tai sovelluksen valikosta (joka laitoksen Linuxeissa sijaitsee ruudun yläreunassa).

## Versionhallinta

Tutustumme tänään versionhallintaan. 

Mitä tarkoitetaan versionhallinnalla? Lainaus sivulta [https://www.atlassian.com/git/tutorials](https://www.atlassian.com/git/tutorials)

> Version control systems are a category of software tools that help a software team manage changes to source code over time. Version control software keeps track of every modification to the code in a special kind of database. If a mistake is made, developers can turn back the clock and compare earlier versions of the code to help fix the mistake while minimizing disruption to all team members.

Vaikka ylläoleva puhuu versionhallinnasta ohjelmistotiimien yhteydessä, kannattaa versionhallintaa käyttää oikeastaan yhdenkin hengen projekteissa ja muunkinlaisen materiaalin, kuin koodin hallinnoimiseen. Esim. tämän kurssin kaikki materiaali on talletettu versionhallintaan.

Nykyään suosituin versionhallintaohjelmisto on [git](https://git-scm.com). Tutustumme tänään gitin alkeisiin. 

**HUOM** tämä tehtävä tulee tehdä Linuxilla tai Macilla, jolle on asennettu Git. Helpointa lienee tehdä tehtävä laitoksen koneella. Git kannattaa joka tapauksessa asentaa omalle koneelle. Gitin voi asentaa myös Windowsille.

## Gitin alkeet

### konfiguraatioita

Avaa terminaali. 

Määrittele gitille oma nimesi sekä käyttämäsi email-osoite antamalla komennot:

```
 git config --global user.name "Your Name"
 git config --global user.email you@example.com
```

Varmista, komennolla <code>git config -l</code>, että määrittelyt menivät oikein.

Määritellään vielä git käyttämään sopivia värejä komennolla <code>git config --global color.ui</code> ja **vaihdetaan gitin käyttämäksi oletuseditoriksi** _nano_ komennolla <code>git config --global core.editor nano</code>
* jos käytät vimiä, voit jättää oletuseditorin muuttamatta

### repositorio

Tee nyt sopiva hakemisto gitin harjoittelua varten ja mene hakemistoon, eli anna esim. komennot:
* mkdir otm_viikko3
* cd otm_viikko3

**HUOM:** varmista nyt että olet luomassasi hakemistossa, eli jos suoritat komennon _ls_, ei hakemistossa pitäisi olla mitään.

Luodaan hakemistosta paikallinen _git-repositorio_ antamalla komento <code>git init</code>

Git ilmoittaa alustaneensa repositorion:

<pre>
mluukkai@melkinpaasi:~/otm_viikko3$ git init
Initialised empty Git repository in /home/ad/fshome4/u4/m/mluukkai/Linux/otm_viikko3/.git/
</pre>

Jos katsot hakemiston sisältöä komennolla <code>ls -la</code> huomaat, että hakemiston sisälle on ilmestynyt hakemisto <code>.git</code>. Git käyttää luotua hakemistoa pitääkseen kirjaa repositorioon talletetuista tiedostoista.

**HUOM** koska hakemiston nimi (_.git_) alkaa pisteellä, ei komento _ls_ näytä sitä oletusarvoisesti. Parametri _a_ näyttää myös pisteellä alkavat tiedostot ja hakemistot. Kokeile, miten _ls -a_ ja _ls -la_ eroavat toisistaan!

Pysy edelleen repositorion sisältävässä hakemistossasi _ otm_viikko3_.

Luo hakemistoon tiedosto nimeltään _tiedosto.txt_, esim. komennolla <code>touch</code>. Luotuasi tiedoston, suorita komento <code>git status</code>:

<pre>
mluukkai@melkinpaasi:~/otm_viikko3$ touch tiedosto.txt
mluukkai@melkinpaasi:~/otm_viikko3$ git status
On branch master

Initial commit

Untracked files:
  (use "git add <file>..." to include in what will be committed)

	tiedosto.txt

nothing added to commit but untracked files present (use "git add" to track)
mluukkai@melkinpaasi:~/otm_viikko3$
</pre>

Git ilmoittaa, että on olemassa tiedosto, joka on tilassa _untracked_, eli tiedostoa ei ole lisätty versionhallinnan pariin.

Kuten komennon tuloste kertoo, tiedoston lisääminen gitin alaisuuteen (...to include in what will be committed) tapahtuu komennolla <code>git add tiedosto.txt</code>

Suorita lisäys ja sen jälkeen komento <code>git status</code>:

<pre>
mluukkai@melkinpaasi:~/otm_viikko3$ git add tiedosto.txt
mluukkai@melkinpaasi:~/otm_viikko3$ git status
On branch master

Initial commit

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)

	new file:   tiedosto.txt
</pre>

Git kertoo nyt, että _tiedosto.txt_ on niiden muutosten joukossa, jotka voidaan _commitoida_.

### commit

Commitoimisella tarkoitetaan tiedostojen ja hakemistojen sekä niihin liittyvien muutosten tallentamista _git-repositorioon_.

Suoritetaan commitointi antamalla komento <code>git commit -m"tiedosto.txt luotu"</code>

<pre>
mluukkai@melkinpaasi:~/otm_viikko3$ git commit -m"tiedosto.txt luotu"
[master (root-commit) 0e12cfa] tiedosto.txt luotu
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 tiedosto.txt
</pre>

Suorita jälleen komento <code>git status</code>

<pre>
mluukkai@melkinpaasi:~/otm_viikko3$ git status
On branch master
nothing to commit, working directory clean
</pre>

Git ilmoittaa, että _working directory clean_, eli hakemistosi on samassa tilassa kuin git-repositorio.

### working directory, index/staging,  repository  

**Muista käyttää tab-completea tehtäviä tehdessäsi!**

Kun teet muutoksia hakemistosi alla oleviin tiedostoihin (tai hakemistoihin), kohdistuvat muutokset _working directoryyn_ eli työhakemistoon. 
* Tee jokin muutos tiedostoon tiedosto.txt 
  * käytä tiedostojen editointiin _nano_-editoria. Editori käynnistyy komentoriviltä komennolla _nano tiedosto.txt_
  * saat tallennettua nanossa tiedoston painamalla yhtä aikaa _ctrl_ ja _o_
  * editori sulkeutuu painamalla _ctrl_ ja _x_
* Luo hakemistoon uusi tiedosto, nimeltään _toinen.txt_

Suorita jälleen <code>git status</code>

<pre>
mluukkai@melkinpaasi:~/otm_viikko3$ git status
On branch master
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

	modified:   tiedosto.txt

Untracked files:
  (use "git add <file>..." to include in what will be committed)

	toinen.txt

no changes added to commit (use "git add" and/or "git commit -a")
</pre>

Git ilmoittaa nyt, että uusi tiedosto on _untracked_ ja että aiemmassa tiedostossa on muutoksia, jotka eivät ole _staged for commit_.

Toimitaan ohjeen mukaan eli lisätään muutokset ja uusi tiedosto commitoitavien joukkoon. Molempien tiedostojen yhtäaikainen "addaaminen" onnistuu komennolla <code>git add .</code>

Tarkistetaan taas tilanne koennolla <code>git status</code>

<code>
mluukkai@melkinpaasi:~/otm_viikko3$ git status
On branch master
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

	modified:   tiedosto.txt
	new file:   toinen.txt
</code>

Sekä muutos että uusi tiedosto ovat nyt valmiina committoitavaksi. 

Committointi onnistuu komennolla _git commit_. Kuten edelliselläkin kerralla, annetaan komennolle parametrina _commit-viesti_, eli merkkijono, joka kuvaa mitä muutoksia uusi commit tuo edelliseen nähden:

<code>git commit -m"muutos ja lisäys"</code>

Tarkasta committoinnin jälkeen jälleen tilanne komennolla _git status_.

**HUOM** jos suoritat commitoinnin vahingossa ilman commit-viestiä, eli parametria _-m_, avaa git tekstieditorin ja olettaa että haluat kirjoittaa commit-viestin editoriin.

Tiedostot ja niihin tehdyt muutokset voivat siis olla gitin suhteen _kolmessa eri tilassa_. 
* Aluksi tiedostot (tai niihin tehdyt muutokset) ovat vain _working directoryssä_ ja git ei noteeraa niitä ennen kun ne lisätään komennolla <code>git add</code>. 
* Tämän jälkeen tiedostot ovat valmiina commitoitavaksi. Gitin terminologian mukaan valmiina committoitavaksi olevat tiedostot ovat _staging_-alueella.
*  Komento <code>git commit</code> siirtää stagingissa olevat muutokset repositorioon eli luo uuden _commitin_. 

Seuraava kuva havainnollistaa sitä, miten tiedoston _tila_ vaihtuu git-komentoja tekemällä.

![](https://github.com/mluukkai/otm2016/raw/master/img/lh3-2.png)

Kun tiedosto luodaan, menee se gitin _working directoryyn_. Komennolla _git add_ tiedosto siirtyy _staging_, alueelle, eli valmiiksi committointia varten. Stagingissa oleva tiedosto viedään (eli "commitoidaan") repositorioon komennolla _git commit_. Kun committoitua tiedostoa taas editoidaan, menevät muutokset jälleen _working directoryyn_.

## git commit

Jokainen komennon _git commit_ suorittaminen siis synnyttää repositorioon uuden commitin, eli uuden "tilan". Komennolla <code>git log</code> on mahdollista nähdä, mitä committeja repositorio sisältää:

<pre>
mluukkai@melkinpaasi:~/otm_viikko3$ git log
commit 50c786fdc41104cdfe3e60845df40820feb33d40
Author: Matti Luukkainen <mluukkai@iki.fi>
Date:   Mon Nov 7 18:18:19 2016 +0200

    lisäys ja muutos

commit 0e12cfa5de9186eb948ac446c6b3f240ff11189d
Author: Luukkainen Matti <mluukkai@melkinpaasi.cs.helsinki.fi>
Date:   Mon Nov 7 16:11:33 2016 +0200

    tiedosto.txt luotu
mluukkai@melkinpaasi:~/otm_viikko3$
</pre>

Gitin logi kertoo jokaisen commitin ajan, tekijän, viestin ja _tunnisteen_. Tunnisteita käytetään, jos on esim. tarvetta palata johonkin vanhan commitin tilaan. 


Voit selata logia nuolinäppäimillä. Pääset ulos _git log_:ista painamalla _q_.

## lisää harjoittelua

Muista käyttää komentoa _git status_ mahdollisimman usein!
* älä myöskään unohda tab-completea

* Luo tiedosto _kolmas.txt_. 
* Lisää se commitoitavaksi ja commitoi. 
* Muuta tiedostojen _toinen.txt_ ja _kolmas.txt_ sisältöä ja commitoi muutokset
* Luo hakemisto _stuff_ ja sen sisälle jokin tiedosto. 
* Lisää muutokset committoitavaksi ja committoi. 
  * Huomaa, että hakemiston lisääminen riittää, sen sisältämät tiedostot tulevat automaattisesti lisätyksi.
* Katso miltä git logi näyttää

## gitk

Giting committeja voi tarkastella myös graafisella _gitk_-komennolla (OSx:lle vastaava työkalu on [gitx](http://gitx.frim.nl)). Suorita komento repositoriossa:

![](https://github.com/mluukkai/otm2016/raw/master/img/lh3-1.png)

Vasemmalla yläkulmassa näet kaikki commitit. Uusin tilanne ylimpänä. Uusimman commitin nimi on *master*. Klikkaamalla commitia, näet muissa ikkunoissa commitiin liittyviä tietoja. Oikealla alakulmassa näet ne tiedostot, jotka ovat muuttuneet commitissa (jos valinta on _patch_) tai ne tiedostot, joita repositoriossa oli olemassa commitin aikana (jos valinta on _tree_). Vasemmassa alakulmassa pystyt tarkastelemaan commitin tiedostoihin tekemiä muutoksia tai tiedostojen tilaa commitin aikana.  Valinnat ovat hieman hämäävät sillä ne toimivat eri tavoin riippuen oikean puolen moodista.

Seuraavaa tehtävää tekiessäsi kannattaa terminaaliin avata uusi välilehti jotta voit pitää gitk:ta käynnissä.

* Kopioi tiedostoon _tiedosto.txt_ jostain paljon tekstiä ja commitoi tiedosto.
* Poista nyt osa tiedoston tekstistä ja lisää tiedostoon hieman lisää tekstiä.
* commitoi muutosten jälkeen
* Päivitä gitk:n näkymä (file/update) ja katso miten muutokset näkyvät (tarkastele kahta ylintä committia) 
  * valitse oikeasta alakulmasta _patch_ ja vasemmasta _diff_.
  * näin näet commitin aiheuttamat muutokset [diff](https://fi.wikipedia.org/wiki/Diff)-muodossa
  * jos oikealta on valittuna _tree_ näkyy vasemmalla puolella (valinnasta riippumatta) tiedostojen commitin aikainen tilanne 

## tiedoston poistaminen ja uudelleennimentä

* Poista tiedosto _toinen.txt_
* suorita _git status_
* commitoi muutos
  * poista ensin tiedosto gitin alaisuudesta komennolla _git rm_
* varmista komennolla _git status_ että kaikki on niinkuin kuuluukin
* muuta tiedoston _tiedosto.txt_ nimeksi _eka.txt_
  * uudelleennimentä tapahtuu komennolla _mv_
* suorita _git status_
  * miten git käsittelee uudelleennimennän?
* commitoi muutos

## git add -p

* Tee jotain muutoksia tiedostoihin _eka.txt_ ja _kolmas.txt_
  * tee sekä lisäyksiä että poistoja
* lisää ne commitoitavaksi komennolla _git add -p_
  * git näyttää nyt jokaisen tekemäsi muutoksen _patch_-muodossa ja pyytää varmistamaan lisätäänkö muutos commitoivaksi
  * hyväksy painamalla _y_ ja enter
* commitoi muutoset
* tee tiedostoihin tehtyjen muutosten commitoitavaksi lisääminen *aina* komennolla _git add -p_, näin pääset tarkastamaan, että muutokset ovat juuri ne mitä oletat olevasi lisäämässä
* Huomaa, että kokonaan uudet tiedostot eivät siirry committoitavaksi komennolla _git add -p_ 

## muutosten peruminen

Joskus tiedostoihin tulee tehtyä muutoksia, jotka on tarpeen perua 
* tee nyt joku muutos tiedostoon _eka.txt_, **älä** lisää tiedostoa committoitavaksi
* suorita komento *git status*

```bash
mluukkai@melkinpaasi:~/otm_viikko3$ git status
On branch master
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

	modified:   eka.txt

no changes added to commit (use "git add" and/or "git commit -a")
```

Kuten oletettua, git kertoo että olemme tehneet muutoksia jotka eivät ole "staged for commit", eli lisättyjä commitoitavaksi. 
* Päätetäänkin perua muutokset. Se onnistuu komennolla <code>git checkout -- eka.txt</code>
* Kun suoritat uudelleen komennon _git status_ huomaat, että working directory ei enää sisällä muutoksia:

```bash
mluukkai@melkinpaasi:~/otm_viikko3$ git checkout -- eka.txt
mluukkai@melkinpaasi:~/otm_viikko3$ git status
On branch master
nothing to commit, working directory clean
```

* Varmista vielä, että tiedoston sisältö on sama kuin ennen muutoksia

Myös stagingiin viety eli valmiina committoitavaksi oleva muutos voidaan perua. 
* Tee muutoksia tiedostoon _kolmas.txt_ ja lisää se committoitavaksi. **Älä** kuitenkaan committoi. 
* git statuksen pitäisi näyttää seuraavalta

``` bash
mluukkai@melkinpaasi:~/otm_viikko3$ git status
On branch master
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

	modified:   kolmas.txt

mluukkai@melkinpaasi:~/otm_viikko3$
```

Ohje muutoksen perumiseen löytyy git statuksen tulosteesta.
* suorita muutokset peruva komento <code>git reset HEAD kolmas.txt</code>
* katsotaan jälleen _git status_

``` pre
mluukkai@melkinpaasi:~/otm_viikko3$ git status
On branch master
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

	modified:   kolmas.txt

no changes added to commit (use "git add" and/or "git commit -a")
```

Tiedosto ei siis enää ole _staged_-tilassa, muutokset ovat kuitenkin _working directoryssä_, eli jos katsot tiedoston sisällön, muutokset ovat vielä olemassa
* pääset perumaan muutokset kokonaan antamalla komennon <code>git checkout -- kolmas.txt</code>
* varmista, että tiedosto on palannut muutoksia edeltävään tilaan

Seuraavassa tiedoston tilaa kuvaava kaavio täydennettynä, eli jos tiedosto on lisätty committoitavaksi, eli se on  _staged_, voidaan muutos perua komennolla _git reset HEAD_. Tällöin muutokset kuitenkin vielä jäävät tiedostoon, eli ovat _working directoryssä. Tiedosto saadaan palautettua repositoriossa olevaan edellisen  commitin tilaan komennolla _git checkout_.

![](https://github.com/mluukkai/otm2016/raw/master/img/lh3-3.png)

## harjoittelua

* luo hakemisto _tiedostoja_ ja hakemiston sisälle tiedostot _file1_, _file2_ ja _file3_
* commitoi muutokset
  * muista miten pystyt lisäämään kokonaisen hakemiston sisällön committoitavaksi yhdellä komennolla
* muuta tiedoston _file1_ sisältöä ja poista tiedosto _file2_
* peru muutokset!
* muuta tiedoston _file3_ sisältöä, lisää commitoitavaksi
* peru muutokset!
* poista tiedosto _file1_ ja uudelleennimeä tiedosto _file2_ tiedostoksi _file22_
* committoi 

## .gitignore

On tilanteita, joissa emme halua tiedostojen menevän versionhallinnan alaisuuteen. maven-projektien hakemisto _target_, joka sisältää [maven-komentojen aikaansaannokset](https://github.com/mluukkai/OTM2016/wiki/Viikon-2-paikanpaalla-tehtavat#3-maven-projektin-hakemistorakenne), on tyypillisesti hakemisto, jota emme halua versionhallinnan pariin.

Git-repositorion juureen sijoitettavassa [.gitignore](https://www.atlassian.com/git/tutorials/gitignore)-tiedostossa voidaan määritellä, mitä tiedostoja ja hakemistoja git jättää huomioimatta eli _ignoroi_

* Muuta viime viikon paikanpäällä tehtävässä tekemäsi hakemisto _Unicafe_ git-repositorioksi
  * komento _git init_
  * **HUOM:** älä vielä lisää mitään commitoitavaksi!
  * muista tässäkin myös komennon _git status_ aktiivinen käyttö!
* Luodaan repositorion juureen tiedosto _.gitignore_ ja määritellään siihen ignoroitavaksi hakemisto _target_ ja tiedosto _nbactions.xml_, eli
  * luo tiedosto nanolla
  * tiedoston sisällöksi tulee

<pre>
target
nbactions.xml
</pre>

* kun nyt teet komennon _git status_ pitäisi tuloksen olla seuraava:

<pre>
mluukkai@melkki:~/Unicafe$ git status
On branch master

Initial commit

Untracked files:
  (use "git add <file>..." to include in what will be committed)

	.gitignore
	pom.xml
	src/
</pre>

* eli vaikka hakemistossa on tiedosto _nbactions.xml_ sekä alihakemisto _target_, ei git niitä huomioi
* lisää hakemiston sisältö repositorioon
* commitoi 
* tarkasta tilanne komennolla _git status_
* kokeile nyt suorittaa maven-komentoja, jotka tekevät muutoksia hakemistoon _target_
  * esim. testien suoritus ja testiraportin generointi
* tarkasta komennolla _git status_, että git ei välitä muutoksista
* tee jokin muutos projektin koodiin ja tarkasta että git huomaa tilanteen
* commitoi muutoset