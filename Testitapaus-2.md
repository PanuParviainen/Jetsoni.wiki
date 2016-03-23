### Testitapaus 2  : TestID2_2332016 PetCapsule - Videopuhelu

  ***Testitapauksen suunnittelija:*** JetSon

  ***Testitapauksen hyväksyjä:*** Tarhytti

  ***Luontipäivämäärä:*** 23.03.2016

### Päivityshistoria:

  ***versio 0.1:*** 23.03.2016 - JetSon - testitapaus luotu

### Testin kuvaus:

Videopuhelun yhdistäminen tulee kestää alle 60 sekuntia, muuten yhteys epäonnistuu ja yhdistämistä on yritettävä uudestaan.


### Testin tavoitteena:

Testin tavoitteena on testata videopuhelun yhteyden muodostamista erilaisissa verkon kuormitustilanteissa. Testauksessa huomioon otetaan erityisesti videopuhelun yhdistäminen normaaleissa verkon kuomitustilanteissa sekä ruuhkatilanteissa.


### Linkit:

  ***Vaatimusmäärittely:*** https://github.com/PanuParviainen/Jetsoni/wiki/Vaatimusm%C3%A4%C3%A4rittely 


  ***Käyttötapaus:*** Seuraavan linkin takaa (käyttötapaus 2): https://github.com/PanuParviainen/Jetsoni/wiki/kayttotapaus 


  ***Ominaisuus:*** **SPECSIT**

### Alkutilanne: 

- Palvelu saavutettavissa
- Sisäänkirjautuminen onnistuu
- Kuormitusgeneraattori asennettu
- Asiakastunnus luotu
- Yhteys kunnossa
- Yhdistämiseen kuluvan ajan mittaus mahdollista

### Testiaskeleet:

Toistetaan seuraavat testiaskeleet palvelun seuraavilla kuormitusasteilla 30%,40%,50%,60%,70%,80%

 1. Asetetaan palvelun kuormitus
 2. Mitataan yhdistämiseen kuluva aika
 3. Testataan uudestaan

### Huomioon otetaan testin aikana:

 ***Huomioitavaa:*** Kirjautumisen aikana näytössä kiertävä kuvake

 ***Huomioitavaa:*** Kuva ilmestyy välittömästi kun yhteys luotu

### Testaamisen lopputilanne:

 Testaamisen lopptilanteessa jokainen yhdistäminen onnistui, myös verkon ruuhkatilanteissa.

### Testin tulos (Hyväksytty/Hylätty):

***HYVÄKSYTTY*** - Yhdistämiseen kului aikaa =< 60 sekuntia

***HYLÄTTY*** - Yhdistämiseen kului aikaa  > 60 sekuntia
