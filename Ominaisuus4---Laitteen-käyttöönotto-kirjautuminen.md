
### Alustavat käyttäjätarinat (User Storys)

* Käyttäjänä haluan, että Aatu Apina on puhelun aikana näkyvillä ainakin hetken Tästä tiedän, että Aatu voi hyvin _
* Ylläpitäjänä haluan, että tervehdysviesti on vaihdettavissa, koska se virkistää työntekoa!_
#3


# Tunnuksien luonti

Asiakas on ostanut tuotteen ja haluaa tuotteelleen tunnukset. 

## Kuva

![](https://www.lucidchart.com/publicSegments/view/22c158f8-944b-43cd-a68b-a598f83ff9dc/image.png)

###Laatija	Petteri Virtanen.

  * 27.1.2016 / Versio 1.0
  * Prosessi	PetCapsule
	
### Käyttäjäroolit	Kuvataan käyttötapauksen käyttäjäroolit	Roolin oikeudet

  * rooli 1	Asiakas 	-Matias Moilanen
  * rooli 2	Kauppias	Tunnusten luonti
  * rooli 3	Ylläpito	Kaikki oikeudet

### Esitiedot/ehdot	

  * Asiakas on oastanut tuotteen ja haluaa käyttöönottaa tuotteen luomalla tunnukset. Ylläpito/Järjestelmä tietää tässä vaiheessa vain sen, että tuote on ostettu. Tarvitaan asiakkaalta tiedot tunnuksia varten. (Tunnukset tallennetaan palvelimelle,)

Asiakas syöttää henk.koht. tiedot web-sivujen tai App.in kautta. Järjestelmä vastaan ottaa tiedot ja lähettää vahvistus pyynnön puhelimitse tai spositin kautta, kummin asiakas haluaa. Kun vahvistus on tehty tunnukset ovat aktiiviset henk.koht. tunnuksien avulla.

### Käyttötapauksen kuvaus

  * 1	Ohjelmiston lataus puhelimeen tai nettisivulle meno.
Asiakas Matias lataa puhelimeensa PetCapsule sovelluksen. Jossa on videopuhelu mahdollisuudet ja kirjautumisominaisuudet.

  * 2	Palveluun rekisteröityminen
Matias Moilanen rekisteröityy palveluun sovelluksen kautta ja tiedot tallentuvat palvelimille. 

  * 3	Tietojen täyttäminen

(P1,P2)
  * 5	Tiedot tallennetaan palvelimelle ja lähetetään vahvistus sähköpostiin tai puhelimeen

  * 6	

### Poikkeukset
 
   * P1	Luodut tunnukset eivät toimi

--> Pyydetään tunnuksien resetoiniti samaa reittiä missä tunnukset luotiin.

   * P2 Tietojen poisto 

--> Hoidetaan omatoimisesti PetCapsule sivustolla vahvistuksen kera. Lopullinen poisto tapahtuu automaattisesti vahvistuksen hyväksymisen jälkeen



### Lopputulos	

T

Kuvataan mikä on käyttötapauksen lopputulos. Esim. Asiakkaan tietoja on päivitetty. Tiedot on tallennettu tietokantaan. Asiakkaalle on lähetetty vahvistus tietojen päivittämisestä.
Muut vaatimukset v1	Kuvataan mitä muita vaatimuksia käyttötapaukselle asetetaan toiminnallisten vaatimusten lisäksi.
Esim. Asiakastietojen haku perustietorekisteristä ei saa kestää yli 25sek.
v2	
v3	

### Käyttötiheys	Kuvataan, kuinka usein käyttötapausta suoritetaan..

Esim. Muutoksia tehdään n.100/päivässä

### Muuta	Kuvataan muita käyttötapaukseen liittyviä oleellisia tietoja, kuten avoimia asioita, viittauksia käytettäviin koodistoihin jne.
