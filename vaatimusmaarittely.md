# Vaatimusmäärittely


## Sisällysluettelo


* [Sidosryhmät]()
* [Sidosryhmäkuva]()
* [Asiakaspolku]()
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

### Johdatus

JAMkin kyberturvallisuuden koulutusvastaava, Karo Saharinen ilmaisi tarpeen sähköiselle järjestelmälle päättötyön tekemisen ja seuraamisen helpottamiseksi.

### Palvelukuvaus

Aasiakas (Karo Saharinen) haluaisi palvelun, joka automatisoisi päättötyön prosessointia ja näin helpottaisi kaikkien osapuolten elämää. Palvelun tulisi toimia siten, että alla olevat kohdat voitaisiin toteuttaa sähköisesti, jotta kaikki tarpeellinen löytyisi yhden palvelun kautta ja ylimääräiseltä vaivalta säästyttäisiin.

1. Opiskelija tekee kirjallisen ehdotuksen opinnäytetyön aiheeksi ja toteuttamisaikatauluksi urasuunnitelman pohjalta ja  esittelee sen
2. Opinnäytetyöstä vastaava hyväksyy ehdotuksen
3. Koulutuspäällikkö nimeää opinnäytetyön ohjaajan tai ohjaajat tai lausunnonantajan
4. Opiskelija ja opinnäytetyön ohjaaja(t) laativat tarvittaessa kirjalliset sopimukset toimeksiantajan kanssa
5. Opiskelija laatii opinnäytetyösuunnitelman ja esittelee sen
6. Ohjaaja(t) hyväksyy opinnäytetyösuunnitelman
7. Opiskelija ja ohjaaja(t) sopivat ohjauksesta ja tarkentavat opinnäytetyönprosessin toteutuksen
8. Opiskelija työstää opinnäytetyötä eteenpäin
9. a) Ohjaaja ohjaa opinnäytetyön tekemistä
   b) Kielikeskus tukee tarvittaessa opinnäytetyön kirjoitusprosessissa kielenohjauksella
10. Opiskelija raportoi opinnäytetyön JAMKin ohjeiden mukaisesti
11. Opiskelija esittää opinnäytetyön seminaarissa tai vastaavassa tilaisuudessa
12. Kielikeskus tarkistaa opinnäytetyön kieliasun tarvittaessa
13. Opiskelija jättää opinnäytetyön arvioitavaksi
14. Opiskelija tekee kypsyystestin
15. Opinnäytetyönohjaaja(t) Arvioi kypsyysnäytteen ja opinnäytetyön, laativat opinnäytetyöstä yhteisen lausunnon ja            antavat arvosanaehdotuksen
16. Kielikeskus arvioi kypsyysnäytteen
17. Opinnäytetyöryhmä antaa arvonsanan
18. Toimittaa opinnäytetyön kirjastoon julkaistavaksi

Näin ollen palvelussa tulisi olla mahdollista:
-Tallentaa kaikkien prosessissa olevien tiedot.
-Mahdollisuus antaa kommentti opinnäytetyön versiosta.
-Ilmoittaa tehdyistä muutoksista mukana oleville osapuolille.
-Laskea pisteet.






### Vaatimusmäärittelytyön tilaaja

Saharinen Karo, JAMK

### Vaatimusmäärittelyn toimittaja

Me, myself and I




## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)
Opinnäytetyö palvelua käyttäisivät:

* Opinnäytetyöntekijä:
[Opiskelija opinnäytetyön tekijä1](https://github.com/K9924/GutHib-reeni/wiki/Profiili:-Opiskelija-Emppu),
[Opiskelija opinnäytetyön tekijä2](https://github.com/K9924/GutHib-reeni/wiki/Profiili:-Opiskelija-Joose)

* Vertaisarvioitsija:
[Opiskelija vertaisarvioitsia1](https://github.com/K9924/GutHib-reeni/wiki/Profiili:-Vertaisarvioitsija-Jouni),
[Opiskelija vertaisarvioitsia2](https://github.com/K9924/GutHib-reeni/wiki/Profiili:-Vertaisarvioitsija-Petra)

* Ohjaaja:
[Opettaja ohjaaja](https://github.com/K9924/GutHib-reeni/wiki/Profiili:-Ohjaaja-Oksala)

* Toimeksiantaja:
[Toimeksiantaja](https://github.com/K9924/GutHib-reeni/wiki/Profiili:-Toimeksiantaja-Tommi)

* Koulutusvastaava:
[Koulutusvastaava](https://github.com/K9924/GutHib-reeni/wiki/Profiili:-Koulutusvastaava-Mustrum)

* Ulkopuolinen taho:
[Villikortti](https://github.com/K9924/GutHib-reeni/wiki/Profiili:-Villikortti,-Pasi-Ahamies)

## Sidosryhmäkuva (Stakeholder map)


![](http://i.imgur.com/Aq9fB9J.png)

## Asiakaspolku (Customer Journey)

[Asiakaspolut ja tarinat](https://github.com/K9924/GutHib-reeni/wiki/Asiakastarinat)






## Yleiset käyttötapaukset (General Use Cases)
[Käyttötapaus: Tommi](https://github.com/K9924/GutHib-reeni/wiki/K%C3%A4ytt%C3%B6tapaus-1)
![](https://www.lucidchart.com/publicSegments/view/c9453156-2d6a-4bd8-b916-c0a58b864a50/image.png)

[Käyttötapaus: Joose](https://github.com/K9924/GutHib-reeni/wiki/K%C3%A4ytt%C3%B6tapaus-2)
![](https://www.lucidchart.com/publicSegments/view/c9453156-2d6a-4bd8-b916-c0a58b864a50/image.png)


## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| GENREQ001 | Palvelussa tulee olla mahdollista kommentointi. | Mikä osa-alue | Kuka vastaa | 
| GENREQ002 | Palvelun tulee lähettää viestiä kun muutoksia on tehty | Mikä osa-alue | Kuka vastaa | 
| GENREQ003 | Palvelun tulee olla turvallinen | Mikä osa-alue | Kuka vastaa | 
| GENREQ004 | Palvelun tulee katkaista yhteys mikäli sitä ei käytetä 10 minuutiin | Mikä osa-alue | Kuka vastaa | 
| GENREQ005 | Palvelussa tulee olla nähtävissä kaikkien kommentit | Mikä osa-alue | Kuka vastaa | 
| GENREQ006 | Palvelussa tulee olla kivat värit | ulkoasu | JOku joka ei päässy taidekouluun |
| GENREQ007 | Palveluun ei tule ylimääräisten päästä kirjautumaan  | Mikä osa-alue | Kuka vastaa |
| GENREQ008 | Palvelu ilomittaa käyttäjälle onnistuneista muutoksista | Mikä osa-alue | Kuka vastaa |
| GENREQ009 | Palvelu ilmoittaa virheistä käyttäjälle | Mikä osa-alue | Kuka vastaa |
| GENREQ010 | Palvelun tulee olla prosessin sujuvin osa-alue | Mikä osa-alue | Kuka vastaa |

## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| GENREZ001 | Palvelun tulee toimia yleisimmillä selaimilla. | Mikä osa-alue | Kuka vastaa | 
| GENREZ002 | Palvelun tulee olla käytettävissä mobiililaiteilla | Mikä osa-alue | Kuka vastaa | 
| GENREZ003 | Palvelun tulee toimia kaikkien käyttäjien ollessa kirjautuneena | Mikä osa-alue | Kuka vastaa | 
| GENREZ004 | PAlvelun yhteyden tulee olla salattu | Mikä osa-alue | Kuka vastaa | 
| GENREZ005 | Palvelun tulee tuoksua kukkasilta | Mikä osa-alue | Kuka vastaa |

### Suorituskyky (Performance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ01x | Sivustolle kirjautuminen saa kesää max. 3 sekunttia | Suorituskyky | Kuka vastaa | 
| REQ02x | Sivuston tulee huomioida värisokeudesta kärsivät | Käytettävyys | Kuka vastaa | 
 


### Tietoturva?


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ01x | Palveluun pitää tunnistautua nettipankin kautta | Tietoturva | Kuka vastaa | 
| REQ02x | Yhteyden pitää olla salattu | Tietoturva | Kuka vastaa | 
| REQ03x | Vain prosessiin kuuluvat voivat tarkastella työtä | Tietoturva | Kuka vastaa | 


## Palvelu MockUp-prototyyppi

Linkistä pääset katsomaan MocUp-prototyyppiä palvelusta.

[Linkki](https://ninjamock.com/s/F5LKL)


## Tärkeimmät tunnistetut ominaisuudet (Features)


| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| Kielen vaihto |korkea| |
| uuden version lataus viesti |korkea| |
| Tulostaminen |matala| |


# Testauksen vaatimukset (Testing requirements)

### Testi 1 - kirjautuminen

| Testi| Odotettu tulos |
|:-:|:-:|
| Käyttäjä varmentaa itsensä palveluun | Käyttäjä ohjautuu varmentamaan henkilöllisyytensä pankki -palvelun kautta |
| Käyttäjä kirjoittaa tunnuksen ja salasana ja painaa "Kirjaudu" | Käyttäjä ohjautuu etusivulle |  
| Käyttäjä vaihtaa kielen | Kieli vaihtuu valittuun kieleen | 
| Käyttäjä kirjoittaa väärän salasanan tai tunnuksen | sivustolle ilmestyy kehoitus tarkistaa salasana/käyttäjätunnus | 
| Käyttäjä yrittää tunnistautua sivustolle ennen tunnistautumista | Sivusto kehottaa tunnistautumaan ja luomaan tunnukset | 

### Testi 2 - Tiedoston lataaminen palveluun

| Testi| Odotettu tulos |
|:-:|:-:|
| Käyttäjä lataa väärän muotoisen tiedosto tyypin palveluun | Sivusto ilmoittaa virheestä ja kertoo sallitut tiedosto muodot. |
| Käyttäjä lataa liian ison tiedoston palveluun| Sivusto ilmoittaa virheestä ja kertoo tiedoston suurimman sallitun koon. |  
| Käyttäjä lataa oikean muotoisen ja kokoisen tiedoston palveluun | Sivusto ilmoittaa onnistuneesta tiedoston tallentamisesta | 


### Testi 3 - ilmoitus uudesta versiosta

| Testi| Odotettu tulos |
|:-:|:-:|
| Käyttäjä on ladannut onnistuneesti uuden version palveluun | palvelu kysyy kenelle lähetetään viesti uudesta versiosta. |
| Käyttäjä valitsee "kaikki" | Palvelu lähettää viestin kaikille. |  
| Käyttäjä valitsee vain tietyt vastaanottajat | Palvelu lähettää viestin vain valituille. | 


### Testi 4 - kommentointi

| Testi| Odotettu tulos |
|:-:|:-:|
| Käyttäjä kommentoi tekstiä | Palvelu tallettaa kommentit tekstiin oikealle kohdalle ja oikean käyttäjän nimissä |

### Testi 5 - itsearviointi

| Testi| Odotettu tulos |
|:-:|:-:|
| Käyttäjä painaa "Itsearviointi" -painiketta ennen kuin ohjaaja on asettanut työn arvioitavaksi | Nappi ei ole toiminnassa |
| Käyttäjä painaa "itsearviointi" -painiketta kun ohjaaja on asettanut työn arvioitavaksi | Käyttäjä ohjautuu itsearviointi -lomakkeeseen |  
| Käyttäjä painaa "Tallenna" | Arviointi tallentuu järjestelmään | 
| Käyttäjä painaa "peruuta" | Arviointia ei tallenneta |  




