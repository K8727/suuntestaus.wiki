### Testitapaus ID  : TCID0004
  * Testitapauksen suunnittelija: Miikka Mutanen
  * Testitapauksen hyväksyjä: xx
  * Luontipvm : 30.03.2017

### Päivityshistoria

* versio 0.1 - 30.03.2017 - Miikka Mutanen - testitapaus luotu

### Testitapauksen kuvaus

Testataan palvelun helppokäyttöisyyttä. Mitataan paljonko aikaa menee arvioinnin palauttamiseen ilman ohjeita.

### Lähde testille

Minkä pohjalta testi on suunniteltu?

* REQK002

### Alkutilanne (Pre-state): 

* Mitä pitää olla valmiina ennen testin suorittamista?

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Mennään palvelun sivuille
 2. Valitaan kieli 
 3. Mennään arvostelusivulle
 4. Täytetään arvionti
 5. Palautetaan arviointi
 
 
### Huomioitava testin aikana

* Otetaan aikaa paljonko suoritus kestää

### Testin lopputilanne (End-State)

Arviointi palautettu

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Kesto alle 30 minuuttia
* FAIL: Kesto yli 30 minuuttia