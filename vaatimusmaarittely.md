# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset]()
* [Sidosryhmäkuva]()
* [Asiakaspolku](#asiakaspolku)
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Testaus ja laadunvarmistus]()

## Johdatus

Vaatimusmäärittelyn aiheena on Karo Saharisen ajatus opinnäytetyön ympärillä pyörivän paperisodan vähentäminen ja sen saattaminen tälle vuosituhannelle käyttäen nollia ja ykkösiä. Tarkemmin tässä keskitytään arviointiosioon.

### Palvelukuvaus

Jamkin opinnäytetyön arvostelun siirtäminen sähköiseen muotoon ja internettiin.

### Vaatimusmäärittelytyön tilaaja

Tilaaja on Karo Saharinen

### Vaatimusmäärittelyn toimittaja

Toimittajana toimii Jamkin opiskelija Miikka Mutanen

## Asiakastarina

Oppilas Olli on loppusuoralla valmistumista ja hänen opinnäytetyönsä on arviointia vaille valmis. Hän palauttaa opinnäytetyön sen hetkisen version optimaan ja saa palautuksesta varmistuksen emailiin. Optima lähettää työn saapumisesta ilmoituksen arvostelijoille emailiin, joka sisältää latauslinkin opinnäytetyöhön, linkin arviointikriteereihin ja yksilöidyn linkin arviointityökaluun(jokaiselle arvioijalle oma linkki). Arvioijat lukevat opinnäytetyön(koneella tai tulostaen) ja menevät sen jälkeen yksilöidyn linkin kautta arviointityökaluun täyttämään arvioinnin ja palauttamaan sen. Arvioija saa palautuksesta vahvistuksen emailiin. Arvostelujen ollessa valmiita Oppilas Olli saa siitä tiedon emailiin ja pääsee palautteeseen käsiksi optimasta käsin. (Opiskelija korjaa työtä tarvittaessa ja palauttaa työn uudestaan). Lopulta arvioijien kokouksen jälkeen ja arvosanan kirjauduttua Asioon Olli pääsee ansaitulle palkinto oluelle.

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

* [Ohjaaja Olivia](Asiakasprofiili-Olivia-Ohjaaja)
* [Oppilas Olli](Asiakasprofiili-Olli-Opiskelija)
* [Opiskelija Outi](Asiakasprofiili-Outi-Opiskelija)
* [Yritys XYZ](Asiakasprofiili-Yritys-XYZ)
* [Paha Hakkeri](Asiakasprofiili-Paha-Hakkeri)
* [Koulutusvastaava Kalle](Asiakasprofiili-kv)

## Sidosryhmäkuva (Stakeholder map)

![](https://i.imgur.com/NRaOpex.png)

## Asiakaspolku (Customer Journey)

Oppilas Olli on loppusuoralla valmistumista ja hänen opinnäytetyönsä on arviointia vaille valmis. Hän palauttaa opinnäytetyön sen hetkisen version optimaan ja saa palautuksesta varmistuksen emailiin. Optima lähettää työn saapumisesta ilmoituksen arvostelijoille emailiin, joka sisältää latauslinkin opinnäytetyöhön ja yksilöidyn linkin arviointityökaluun(jokaiselle arvioijalle oma linkki). Arvostelujen ollessa valmiita Oppilas Olli saa siitä tiedon emailiin ja pääsee palautteeseen käsiksi optimasta käsin. 

![](https://github.com/K8727/suuntestaus/blob/master/asiakaspolku.png)

## Yleiset käyttötapaukset (General Use Cases)

* [OPINNÄYTETYÖN PALAUTUS](käyttötapaus1)
![](https://github.com/K8727/suuntestaus/blob/master/käyttötapaus1.png)

* [Olli Oppilas arvioi itsensä](käyttötapaus2)
![](https://github.com/K8727/suuntestaus/blob/master/käyttötapaus2.png)


## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Käyttäjä voi lisätä kommentin tiedoston yhteyteen | Mikä osa-alue | Kuka vastaa | 
| REQ002 | Käyttäjä kirjautuu tunnuksilla Optimaan | Mikä osa-alue | Kuka vastaa | 
| REQ003 | Käyttäjän pitää tallentaa tietonsa Optimaan | Mikä osa-alue | Kuka vastaa | 
| REQ004 | Palvelua voi käyttää pelkällä näppäimistöllä | Mikä osa-alue | Kuka vastaa | 
| REQ005 | Käyttäjä saa linkin suoraan sähköpostiin | Mikä osa-alue | Kuka vastaa | 
| REQ006 | Käyttäjä pääsee omaan arviointiinsa suoraan ilman mitään kirjautumisia | Mikä osa-alue | Kuka vastaa | 
| REQ007 | Käyttäjä voi klikata linkkia suoraan sähköpostista | Mikä osa-alue | Kuka vastaa | 
| REQ008 | Käyttäjä voi muuttaa tarvittaessa sähköpostiosoitteensa mihin viestin haluaa | Mikä osa-alue | Kuka vastaa | 
| REQ009 | Käyttäjän tiedot ovat palvelussa ja sähköpostiosoite haetaan näkyville automaattisesti | Mikä osa-alue | Kuka vastaa | 
| REQ010 | Kieli voitava valita suomen, ruotsin ja englannin väliltä | Mikä osa-alue | Kuka vastaa | 


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)



### Suorituskyky? (Performance)



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQS001 | Tallentaminen pitää toimia 50 yhtäaikaisen käyttäjänkin aikana | Suorituskyky | Kuka vastaa | 
| REQS002 | Palvelun toimittava vanhemmallakin raudalla | Suorituskyky | Kuka vastaa | 


### Muut?

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQL001 | Linkin on saavuttava sähköpostiin 12 tunnin sisällä | Luotettavuus | Kuka vastaa | 
| REQL002 | Opinnäytetyö voi olla .docx | Luotettavuus | Kuka vastaa | 
| REQL003 | Opinnäytetyö voi olla .pdf | Luotettavuus | Kuka vastaa | 
| REQL004 | Tallentaminen pitää toimia 50 yhtäaikaisen käyttäjänkin aikana | Luotettavuus | Kuka vastaa | 
| REQL005 | Opinnäytetyö ei voi olla mikään muu tiedosto | Luotettavuus | Kuka vastaa | 


### Tietoturva?


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQT001 | Linkkiä ei voida päätellä tai arvata mistään | Tietoturva | Kuka vastaa | 
| REQT002 | Palvelu käyttää https-salausta | Tietoturva | Kuka vastaa | 


### Käytettävyys

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQK001 | Varmistusviestin oltava helppo lukuinen | Käytettävyys | Kuka vastaa | 
| REQK002 | Fontin on oltava comic sans | Käytettävyys | Kuka vastaa | 



## Palvelu MockUp-prototyyppi


TODO:piirtele

![](https://openclipart.org/image/800px/svg_to_png/236916/1452485143.png&disposition=attachment)


## Tärkeimmät tunnistetut ominaisuudet (Features)

| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](ominaisuus1) | | |
| [Ominaisuus 2](ominaisuus2) | | |
| [Ominaisuus 3](ominaisuus3) | | |

## Testitapaukset

* [Testitapaus 1](test1)
* [Testitapaus 2](test2)
* [Testitapaus 3](test3)
* [Testitapaus 4](test4)
* [Testitapaus 5](test5)
