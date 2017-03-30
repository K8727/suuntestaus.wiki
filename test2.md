### Testitapaus ID  : TCID0002
  * Testitapauksen suunnittelija: Miikka Mutanen
  * Testitapauksen hyväksyjä: xx
  * Luontipvm : 30.03.2017

### Päivityshistoria

* versio 0.1 - 30.03.2017 - Miikka Mutanen - testitapaus luotu

### Testitapauksen kuvaus

Testataan voiko palvelua käyttää suomeksi, ruotsiksi ja englanniksi.

### Lähde testille


* REQ010

### Alkutilanne (Pre-state): 

* Palvelun tekstit käännetty suomeksi, ruotsiksi ja englanniksi
* Palvelua voi käyttää, ei tarvitse toimia täydellisesti vielä

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Mennään palveluun
 2. Valitaan etusivulta kieli
 3. Kaikki tekstit pitäisi olla valitulla kielellä
 4. Mennään eteenpäin palvelussa
 5. Kaikki tekstit pitäisi olla valitulla kielellä
 6. Palataan etusivulle 
 7. Valitaan toinen kieli
 8. testiä jatketaan kunnes kaikki kielet on käyty läpi
 
### Huomioitava testin aikana

* Kielen pitäisi muuttua heti kun valikosta valitaan eri kieli

### Testin lopputilanne (End-State)

Kun ollaan käyty kaikki kielet läpi voidaan testi lopettaa

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Palvelu toimii jokaisella valitusta kielistä
* FAIL: Kaikki teksti ei näy valitulla kielellä