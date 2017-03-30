### Testitapaus ID  : TCID0003
  * Testitapauksen suunnittelija: Miikka Mutanen
  * Testitapauksen hyväksyjä: xx
  * Luontipvm : 30.03.2017

### Päivityshistoria

* versio 0.1 - 30.03.2017 - Miikka Mutanen - testitapaus luotu

### Testitapauksen kuvaus

Voidaanko palvelua käyttää pelkällä näppäimistöllä ilman hiiren apua.

### Lähde testille


* REQ004

### Alkutilanne (Pre-state): 

* Palvelu melkein valmis
* Arvioinnin palautus mahdollinen

### Testiaskeleet (Test Steps)



 1. Mennään palvelun etusivulle
 2. Revitään hiiri irti koneesta 
 3. Valitaan kieli
 4. Mennään itse arviointi sivulle 
 5. Täytetään arviointi 
 6. Palautetaan arviointi
 7. Tässä vaiheessa hiiri voidaan kiinnittää takaisin
 8. Tarkastetaan saatiinko varmistusviesti sähköpostiin
 
### Testin lopputilanne (End-State)

Arviointi on palautettu ja varmistusviesti on näkyvissä sähköpostissa

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: täytetty ja palautettu arviointi ilman hiiren apua 
* FAIL: Ei päästä loppuun asti