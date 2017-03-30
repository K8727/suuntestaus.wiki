### Testitapaus ID  : TCID0001
  * Testitapauksen suunnittelija: Miikka Mutanen
  * Testitapauksen hyväksyjä: xx
  * Luontipvm : 30.03.2017

### Päivityshistoria

* versio 0.1 - 30.03.2017 - Miikka Mutanen - testitapaus luotu

### Testitapauksen kuvaus

Pääseekö käyttäjä omaan arviointiinsa suoraan ilman mitään kirjautumisia

### Lähde testille

* REQ006
* Ominaisuus [Personoitu linkki](ominaisuus1)

### Alkutilanne (Pre-state): 

* Palvelun runko, esitietojen lataus arvostelijoista, personoidun sähköpostin lähetys

### Testiaskeleet (Test Steps)


 1. Arvioija saa sähköpostiviestin palvelulta, jossa linkki palveluun
 2. Arvioija painaa personoitua linkkiä sähköpostiviestistä
 3. Arvioija saapuu palvelun etusivulle, jossa arvioijan tietoja

### Testin lopputilanne (End-State)

Arvioija on saapunu palvelun etusivulle. Pitemmälle ei ole tarvetta päästä.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Arvioija näkee omia tietojaan palvelun etusivulla
* FAIL: Jos kaikki askeleet eivät mene läpi