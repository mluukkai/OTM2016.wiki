Jatkamme tänään 2 viikon tauon jälkeen gitin harjoittelua. Jos et tehnyt [viikon 3 git tehtäviä](https://github.com/mluukkai/OTM2016/wiki/Viikon-5-paikanpaalla-tehtavat/) tämän viikon tehtäviä ei ole mielekästä edes yrittää. Jos näin kävi, tee nyt viikon 3 tehtävät.

## kertausta

**HUOM** olethan jo konfiguroinut gitin viikon 3 [ohjeen](https://github.com/mluukkai/OTM2016/wiki/Viikon-3-paikanpaalla-tehtavat#konfiguraatioita) mukaan!  

* Tee uusi hakemisto
* Tee hakemistosta git-repositorio
  * muista koko ajan käyttää tärkeää komentoa _git status_
  * muista myös _git add -p_ muutoksia lisätessäsi
* Lisää hakemistoon tiedosto nimeltään README.md
* Kirjoita tiedostoon jotain
  * käytä nano-editoria
  * muotoile tekstisi [markdown-notaatiota](https://guides.github.com/features/mastering-markdown/) käyttäen, tee tiedostoon esim. jokin otsikko, tavallista tekstiä, joka sisältää tummennettuja ja vinonnettuja osuuksia
  * näemme pian tekstin ruudulla muotoiltuna
* commitoi tiedosto
  * muista aina commitoinnin yhteydessä _lisätä_ tiedosto/muutokset commitoitavaksi

## turhien tiedostojen ignorointi

Monet ohjelmat generoivat tiedostoja ja hakemistoja omien konfiguraatioidensa ym. tallentamista varten. Yleensä ei ole mielekästä tallettaa niitä git-repositorioon joten ne on syytä määritellä [.gitignore](https://github.com/mluukkai/OTM2016/wiki/Viikon-3-paikanpaalla-tehtavat#gitignore)-tiedostossa ignoroitavaksi.

Käytetään nyt hieman graafista gedit-editoria. Avaa gedit ja varmista asetuksista (edit/preferences, huomaa että valikko löytyy laitoksen koneilla koko **ruudun yläosasta**), että se on määritelty tekemään automaattisia backup-tiedostoja

<img src="https://github.com/mluukkai/otm2016/raw/master/img/lh5-1.png" alt="alt text" width="400">

**HUOM** tee komennot täsmälleen ohjeen mukaisessa järjestyksessä

* editoi tiedostoa README.md geditillä
  * lisää tekstiin esim. _blockquote_
* talleta muutokset
  * **ÄLÄ** lisää ja commoittoi muutoksia vielä!
  * vaan vasta siinä vaiheessa kun kohta gitignoroimme madot
* tarkista nyt hakemiston tilanne (komennolla ls) sekä git status
* hakemistoon olisi pitänyt syntyä "matotiedosto" _README.md~_ 
  * matotiedoston pitäisi olla gitin suhteen tilassa _Untracked_
* kyseessä on geditin tiedoston vanhasta versiosta tekemä backup

Koska käytämme versionhallintaa, ei editorin tekemille backupeille ole käyttöä, versionhallintahan mahdollistaa paluun tiedoston vanhoihin versioihin.

* gitignoraa matotiedosto
  * eli tee hakemistoon tiedosto _.gitignore_ ja merkkaa siihen README.md~ ignoroitavaksi
* varmista nyt komennolla _git status_ että README.md:n matoversio on ignoroitu
* lisää ja commitoi tiedosto .gitignore

* Tee repositoriosi sisälle uusi hakemisto _dokumentointi_ ja sen sisälle tiedosto _kaytto-ohje.md_ kirjoita tiedostoon jotain
* lisää ja commitoi muutokset
* editoi käyttöohjetta gedit-editorilla
* huomaat, että jälleen syntyy matotiedosto

Ei ole käytännöllistä lisätä .gitignore-tiedostoon erikseen jokaista erillistä matotiedostoa. Onneksi voimme määritellä ignoroitavksi _tiedostopatternin_ eli joukon samaan tapaan nimettyjä tai samassa hakemistossa sijaitsevia tiedostoja.
* määrittele ignoroitavaksi repositorion kaikki tiedostot, joiden nimi päättyy matoon eli merkkiin ~
* ohjeen sopivan tiedostopatternin tekemiseksi löydät [täältä](https://www.atlassian.com/git/tutorials/gitignore/#git-ignore-patterns)
* varmista, että käyttöohjeen mato ei näy git statuksessa
* tee joku uusi tiedosto repositorioon, editoi sitä tallennuksen jälkeen ja tallenna uudelleen 
* varmista että mato ei tule versionhallinnan piiriin
* lisää ja commitoi muutokset repositorioon

Vaikka käytimme nyt gedit-editoria, kyseessä on niin **huono editori**, että sen käyttö ei ole suositeltavaa (esim. ohjelmoitaessa). Parempia editoreja ovat esim. [Atom](https://atom.io) ja [sublime text](https://www.sublimetext.com).

## Github 

Gitin käytöstä on toki hyötyä jo harjoittelemallammekin tavalla, eli muodostamalla paikallisen koneen hakemistosta repositorio. Pääsemme kuitenkin nauttimaan kertaluokkaa suuremmista hyödyistä liittämällä repositoriomme internetissä olevaan _etärepositorioon_. Etärepositorion kautta repositorion tiedostot on helppo jakaa useiden koneiden tai/ja useiden käyttäjien kesken.

Internetin johtava paikka etärepositorioiden tallettamiseen on [GitHub](https://github.com)

* Luo itsellesi tunnus GitHubiin 
* Luo uusi repositorio
  * uuden repositorion luomistoiminto löytyy vasemman ylänurkan plus-symboolin alta
* **Älä laita rastia** kohtaan *Initialize this repository with a README*

<img src="https://github.com/mluukkai/otm2016/raw/master/img/lh5-2.png" alt="alt text" width="600">

Seuraavaksi haluamme liittää GitHubiin luodun repositorion paikallisen koneen repositorin etärepositorioksi.
* etärepositorion lisääminen onnistuu komennolla _git remote add_
* varmista, että kohdasta "Quick setup..." on valittu **SSH**

<img src="https://github.com/mluukkai/otm2016/raw/master/img/lh5-7.png" alt="alt text" width="600">

* kopioi GitHubiin avautuneesta näkymästä ylempi rivi kohdasta *...or push an existing repository from the command line*
* omassa esimerkissäni rivi on

``` bash 
git remote add origin git@github.com:mluukkai-cs/otm2016-git-viikko5.git
```

* pastea rivi komentoriville ja suorita komento painamalla enter
* suorita komento _git remote -v_
* tulostus kertoo, että githubin etärepositorio on liitetty paikalliseen repositorioosi nimellä _origin_

``` bash
mluukkai@melkki:~/otm_viikko5$ git remote  -v
origin	git@github.com:mluukkai-cs/otm2016-git-viikko5.git (fetch)
origin	git@github.com:mluukkai-cs/otm2016-git-viikko5.git (push)
```

* _origin_ on etärepositorion oletusarvoinen nimi. Nimi voi olla mikä tahansa ja etärepositorioitakin voi olla useita

* voimme siirtää repositoriomme tilan etärepositorioon komennolla _git push_
* kokeillaan

```
mluukkai@melkki:~/otm_viikko5$ git push
fatal: The current branch master has no upstream branch.
To push the current branch and set the remote as upstream, use

    git push --set-upstream origin master
```

Tulee pieni valitus ja git ehdottaa komennon parametrillista versiota. Kokeillaan sitä:

```
mluukkai@melkki:~/otm_viikko5$ git push --set-upstream origin master
Warning: Permanently added the RSA host key for IP address '192.30.253.112' to the list of known hosts.
Permission denied (publickey).
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
```

## julkinen avain

Jos olet jo asettanut julkisen avaimen esim. Tietokantojen perusteissa, pushauksen pitäisi toimia ja voit siirtyä [seuraavaan kohtaan](https://github.com/mluukkai/OTM2016/wiki/Viikon-5-paikanpaalla-tehtavat#tiedostot-githubissa).

Pushaus ei edelleenkään toimi. Nyt kyse on siitä, että git haluaisi suorittaa [julkisen avaimen](https://the.earth.li/~sgtatham/putty/0.55/htmldoc/Chapter8.html) autentikoinnin. Se ei kuitenkaan onnistu koska emme ole kertoneet gitille julkista salausavaintamme.

* luo salausavain antamalla komentoriviltä komento _ssh-keygen_
  * voit vastata kaikkiin kysymyksiin enterillä
* syntyy kaksi salausavainta, salainen ja julkinen. ne sijoitetaan kotihakemistosi alla olevaan hakemistoon _.ssh_
* mene hakemistoon ja katso hakemiston sisältöä
* tiedosto _id_rsa.pub_ sisältää julkisen avaimen, se on tarkoitus kopioida githubiin jotta avaimeen perustuva kirjautuminen onnistuisi
* näet tiedoston sisällön komennolla _cat id_rsa.pub_

* mene GitHubin asetussivulle klikkaamalla oikean yläkulman symbolista ja valitsemalla _settings_
* valitse settingseistä _SSH and GPG keys_
* luo uusi _SSH-avain_ 
  * anna avaimelle joku _title_ (esim. laitos) ja kopioi tiedoston id_rsa.pub sisältö kohtaan _key_

* Suorita uudelleen push:

```
mluukkai@melkki:~/otm_viikko5$ git push --set-upstream origin master
Counting objects: 8, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (4/4), done.
Writing objects: 100% (8/8), 714 bytes | 0 bytes/s, done.
Total 8 (delta 0), reused 0 (delta 0)
To git@github.com:mluukkai-cs/otm2016-viikko5.git
 * [new branch]      master -> master
Branch master set up to track remote branch master from origin.
``` 

* nyt kaikki näyttää toimivan

## Tiedostot GitHubissa

* mene GitHub-repositoriosi sivulle
  * löydät kaikki repositoriosi valitsemalla GitHubin oikeasta yläkulmasta klikkaamalla "your profile" ja avautuvasta näkymästä "repositories"
* huomaat että tiedostot näkyvät nyt repositorion sivulla. sivulle renderöityy repositorion juuressa olevan README.md:n sisältö markdown-muotoiltuna

* voit editoida repositoriossa olevia tiedostoja suoraan githubin editorilla menemällä tiedoston sivulle ja painamalla kynäsymbolia
* tee README.md:hen linkki käyttöohjeeseen, eli repositoriossa olevan hakemiston _dokumentointi_ sisältämään tiedostoon _kaytto-ohje.md_
  * ohje linkin muodostamiseen löytyy [täältä](https://guides.github.com/features/mastering-markdown/)
  * käyttöohjeen urlin saat navigoimalla GitHubissa tiedostoon ja kopioimalla osoitteen selaimen osoiteriviltä 
* jos teet kaiken oikein, pääset README.md:ssä olevaa luomaasi linkkiä klikkaamalla käyttöohjeeseen

* GitHubissa tekemämme muutokset ovat tehneet etärepositorioon uuden commitin
* etärepositorio on nyt _edellä_ paikallista repositorioamme
* saamme tuotua muutokset paikalliselle koneelle komennolla _git pull_
* kokeile komentoa ja varmista, että muuttunut sisältö on nyt paikallisessa repositoriossa

## matotiedosto GitHubissa

Jos GitHubiin päätyi matotiedosto gitignorauksesta huolimatta, pyydä ohjaajalta neuvoa miten saat sen pois... GitHubiin ei kannata laittaa mitään matotiedostojen tapaista roskaa, ne antavat erittäin epäammattilaismaisen vaikutelman.

## lisää githubia

* Tee paikallisella koneella jokin muutos esim. tiedostoon README.md
* lisää ja committaa muutos
* vie muutokset githubiin komennolla _git push_
* varmista GitHubista että muutokset näkyvät

* Paikallinen repositoriosi ja GitHubin etärepositorio ovat jälleen samassa tilassa. 
* Lisää GitHubin avulla hakemistoon _dokumentaatio_ uusi tiedosto, nimeltään *maarittelydokumentti.md*
  * piirrä [yuml.me](http://yuml.me):lla joku kaavio (valmiit esimerkkikaaviot käyvät)
  * lisää kaavio kuvaksi määrittelydokumenttiin
* Tee README.md:sta linkki uuteen tiedostoon
* pullaa muutokset paikalliselle koneelle

## paikallisen ja etärepositorion epäsynkrooni

* joskus käy niin, että paikallinen ja etärepositorio menevät epäsynkroniin, siten että molempiin tehdään yhtäaikaa uusi commit
* luodaan tälläinen tilanne
* tee paikalliseen repositorioon muutos tiedostoon _README.md_, lisää ja committoi muutos
  * **älä** pushaa muutosta GitHubiin
* tee GitHubiin muutos johonkin muualle, esim. tiedostoon _kaytto-ohje.md_
  * editoi siis tiedostoa suoraan GitHubissa
* yritä nyt pushata paikallisen repositorion muutokset githubiin
* seurauksena on virheilmoitus

``` 
mluukkai@melkki:~/otm_viikko5$ git push
To git@github.com:mluukkai-cs/otm2016-viikko5.git
 ! [rejected]        master -> master (fetch first)
error: failed to push some refs to 'git@github.com:mluukkai-cs/otm2016-viikko5.git'
hint: Updates were rejected because the remote contains work that you do
hint: not have locally. This is usually caused by another repository pushing
hint: to the same ref. You may want to first integrate the remote changes
hint: (e.g., 'git pull ...') before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
mluukkai@melkki:~/otm_viikko5$
``` 

* Tulet törmäämään tähän varmaan useasti jatkossakin.
* Ongelma ei ole paha. Koska paikalliset ja GitHubin muutokset ovat kohdistuneet eri tiedostoihin selviämme helposti 
* ensin pullaamme muutokset paikalliseen repositorioon komennolla _git pull_
  * pullaaminen synnyttää ns. merge commitin jolle joudumme määrittelemään commit-viestin avautuvaan editoriin
  * oletusarvoinen viesti käy, eli riittää että poistut editorista tallentaen muutokset
* ja pushaamme ne uudelleen githubiin
* nyt paikallinen ja etärepositorio ovat taas synkroonissa
* katso repositorion tilaa nyt komennolla _gitk_
* näet, että repositorion uusimmalla commitilla on nyt kaksi edeltäjää, paikallinen commit ja etärepositorion commit

<img src="https://github.com/mluukkai/otm2016/raw/master/img/lh5-3.png" alt="alt text" width="800">

Jos muutokset olisivat kohdistuneet samaan tiedostoon, olisi syntynyt hieman vakavampi tilanne, eli _merge-konflikti_. Konfliktit on pakko selvittää itse editorin avulla. On toki olemassa työkaluja, mergetooleja, jotka auttavat konfliktin selvittämisessä. Emme kuitenkaan mene tällä kurssilla merge-konflikteihin.

Nyrkkisääntönä kannattaa pitää aina sitä, että kun rupeat työskentelemään paikallisessa repositoriossa, pullaa ensin kaikki muutokset etärepositoriosta. Ja kun lopetat työskentelyn, pushaa muutokset etärepositorioon. Näin konflikteja ei yhden ihmisen työskentelyssä todennäköisesti tule.

## GitHubissa olevan repositorion kloonaaminen

Teimme äsken repositorion ensin paikallisesti ja linkitimme sen GitHubissa olevaan etärepositorioon. Usein tilanne on sellainen, missä haluaisimme GitHubissa jo olevan repositorion omalle koneellemme. Tähän on tarkoitettu gitin komento clone.

* Luo GitHubiin uusi repositorio, laita tällä kertaa rasti kohtaan "Initialize this repository with a README"
* GitHub luo repositorion sisälle README.md:n
* Lisää githubista repositorioon uusi tiedosto ja tee jotain muutoksia README.md:hen
* klikkaa kohtaa _clone or download_ ja kopioi kloonausurl
  * varmista että valittuna on "clone with SSH"

<img src="https://github.com/mluukkai/otm2016/raw/master/img/lh5-4.png" alt="alt text" width="400">

* mene sopvaan hakemistoon paikallisella koneella
  * **ÄLÄ** kuitenkaan mene minkään git-repositorion sisälle
* anna kloonauskomento, parametrina kloonausurl

``` 
mluukkai@melkinkari:~$ git clone git@github.com:mluukkai-cs/otm2016-uusi.git
Cloning into 'otm2016-uusi'...
remote: Counting objects: 9, done.
remote: Compressing objects: 100% (5/5), done.
remote: Total 9 (delta 0), reused 0 (delta 0), pack-reused 0
Receiving objects: 100% (9/9), done.
Checking connectivity... done.
mluukkai@melkinkari:~$
``` 

Hakemistoosi syntyy uusi hakemisto, esimerkissä nimeltään _otm2016-uusi_, eli oletusarvoisesti nimi päätellään kloonausurlista. Uuden hakemiston nimen voi myös määritellä itse antamalla komennolle lisäparametrin:

``` 
git clone git@github.com:mluukkai-cs/otm2016-uusi.git hakemiston_nimi
``` 

Syntynyt hakemisto on nyt git-repositorio, jonka sisältö on sama kuin etärepositoriossa.
* tee repositorioon jokin muutos, lisää ja committoi
* push muutokset githubiin
* varmista GitHubista että muutos menee perille

## hieman lisää mavenia

* Luo NetBeansilla maven-muotoinen projekti, jonka sijoitat tehtävien alussa tekemäsi _repositoriosi juureen_.
  * projektin sijainnin pystyt määrittelemään uuden projektin luomisdialogin kohdassa _project location_
* Jos loit sovelluksen oikeaan paikkaan _git status_ -komennon tuloste on suunilleen seuraavanlainen

``` 
mluukkai@melkki:~/otm_viikko5$ git status
On branch master

Initial commit

Untracked files:
  (use "git add <file>..." to include in what will be committed)

	otmtestiappi/

nothing added to commit but untracked files present (use "git add" to track)
``` 

* lisää ja commitoi sovellus repositorioon
* tee sovellukselle yksinkertainen pääohjelma, eli luokka jonka sisällä on metodi

``` java
    public static void main(String[] args) {
        System.out.println("testing...");
    }
``` 

* **ÄLÄ** vielä suorita ohjelmaa
* lisää ja commitoi sovellus repositorioon
* kuten muistamme, maven-projektien alle syntyy komentojen suorittamisen seurauksena hakemisto _target_
* emme halua hakemistoa git-repositorioomme, eli se tulee ignoroida
* suorita nyt ohjelma
* huomaat että sovelluksen alle muodostuu hakemisto _target_
* jos kokeilet mitä _git status_ sanoo, huomaat että yllättäen git ignoroi syntyneen target-hakemiston
* NetBeans onkin lisännyt automaattisesti hakemiston ignoroitavksi
* Katso miltä .gitignore näyttää, lisää ja commitoi siihen tullut muutos

Haluamme suorittaa ohjelmamme komentoriviltä ja laittaa ohjelmamme julkisesti saataville, siten että kuka tahasa pystyy käyttämään ohjelmaa. Tämä onnistuu helposti jos paketoimme ohjelmamme [jar-paketiksi](https://en.wikipedia.org/wiki/JAR_(file_format))

Jar-tiedosto on helppo luoda mavenilla. Tarvitsemme hieman konfigurointia.
* Lisää seuraava tiedoston pom.xml sisälle, esim. juuri ennen viimeistä riviä.
  * tiedostoa kannattaa editoida NetBeansilla


```xml
    <build> 
       <plugins>
           <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-shade-plugin</artifactId>
                <version>1.6</version>
                <executions>
                    <execution>
                        <phase>package</phase>
                        <goals>
                            <goal>shade</goal>
                        </goals>
                        <configuration>
                            <transformers>
                                <transformer implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                                    <mainClass>fi.helsinki.cs.otmtestiappi.Main</mainClass>
                                </transformer>
                            </transformers>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>        
``` 

Huomaa, että kohdan _mainClass_ on oltava **täsmälleen sama** kuin pääohjelman sisältävän luokan täydellinen nimi:

<img src="https://github.com/mluukkai/otm2016/raw/master/img/lh5-5.png" alt="alt text" width="800">

* Saat nyt luotua jar-tiedoston antamalla komentoriviltä komennon _mvn package_
* komento luo hakemiston _target_ sisälle kaksi jar-päätteistä tiedostoa, niistä oikea on se, jonka nimessä *ei* ole sanaa original
* ohjelman voi nyt suorittaa komennolla <code>java -jar jartiedoston_nimi.jar</code>
* suorita ohjelma komentoriviltä

## Github release

Jar-tiedosto siis generoituu hakemistoon target, eli se ei tallennu repositorioon. Miten saamme levitettyä ohjelmistomme potentiaalisille käyttäjille? 

Yksi mahdollisuus on luoda GitHubiin release, eli julkaistu versio.
* klikkaa repositorion GitHub-sivulta kohtaa "0 releases"
* määrittele julkaisun tiedot ja lisää jar-tiedosto klikkaamalla kohtaa "Attach binaries..."
  * jar-tiedosto kannattaa ehkä uudelleennimetä, mavenin generoima tiedostonimi on hieman ikävä

<img src="https://github.com/mluukkai/otm2016/raw/master/img/lh5-6.png" alt="alt text" width="800">

Nyt koodi on kenen tahansa ladattavissa menemällä GitHub-repositorioosi, ja klikkaamalla repositoriosivusi kohtaa "1 release" ja suoritettavissa komennolla <code>java -jar tiedostonnimi.jar</code> olettaen että koneelle on asennettu Javan versio 1.8

Tämän kurssin osalta git-harjoittelumme loppuu tähän. Nyt opittu riittää hyvin yhden ihmisen käyttöön, esim. ohjelmoinnin harjoitustyön yhteydessä.

Gitissä on runsaasti hyödyllisiä ominaisuuksia joihin emme vielä tutustuneet. Nopeimmat voivat vielä tehdä seuraavan bonus-tehtävän.

## bonustehtävä: branchit

Tutustu gitin brancheihin lukemalla [tämä](https://www.atlassian.com/git/tutorials/using-branches/git-branch)
* Tee projektiisi uusi branchi ja siirry branchiin
* Laajenna ohjelmaasi haluamallasi tavalla, lisää ja committoi muutokset uuteen branchiin
* Kun olet tyytyväinen muutoksiisi, pushaa branchi GitHubiin
  * ym. tutoriaali ei kerro miten tämä onnistuu, googlaa ohje...
* Tee uuteen branchiin jokin muutos GitHubissa
* Pullaa muutokset paikalliseen repositorioon
* katso komennolla _gitk -a_ miltä repositoriosi tällä hetkellä näyttää
* Mergeä branchiin tekemät muutoksesi masteriin
* katso repositorion tila mergeämisen jälkeen komennolla _gitk -a_
* laita vielä GitHub ajantasalle 

## lisää gitiä

Gitin opiskelua kannattaa ilman muuta jatkaa myös omin päin. Internetistä löytyy suuri määrä enemmän tai vähemmän hyviä tutoriaaleja. Seuraavassa muutama linkki
* <https://www.atlassian.com/git/tutorials/>
* <http://learngitbranching.js.org>
* <http://ohshitgit.com>
* valmiita gitignoremäärittelyjä erityyppisille projekteille <https://github.com/github/gitignore>