## Testitapaus 2.1  : TCID1267 PetCapsule/ Erikoismerkkien toiminta salasanassa

  * Testitapauksen suunnittelija: Petteri Virtanen
  * Testitapauksen hyväksyjä: Tarhytti
  * Luontipvm : 29.4.2016

### Päivityshistoria

* versio 0.1 - 29.4.2016 - Petteri Virtanen K2267 - testitapaus luotu

### Testin kuvaus

Loppukäyttäjä halutaan uloskirjata palvelusta. Käyttäjä aiheuttaa tässä tapauksessa haittaa toisille käyttäjille tai palvelulle. Testissä käytetään ylläpidon tunnuksia. Uloskirjattavan loppukäyttäjän käyttäjätunnus on Mauri.
Ylläpidon tunnukset:
                    - Tunnus: Ylläpito@ ss:yllapito
  
### Testin tavoite

Tavoitteena tässä testitapauksessa on tehdä onnistunut loppukäyttäjän uloskirjaaminen palvelusta, käyttäen ylläpidon tunnuksia.

### Linkit

  * Vaatimus: Haitallisen käyttäjän pysyvä uloskirjaus   
  * Ominaisuus: Ylläpidon tunnuksilla käyttäjän uloskirjaaminen

### Alkutilanne (Pre-state): 

Ylläpidon tunnukset on käyttöön otettu ja kirjautunut. Loppukäyttäjän Maurin tunnukset on käyttöönotettu. Mauri on kirjautunut palveluun ja näkyy aktiivisena. Tilien hallintatyökalu on käyttövalmis. Ylläpidon käyttäjätunnus on valmis kirjaamaan ulos käyttäjän.

### Testin askeleet

Tee seuraavat toimenpiteet suortittaessa testiässä
 1. Kirjoita haluttu käyttäjätunus (Mauri) oikeaan kenttään ylläpidon käyttäjällä.
 2. Kirjaa käyttäjä ulos.
 3. Toista uloskirjaus 10 kertaa

### Huomioitava testin aikana

 * *Huomioi:* Ilmoitus tulee onnistuneesta loppukäyttäjän uloskirjaamisesta

### Testin lopputilanne (End-State)

Loppukäyttäjän Mauri uloskirjaaminen onnistui jokaisella testaus kerralla.

### Testin "tuomio"/tulos (Pass/Fail Criteria):


PASS Loppukäyttäjän uloskirjaaminen onnistui =< 10 kertaa

___________________________________________________________________________

FAIL Loppukäyttäjän uloskirjaaminen epäonnistui =< 1 kerralla