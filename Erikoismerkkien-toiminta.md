## Testitapaus 2.1  : TCID1267 PetCapsule/ Erikoismerkkien toiminta salasanassa

  * Testitapauksen suunnittelija: Petteri Virtanen
  * Testitapauksen hyväksyjä: Tarhytti
  * Luontipvm : 29.4.2016

### Päivityshistoria

* versio 0.1 - 29.4.2016 - Petteri Virtanen K2267 - testitapaus luotu

### Testin kuvaus

Testataan loppukäyttäjällä erikoismerkkien toimivuus käyttäjän salasanassa. Testaus tapahtuu tunnusten luonti vaiheessa. Salasanakentään kirjoitetaan vain erikoismerkkejä. Testitapaukseen ei tarvitse syöttää muuta kuin salasanakenttään erikoismerkkejä. Käyttäjätunnus on - (viiva, on asetettu automaattiseksi nimeksi), jotta voidaan poistaa tarvittaessa luodut tunnukset. Kentän maksimi merkkimäärä on 25 kappaletta.
  
### Testin tavoite

Tavoitteena tässä testitapauksessa on onnistua käyttämään kaikkia erikoismerkkejä salasanassa.           

### Linkit

  * Vaatimus: Erikoismerkkien toimivuus salasanassa 
  * Ominaisuus: Erikoismerkkien käyttö salasanassa 

### Alkutilanne (Pre-state): 

Salasanakenttä on tyhjä ja siihen voidaan syöttää tekstiä. Palvelu on pystyssä. Käyttäjätunnus on - (viiva)

### Testin askeleet

Tee seuraavat toimenpiteet suortittaessa testiässä
 1. Varmista, että salasanakenttä on tyhjä.
 2. Kirjoita kenttään erikoismerkit (maksimissaan 25 kappaletta kerralla)
 3. Toista erikoismerkkien syöttämistä kunnes kaikki on käyty läpi.

### Huomioitava testin aikana

 * *Huomioi:* Kun erikoismerkit on hyväksytty huomaa ilmoitus "Salasanan luonti onnistui!"
 * *Huomioi:* Kirjaa ylös epäonnistuneet erikoismerkit.

### Testin lopputilanne (End-State)

Kaikki erikoismerkit toimivat salasanaa luodessa.

### Testin "tuomio"/tulos (Pass/Fail Criteria):


PASS-- Erikoismerkit menevät läpi salasanan luomisessa.

___________________________________________________________________________

FAIL-- Erikoismerkkiä ei hyväksytä