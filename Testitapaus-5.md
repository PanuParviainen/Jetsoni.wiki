### Testitapaus 5  : TCID1234 PetCapsule (GPS-paikannus)

  * Testitapauksen suunnittelija: Lasse Kivikäs
  * Testitapauksen hyväksyjä: Tarhytti
  * Luontipvm : 23.3.2016

### Päivityshistoria

* versio 0.1 - 24.3.2016 - Lasse Kivikäs K2557 - testitapaus luotu

### Testin kuvaus

GPS-paikannuksen pitää pystyä määrittämään eläimen sijainti 10 metrin tarkkuudella.
GPS-yhteyden pitää muodostua paikantimeen 15 sekunnin kuluessa.
Voiko ylläpito seurata asiakkaiden GPS-paikannusta?

### Testin tavoite

Tavoitteena on selvittää, toimiiko GPS-paikannus tarpeeksi nopeasti. 
Tavoitteena on myös selvittää GPS-paikannuksen tarkkuus.
Mittaus tehdään käyttäjärajapinnasta.

### Linkit

  * Vaatimus: [REQID12072]() Asiakkaan GPS-yhteyden pitää muodostua 15 sekunnin kuluessa.   
  * Käyttötapaus: [UC12345]()
  * Ominaisuus: [XXXXX]()

### Alkutilanne (Pre-state): 

GPS-paikannin kiinnitetty eläimen kaulapantaan, Tunnukset petCapsuleen luotu, PetCapsule-ohjelma avattu puhelimesta

### Testiaskeleet (Test Steps)

Toista seuraavat testiaskeleet n. 100 metrin, n. 500 metrin ja n. 1000 metrin etäisyyksillä.
 1. Viedään eläin ulos jonkin matkan päähän puhelimesta jolla PetCapsule-sovellusta ohjataan 
 2. Kytketään puhelimen PetCapsule-sovelluksesta GPS-paikannus päälle
 3. Paikannetaan eläin
 4. Mennään eläimen luokse
 5. Kytketään GPS-paikannus pois päältä

### Huomioitava testin aikana

- Varmistetaan ettei GPS-yhteys katkea paikannuksen aikana
- Varmistetaan ohjelman pysyminen auki vaikka puhelimet näyttö suljetaan
- Varmistetaan äänimerkin kuuluvuus kun lähestytään 50 metrin päähän paikannettavasta kohteesta.

### Testin lopputilanne (End-State)

 - Jokainen paikannus onnistui

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Kirjaantumiseen kului aikaa =< 3 sekuntia
FAIL Kirjaantumiseen kului aikaa  > 3 sekuntia
