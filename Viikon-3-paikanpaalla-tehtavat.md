# KESKEN, ÄLÄ TEE

Tutustumme tänään versionhallintaan.

## Versionhallinta

Mitä tarkoitetaan versionhallinnalla? Lainaus sivulta [https://www.atlassian.com/git/tutorials](https://www.atlassian.com/git/tutorials)

> Version control systems are a category of software tools that help a software team manage changes to source code over time. Version control software keeps track of every modification to the code in a special kind of database. If a mistake is made, developers can turn back the clock and compare earlier versions of the code to help fix the mistake while minimizing disruption to all team members.

Vaikka ylläoleva puhuu versionhallinnasta ohjelmistotiimien yhteydessä, kannattaa versionhallintaa käyttää oikeastaan yhdenkin hengen projekteissa ja muunkinlaisen materiaalin kuin koodin hallinnoimiseen. Esim. tämän kurssin kaikki materiaali on versionhallinnassa.

Nykyään suosituin versionhallintaohjelmisto on [git](https://git-scm.com). Tutustumme tänään gitin alkeisiin. 

## Gitin alkeet

Avaa terminaali ja luo sinne sopiva hakemisto. Mene hakemistoon.

### repositorio

Luodaan hakemistosta paikallinen _git-repositorio_ antamalla komento <code>git init</code>

Git ilmoittaa alustaneensa repositorion:

<pre>
mluukkai@melkinpaasi:~/otm_viikko3$ git init
Initialised empty Git repository in /home/ad/fshome4/u4/m/mluukkai/Linux/otm_viikko3/.git/
</pre>

Jos katsot hakemiston sisältöä komennolla <code>ls -la</code> huomaat, että hakemiston sisälle on ilmestynyt hakemisto <code>.git</code>. Git käyttää luotua hakemistoa pitääkseen kirjaa repositorioon talletetuista tiedostoista.

Luo hakemistoon tiedosto, esim. komennolla <code>touch</code>. Luotuasi tiedoston, suorita komento <code>git status</code>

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

Suorita komennon jälkeen jälleen < code >git status</code>:

<pre>
mluukkai@melkinpaasi:~/otm_viikko3$ git status
On branch master

Initial commit

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)

	new file:   tiedosto.txt
</pre>

Git kertoo nyt, että _tiedosto.txt_ on niiden muutosten joukossa, jotka voidaan _commitoida_

### commit



## Github