### Testitapaus 1  : TCID1234 PetCapsule

  * Testitapauksen suunnittelija: NarsuMan
  * Testitapauksen hyväksyjä: Tarhytti
  * Luontipvm : 23.3.2016

### Päivityshistoria

* versio 0.1 - 23.3.2016 - Petteri Virtanen K2267 - testitapaus luotu

### Testin kuvaus

Sisään kirjautumisen sekä ulos kirjautumisen tulee olla alle 4 sekunttia.
Voidaanko kirjata loppukäyttäjä ulos ylläpidon tunnuksilla?
esim: Tarkista että kirjautumiseen kuluva aika ei ylitä 3 sekunnin rajaa alle palvelun ollessa kuormitettu alle 80 % 

### Testin tavoite

Tavoite selvittää, että voiko asiakas luoda ongelmatilanteen kirjautumistilanteessa tai uloskirjautumistilanteessa.
Tapaukseen vaikuttavien ulkoisten tekijöiden merkitys, kuten ruuhka.

### Linkit

  * Vaatimus: [REQIDXXX]() Asiakkaan kirjautuminen palveluun saa kestää normaalisti korkeintaan (4) sekuntia, sekä uloskirjautuminen   
  * Käyttötapaus: [](https://github.com/PanuParviainen/Jetsoni/wiki/K%C3%A4ytt%C3%B6tapaus-Tunnukset)
  * Ominaisuus: [XXXXX]()

### Alkutilanne (Pre-state): 

esim: Palvelu saavutettavissa, Kuormitusgeneraattori asennettu, kirjautumistunnus luotu, ajanmittaus mahdollista

### Testiaskeleet (Test Steps)

esim
Toista seuraavat testiaskeleet palvelun kuormitusasteilla 30%, 50% ja 80%
 1. Aseta palvelun kuormitus
 2. Mittaa kirjaantumiseen kuluva aika
 3. Kirjaudu ulos palvelusta

### Huomioitava testin aikana

esim
 * *Huomioi:* esim. Kirjautumisen aikana näyttö ei välky
 * *Huomioi:* esim. Lokalisaatio ja kellon aika ovat samat kuin käyttäjän aiemin valitsemat.
 * *Huomioi:* esim. Tervetuloviesti ilmestyy välittömästi (alle 1s)

### Testin lopputilanne (End-State)

esim.
 - Jokainen kirjaantuminen onnistui

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Kirjaantumiseen kului aikaa =< 3 sekuntia
FAIL Kirjaantumiseen kului aikaa  > 3 sekuntia
