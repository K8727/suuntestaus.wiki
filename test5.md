### Testitapaus ID  : TCID0005
  * Testitapauksen suunnittelija: Miikka Mutanen
  * Testitapauksen hyväksyjä: xx
  * Luontipvm : 30.03.2017

### Päivityshistoria

* versio 0.1 - 30.03.2017 - Miikka Mutanen - testitapaus luotu

### Testitapauksen kuvaus

Tallentuuko opinnäytetyö oikeaan paikkaan ja saako käyttäjä oikean latauslinkin sähköpostiinsa.

### Lähde testille

Minkä pohjalta testi on suunniteltu?

* [Ominaisuus Pilveen](https://github.com/K8727/suuntestaus/wiki/ominaisuus1)

### Alkutilanne (Pre-state): 

* Tallennustilaa opinnäytetöitä varten
* Palvelu osaa lähettää latauslinkin käyttäjälle

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Opiskelija kirjautuu Optimaan
 2. Opiskelija palauttaa opinnäytetyön Optimaan
 3. Opiskelija saa varmistuksen ja latauslinkin sähköpostiinsa
 4. Ladataan opinnäytetyö 
 

### Testin lopputilanne (End-State)

Ladattu opinnäytetyö avattu koneelle.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Opinnäytetyö saatiin ladattua
* FAIL: Opinnäytetyötä ei löytynyt