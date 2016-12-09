## 3

Luokkakaavio:

![](http://yuml.me/1c8ed397)

## 4

Sekvenssikaavio: 

![](http://www.websequencediagrams.com/cgi-bin/cdraw?lz=TWFpbi0-KlBhbGthbnNhc2tlbnRhOiBuZXcKABUGKwALEGxpc2FhVHlvbnRla2lqYSgxLCJBcnRvIiwgLi4uICwxMCkKAEAOLT4tKmFydG8AUQUAGxQAUxYAYgZ1bm5pdCgxLCA1KSAARxErAFEGAB4MNSkgCmFydG8tPi0AbgZhZGQoNQCBAhEtPi1NYWluOiB0cnVlAIFSGHQAgVwJdCgiY3N2IgCBSBIAgVIGZ2V0VHVubnVzAAYaTmltaQAkGk9zb2l0ZQBBHXRpcGFsa2thAIExGWNzdi1tZXJra2lqb25vbGlzdGEAgysYbWFrc3VoaXN0b3JpYQCBRBcAghgKeWhqw6QgADAhYQCEPwV0AIMMGWFza2UAHAcAgxsGAIQOBnR5aGplbm5hAD4GbWF0dG9tABsILT4tAIUJEHAAYAUAg3kSAIJCJ1RpbACCdxAgLT4gAIVvEHN1b3JpdGFUaWxpc2lpcnRvKCdhcnRvJywuLi4Ag2obAEg0LQBsEWFkZChjc3YAhgAYAIMQLgCEAhQK&s=default)

Kaavioon on nyt merkattu myös joitain Palkanlaskennan ja Henkilön sisäisiin ArrayListeihin kohdistuvia operaatioita.

## 5

Sekä <code>Henkilo</code> että <code>Palkanlaskenta</code> rikkovat _single responsibility_ -periaatetta.

Henkilön vastuulla on nyt ainakin 2 asiaa:
* tuntea henkilöön liittyvät 'perustiedot' kuten nimi ja osoite
* laskea palkka ja pitää kirjaa henkilön tekemistä työtunneista joista ei ole maksettu palkkaa

Palkanlaskennalla on vastuita vieläkin enemmän
* kirjata työtunteja henkilöille ja pyytää työntekijöitä laskemaan palkkansa 
* muotoilla metodien <code>tyontekijat</code> ja <code>maksuhistoria</code> palauttamat tulokset CSV-muototoon 
* suorittaa palkanmaksu verkkorajapinnan avulla (luokalta <code>MaksupalveluRajapinta</code> peritty toiminnallisuus)

_Favor composition over inheritance_ rikkoutuu myös ikävästi, sillä Palkanlaskenta _perii_ Maksupalvelurajapinnan saadakseen sillä olevan tilisiirron tekemiseen liittyvän toiminnallisuuden. Tämä ei todellakaan ole järkevää perinnän hyödyntämistä!

Perintä aiheuttaa myös ikävän ja täysin tarpeettoman konkreettisen riippuvuuden Palkanlaskennan ja Maksupalvelurajapinnan välille.

Koodihajuista mainittakoon ainakin seuraavat:
* [Primitive obsession](https://sourcemaking.com/refactoring/smells/primitive-obsession) henkilön osoite on talletettu merkkijonoksi, myös rahamäärän  tallettaminen int-arvona on huono tapa. Edelliset olisi parempi hoitaa omana luokkanaan.
* [Long method](https://sourcemaking.com/refactoring/smells/long-method) ainakin muutama Palkanlaskennan metodeista on aivan liian pitkä
* [Duplicate code](https://sourcemaking.com/refactoring/smells/duplicate-code) tuloksen muotoilu CSV:nä tapahtuu lähes samalla tavalla kahdessa eri palkanlaskennan metodissa 
* [Divergent change](https://sourcemaking.com/refactoring/smells/divergent-change) tuloksen muotoilu CSV:nä edellyttäisi muutoksia moneen paikkaan luokan Palkanlaskenta koodia, vastaavasti metodin _uusiTuntipalkka_ toteuttaminen vaatisi muutoksia moneen kohtaan Henkilo luokkaa