# KESKEN. ÄLÄÄ TEE VIELÄ!

Jatkamme tänään 2 viikon tauon jälkeen gitin harjoittelua. Jos et tehnyt [viikon 3 git tehtäviä](https://github.com/mluukkai/OTM2016/wiki/Viikon-5-paikanpaalla-tehtavat/) tämän viikon tehtäviä ei ole mielekästä edes yrittää. Jos näin kävi, tee nyt viikon 3 tehtävät.

## kertausta

* Tee uusi hakemisto
* Tee hakemistosta git-repositorio
  * muista koko ajan käyttää tärkeää komentoa _git status_
* Lisää hakemistoon tiedosto nimeltään README.md
* Kirjoita tiedostoon jotain
  * muotoile tekstisi [markup-notaatiota](https://jira.atlassian.com/secure/WikiRendererHelpAction.jspa?section=all) käyttäen, tee tiedostoon esim. jokin otsikko, tavallista tekstiä, joka sisältää tummennettuja ja vinonnettuja osuuksia
  * näemme pian tekstin ruudulla muotoiltuna
  * käytä nano-editoria
* commitoi tiedosto

## turhien tiedostojen ignorointi

Monet ohjelmat generoivat tiedostoja ja hakemistoja omien konfiguraatioidensa ym. tallentamista varten. Yleensä ei ole mielekästä tallettaa niitä git-repositorioon joten ne on syytä määritellä [.gitignore](https://github.com/mluukkai/OTM2016/wiki/Viikon-3-paikanpaalla-tehtavat#gitignore)-tiedostossa ignoroitavaksi.

Käytetään nyt hieman graafista gedit-editoria. Avaa gedit ja varmista asetuksista (edit/preferences), että se on määritelty tekemään automaattisia backup-tiedostoja

![](https://github.com/mluukkai/otm2016/raw/master/img/lh5-1.png)

**HUOM** tee komennot täsmälleen ohjeen mukaisessa järjestyksessä

* editoi tiedostoa README.md geditillä
  * lisää tekstiin esim. _quote_-osio
* talleta muutokset
* tarkista nyt hakemiston tilanne (komennolla ls) sekä git status
* hakemistoon olisi pitänyt syntyä "matotiedosto" _README.md~_ 
  * matotiedoston pitäisi olla gitin suhteen tilassa _Untracked_
* kyseessä on geditin tiedoston vanhasta versiosta tekemä backup

Koska käytämme versionhallintaa, ei editorin tekemille backupeille ole käyttöä, versionhallintahan mahdollistaa paluun tiedoston vanhoihin versioihin.

* gitignoraa matotiedosto
  * eli tee hakemistoon tiedosto _.gitignore_ ja merkkaa siihen README.md~ ignoroitavksi
* varmista nyt komennolla _git status_ että README.md:n matoversio on ignoroitu
* lisää ja commitoi tiedosto .gitignore

* Tee repositoriosi sisälle uusi hakemisto _dokumentointi_ ja sen sisälle tiedosto _kaytto-ohje.md_ kirjota tiedostoon jotain
* lisää ja commitoi muutokset
* editoi käyttöohjetta gedit-editorilla
* huomaat, että jälleen syntyy matotiedosto

Ei ole käytännöllistä lisätä .gitignore-tiedostoon erikseen jokaista erillisä matotiedostoa. Onneksi voimme määritellä ignoroitavksi _tiedostopatternin_ eli joukon samaan tapaan nimettyjä tai samassa hakemistossa sijaitsevia tiedostoja.
* määrittele ignoroitavaksi repositorion kaikki tiedostot, joiden nimi päättyy matoon eli merkkiin ~
* ohjeen sopivan tiedostopatternin tekemiseksi löydät [täältä](https://www.atlassian.com/git/tutorials/gitignore/#git-ignore-patterns)
* varmista, että käyttöohjeen mato ei näy git statuksessa
* tee joku uusi tiedosto repositorioon, editoi sitä tallennuksen jälkeen ja tallenna uudelleen 
* varmista että mato ei tule versionhallinnan piiriin

Vaikka käytimme nyt gedit-editoria, kyseessä on niin huono editori, että sen käyttö ei ole kovin suositeltavaa. Parempia editodeja ovat esim. [Atom](https://atom.io) ja [sublime text](https://www.sublimetext.com).

## Github 

Gitin käytöstä on toki hyötyä jo harjoittelemallammekin tavalla, eli muodostamalla paikallisen koneen hakemistosta repositorio. Pääsemme kuitenkin nauttimaan kertaluokkaa suuremmista hyödyistä liittämällä repositoriomme internetissä olevaan _etärepositorioon_. Etärepositorion kautta repositorion tiedostot on helppo jakaa useiden koneiden tai/ja useiden käyttäjien kesken.

Internetin johtava paikka etärepositorioiden tallettamiseen on [GitHub](https://github.com)

* Luo itsellesi tunnus GitHubiin 
* Luo uusi repositorio
  * uuden repositorion luomistoiminto löytyy vasemman ylänurkan plus-symboolin alta
* Älä laita rastia kohtaan *Initialize this repository with a README*

![](https://github.com/mluukkai/otm2016/raw/master/img/lh5-1.png)

Seuraavaksi haluamme liittää GitHubiin luodun repositorion paikallisen koneen repositorin etärepositorioksi.
* etärepositorion lisääminen onnistuu komennolla _git remote add_
* kopioi GitHubiin avautuneesta näkymästä ylempi rivi kohdasta ...or push an existing repository from the command line*
* omassa esimerkissäni rivi on

´´´
git remote add origin git@github.com:mluukkai-cs/otm2016-viikko5.git
´´´
* pastea rivi komentoriville ja suorita komento painamalla enter
* suorita komento _git remote -v_
* tulostus kertoo, että githubin etärepositorio on liitetty paikalliseen repositorioosi nimellä _origin_

´´´
mluukkai@melkki:~/otm_viikko5$ git remote  -v
origin	git@github.com:mluukkai-cs/otm2016-viikko5.git (fetch)
origin	git@github.com:mluukkai-cs/otm2016-viikko5.git (push)
´´´

* _origin_ on etärepositorion oletusarvoinen nimi. Nimi voi mikä tahansa ja etärepositorioitakin voi olla useita

* voimme siirtää repositoriomme tilan etärepositorioon komennolla _git push_
* kokeillaan

´´´
mluukkai@melkki:~/otm_viikko5$ git push
fatal: The current branch master has no upstream branch.
To push the current branch and set the remote as upstream, use

    git push --set-upstream origin master
´´´

Tulee pieni valitus ja git ehdottaa komennon parametrillista versiota. Kokeillaan sitä:

´´´
mluukkai@melkki:~/otm_viikko5$ git push --set-upstream origin master
Warning: Permanently added the RSA host key for IP address '192.30.253.112' to the list of known hosts.
Permission denied (publickey).
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
´´´

Pushaus ei edelleenkään toimi. Nyt kyse on siitä, että git haluaisi suorittaa _julkisen avaimen_ autentikoinnin. Se ei kuitenkaan onnistu koska emme ole kertoneet gitille julkista salausavaintamme.

* ssh key

* push
* pull

* forwardissue

* clone


## readmen linkki

## git

* vanhojen committien katsominen

## mvn

* jar

## Github 

* release