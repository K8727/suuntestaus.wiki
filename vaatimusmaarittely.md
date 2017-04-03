# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](#sidosryhm%C3%A4t-stakeholders-ja-profiilikuvaukset-profile-descriptions)
* [Sidosryhmäkuva](#sidosryhm%C3%A4kuva-stakeholder-map)
* [Asiakaspolku](#asiakaspolku-customer-journey)
* [Touchpoint](#touchpoint)
* [Yleinen käyttötapaus](#yleiset-k%C3%A4ytt%C3%B6tapaukset-general-use-cases)
* [Yleiset toiminnalliset vaatimukset](#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset-functional-requirements)
* [Yleiset ei-toiminnalliset vaatimukset](#palveluun-liittyv%C3%A4t-ei-toiminnalliset-vaatimukset-non-functional-requirements)
* [Palvelu MockUp](#palvelu-mockup-prototyyppi)
* [Tärkeimmät ominaisuudet](#t%C3%A4rkeimm%C3%A4t-tunnistetut-ominaisuudet-features)
* [Testitapaukset](#testitapaukset)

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

## Touchpoint

![](https://github.com/K8727/suuntestaus/blob/master/touchpoint.png)

## Yleiset käyttötapaukset (General Use Cases)

* [Opinnäytetyön palautus](käyttötapaus1)
![](https://github.com/K8727/suuntestaus/blob/master/käyttötapaus1.png)

* [Olli Oppilas arvioi itsensä](käyttötapaus2)
![](https://github.com/K8727/suuntestaus/blob/master/käyttötapaus2.png)


## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ001 | Käyttäjä voi lisätä kommentin tiedoston yhteyteen |
| REQ002 | Käyttäjä kirjautuu tunnuksilla Optimaan |
| REQ003 | Käyttäjän pitää tallentaa tietonsa Optimaan |
| REQ004 | Palvelua voi käyttää pelkällä näppäimistöllä |
| REQ005 | Käyttäjä saa linkin suoraan sähköpostiin |
| REQ006 | Käyttäjä pääsee omaan arviointiinsa suoraan ilman mitään kirjautumisia |
| REQ007 | Käyttäjä voi klikata linkkia suoraan sähköpostista |
| REQ008 | Käyttäjä voi muuttaa tarvittaessa sähköpostiosoitteensa mihin viestin haluaa |
| REQ009 | Käyttäjän tiedot ovat palvelussa ja sähköpostiosoite haetaan näkyville automaattisesti |
| REQ010 | Kieli voitava valita suomen, ruotsin ja englannin väliltä | 


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)



### Suorituskyky? (Performance)



| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQS001 | Tallentaminen pitää toimia 50 yhtäaikaisen käyttäjänkin aikana |
| REQS002 | Palvelun toimittava vanhemmallakin raudalla |


### Muut?

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQL001 | Linkin on saavuttava sähköpostiin 12 tunnin sisällä |
| REQL002 | Opinnäytetyö voi olla .docx |
| REQL003 | Opinnäytetyö voi olla .pdf |
| REQL004 | Tallentaminen pitää toimia 50 yhtäaikaisen käyttäjänkin aikana |
| REQL005 | Opinnäytetyö ei voi olla mikään muu tiedosto |


### Tietoturva


| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQT001 | Linkkiä ei voida päätellä tai arvata mistään |
| REQT002 | Palvelu käyttää https-salausta |


### Käytettävyys

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQK001 | Varmistusviestin oltava helppo lukuinen |
| REQK002 | Palvelun oltava selkeä ja yksinkertainen |


## Palvelu MockUp-prototyyppi


* [Palvelun proto](https://ninjamock.com/s/5G9NL)
![](https://github.com/K8727/suuntestaus/blob/master/arviointi.PNG)

## Tärkeimmät tunnistetut ominaisuudet (Features)

* [Ominaisuus Pilveen](ominaisuus1)
* [Ominaisuus Personoitu linkki](ominaisuus2)
* [Ominaisuus Varmistusviesti arvioinnin palautuksesta](ominaisuus3)

## Testitapaukset

* [Testitapaus 1](test1)
* [Testitapaus 2](test2)
* [Testitapaus 3](test3)
* [Testitapaus 4](test4)
* [Testitapaus 5](test5)
