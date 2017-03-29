# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset]()
* [Sidosryhmäkuva]()
* [Asiakaspolku](#Asiakaspolku)
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus

Vaatimusmäärittelyn aiheena on Karo Saharisen ajatus opinnäytetyön ympärillä pyörivän paperisodan vähentäminen ja sen saattaminen tälle vuosituhannelle käyttäen nollia ja ykkösiä. Tarkemmin tässä keskitytään arviointiosioon.

### Palvelukuvaus

Opiskelija Olli on loppusuoralla valmistumista ja hänen opinnäytetyönsä on arviointia vaille valmis. Hän palauttaa opinnäytetyön sen hetkisen version optimaan ja saa palautuksesta varmistuksen emailiin. Optima lähettää työn saapumisesta ilmoituksen arvostelijoille emailiin, joka sisältää latauslinkin opinnäytetyöhön, linkin arviointikriteereihin ja yksilöidyn linkin arviointityökaluun(jokaiselle arvioijalle oma linkki). Arvioijat lukevat opinnäytetyön(koneella tai tulostaen) ja menevät sen jälkeen yksilöidyn linkin kautta arviointityökaluun täyttämään arvioinnin ja palauttamaan sen. Arvioija saa palautuksesta vahvistuksen emailiin. Arvostelujen ollessa valmiita Opiskelija Olli saa siitä tiedon emailiin ja pääsee palautteeseen käsiksi optimasta käsin. (Opiskelija korjaa työtä tarvittaessa ja palauttaa työn uudestaan) 

### Vaatimusmäärittelytyön tilaaja

Tilaaja on Karo Saharinen

### Vaatimusmäärittelyn toimittaja

Toimittajana toimii Jamkin opiskelija Miikka Mutanen

## Asiakastarina

Sed ut perspiciatis unde omnis iste natus error sit voluptatem accusantium doloremque laudantium, 
totam rem aperiam, eaque ipsa quae ab illo inventore veritatis et quasi architecto beatae vitae 
dicta sunt explicabo. Nemo enim ipsam voluptatem quia voluptas sit aspernatur aut odit aut fugit, 
sed quia consequuntur magni dolores eos qui ratione voluptatem sequi nesciunt. Neque porro quisquam est, 
qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

* [Ohjaaja Olivia](Asiakasprofiili-Olivia-Ohjaaja)
* [Opiskelija Olli](Asiakasprofiili-Olli-Opiskelija)
* [Opiskelija Outi](Asiakasprofiili-Outi-Opiskelija)
* [Yritys XYZ](Asiakasprofiili-Yritys-XYZ)
* [Paha Hakkeri](Asiakasprofiili-Paha-Hakkeri)
* [Koulutusvastaava Kalle](Asiakasprofiili-kv)

## Sidosryhmäkuva (Stakeholder map)

![](https://i.imgur.com/NRaOpex.png)

## Asiakaspolku (Customer Journey)

Opiskelija Olli on loppusuoralla valmistumista ja hänen opinnäytetyönsä on arviointia vaille valmis. Hän palauttaa opinnäytetyön sen hetkisen version optimaan ja saa palautuksesta varmistuksen emailiin. Optima lähettää työn saapumisesta ilmoituksen arvostelijoille emailiin, joka sisältää latauslinkin opinnäytetyöhön ja yksilöidyn linkin arviointityökaluun(jokaiselle arvioijalle oma linkki). Arvostelujen ollessa valmiita Opiskelija Olli saa siitä tiedon emailiin ja pääsee palautteeseen käsiksi optimasta käsin. 

![](https://github.com/K8727/suuntestaus/blob/master/asiakaspolku.png)

## Yleiset käyttötapaukset (General Use Cases)

* [Käyttötapaus](käyttötapaus1)
![](https://github.com/K8727/suuntestaus/blob/master/käyttötapaus1.png)

* [Käyttötapaus](käyttötapaus2)
![](https://github.com/K8727/suuntestaus/blob/master/käyttötapaus2.png)


## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

Sed ut perspiciatis unde omnis iste natus error sit voluptatem accusantium doloremque laudantium, 
totam rem aperiam, eaque ipsa quae ab illo inventore veritatis et quasi architecto beatae vitae 
dicta sunt explicabo. Nemo enim ipsam voluptatem quia voluptas sit aspernatur aut odit aut fugit, 
sed quia consequuntur magni dolores eos qui ratione voluptatem sequi nesciunt. Neque porro quisquam est, 
qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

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
| REQ010 | Kielen valinta mahdollista | Mikä osa-alue | Kuka vastaa | 


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

Sed ut perspiciatis unde omnis iste natus error sit voluptatem accusantium doloremque laudantium, 
totam rem aperiam, eaque ipsa quae ab illo inventore veritatis et quasi architecto beatae vitae 
dicta sunt explicabo. Nemo enim ipsam voluptatem quia voluptas sit aspernatur aut odit aut fugit, 
sed quia consequuntur magni dolores eos qui ratione voluptatem sequi nesciunt. Neque porro quisquam est, 
qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

### Suorituskyky? (Performance)

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 

### Luotettavuus?

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 


### Tietoturva?

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 

### Käytettävyys

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 


## Palvelu MockUp-prototyyppi


qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

![](https://openclipart.org/image/800px/svg_to_png/236916/1452485143.png&disposition=attachment)


## Tärkeimmät tunnistetut ominaisuudet (Features)

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?

| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](ominaisuus1) | | |
| [Ominaisuus 2](ominaisuus2) | | |
| [Ominaisuus 3](ominaisuus3) | | |
