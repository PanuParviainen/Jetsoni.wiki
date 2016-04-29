### Testitapaus 1.1  : TCID1267 PetCapsule/ kirjautuminen sähköpostilla ja salasanalla.

  * Testitapauksen suunnittelija: Petteri Virtanen
  * Testitapauksen hyväksyjä: Tarhytti
  * Luontipvm : 28.4.2016

### Päivityshistoria

* versio 0.1 - 23.3.2016 - Petteri Virtanen K2267 - testitapaus luotu

### Testin kuvaus

Käyttäjä haluaa sisäänkirjuatua palveluun käyttämällä sähköpostiaan ja salasanaa. Käyttäjä tunnus on testi@sposti.fi ja salasana on Salasana1

### Testin tavoite

Tavoite on saada onnistunut sisäänkirjautuminen palveluun. Oletuksena käyttäjä kirjoittaa tunnuksensa ja salasanansa oikein.

### Linkit

  * Vaatimus: [REQIDXXX]() Asiakkaan kirjautuminen palveluun saa kestää normaalisti korkeintaan (4) sekuntia, sekä uloskirjautuminen   
  * Käyttötapaus: ![](https://www.lucidchart.com/publicSegments/view/d97b7ed5-3cc2-4b69-93ea-21926df86b7b/image.png)


### Alkutilanne (Pre-state): 

Tunnukset täytyy olla luotu ja OBU asennettu.

### Testiaskeleet (Test Steps)

esim
Toista seuraavat testiaskeleet palvelun kuormitusasteilla 40% ja 80%
 1. Aseta palvelun kuormitus
 2. Mittaa kirjautumisen aika kunnes tunnus ja salasana on syötetty.
 3. Mittaa uloskirjautumisen aika.

### Huomioitava testin aikana

 * *Huomioi:* Erikoismerkkien toimivuus.
 * *Huomioi:* Uloskirjautuessa ilmoitus onnistuuneesta uloskirjauksesta

### Testin lopputilanne (End-State)

Jokainen ulos -ja sisäänkirjautuminen onnistuu alle 4 sekunnissa. Ilman ongelmatilanteita.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Kirjaantumiseen kului aikaa =< 4 sekuntia

PASS Uloskirjaantumiseen kului aikaa =< 4 sekuntia
___________________________________________________________
FAIL Kirjaantumiseen kului aikaa  > 4 sekuntia

FAIL Uloskirjaantumiseen kului aikaa =< 4 sekuntia