## Testitapaus 2.1  : TCID1267 PetCapsule/ Haitallisen käyttäjän uloskirjaaminen

  * Testitapauksen suunnittelija: Petteri Virtanen
  * Testitapauksen hyväksyjä: Tarhytti
  * Luontipvm : 28.4.2016

### Päivityshistoria

* versio 0.11 - 29.4.2016 - Petteri Virtanen K2267 - testitapaus luotu

### Testin kuvaus

Haitallinen käyttäjä halutaan uloskirjata palvelusta.

### Testin tavoite

Tavoite on saada onnistunut sisäänkirjautuminen palveluun. Oletuksena käyttäjä kirjoittaa tunnuksensa ja salasanansa oikein.

### Linkit

  * Vaatimus: Asiakkaan kirjautuminen tehdään sähköpostia käyttäen, loppukäyttäjän ei tarvitse miettiä käyttäjätunnustaan   
  * Ominaisuus: Kirjautuminen sähköpostilla. Loppukäyttäjän ei tarvitse miettiä käyttäjätunnustaan.

### Alkutilanne (Pre-state): 

Palvelu on pystyssä ja ei ole ruuhkautunut. Tunnukset on luotu ja ovat käytettävissä.

### Testin askeleet

Tee seuraavat toimenpiteet suortittaessa testiässä
 1. Kirjaa sähköpostikäyttäjätunnus tyhjään tunnus palkkiin
 2. Kirjaa salasnan tyjään salasana palkkiin
 3. Tarkista kirjautumisen onnistuminen
 4. Toista vähintään 10 kertaa

### Huomioitava testin aikana

 * *Huomioi:* Tarkkaile testin ohessa mahdollisia tietoturva-aukkoja ja kirjaa ne ylös.
 * *Huomioi:* Sisäänkirjautuessa ilmoitus onnistuneesta kirjautuminen.

### Testin lopputilanne (End-State)

Kaikki sisäänkirjautumis testaamiset onnistuvat annetuilla tunnuksilla.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Sisäänkirjautuminen onnistui jokaisella kymmenellä kerralla

PASS Sissänkirjautumisessa ei havaittu tietoturva-aukkoja.

___________________________________________________________________________
FAIL Sisäänkirjautuminen epäonnistui =< 1 kerralla

FAIL Tietoturva-aukko havaittu