### Testitapaus 7 - Jakorasia, anturit ja tunnistimet  : TCID1234 PetCapsule
[Jakorasia - Tuotteen esittely](https://onedrive.live.com/view.aspx?resid=34830D50F0F1DAF3!5244&ithint=file%2cpptx&app=PowerPoint&authkey=!AEsXYYnt28zwy34)

  * Testitapauksen luoja: Panu Parviainen
  * Testitapauksen suunnittelija: NarsuMan
  * Testitapauksen hyväksyjä: Tarhytti
  * Luontipvm : 26.06.2015

### Päivityshistoria

* versio 2.0 - 30.03.2016 - Panu Parviainen - testitapaus luotu
* versio 1.1 - 22.03.2016 - Tarhytti - pohjaan tehty kosmeettisia muutoksia
* versio 1.0 - 24.12.2015 - Tarhytti - testitapaus hyväksytty
* versio 0.1 - 26.06.2015 - Narsuman - testitapaus luotu

### Testin kuvaus

Testataan lämpötila-antureiden ja ruoka-ainetunnistimien toiminta.


### Testin tavoite

Testin tavoitteena on nähdä, että tunnistimet ja anturit toimivat luotettavasti. Ilmoitukset tulevat käyttäjälle kysyttäessä sekä raja-arvojen ylittyessä/alittuessa.


### Linkit

[Tuoetteen esittely](https://onedrive.live.com/view.aspx?resid=34830D50F0F1DAF3!5244&ithint=file%2cpptx&app=PowerPoint&authkey=!AEsXYYnt28zwy34)

### Alkutilanne (Pre-state): 

Tuote on asennettuna ja valmiina käyttöön. Laite on tyhjä ruuasta ja juomasta. Laitteen vieressä on oikein kalibroitu lämpotila anturi käyttövalmiina. 

### Testiaskeleet (Test Steps)

1) Aseta huoneen lämpötila 20'C
2) Aseta Jakorasian lämpövaatimukset 15'C - 25'C
3) Tiputa huoneen lämpötila alle 15'C. Käyttäjän pitäisi saada ilmoitus lämpötilan muuttuessa alle 15'C. Tarkkaile oikeaa lämpötilaa.
4) Nosta huoneen lämpötila yli 25'C. Käyttäjän pitäisi saada ilmoitus lämpötilan muuttuessa yli 25'C. Tarkkaile oikeaa lämpötilaa.
5) Laite laitteeseen 1 annos kutakin ruoka-ainetta.
6) Tarkista ruoka-aineiden määrä puhelimella/selaimesta.
7) Lisää ruokaa laitteeseen.
8) Tarkista ruoka-aineiden määrä puhelimella/selaimesta.

### Huomioitava testin aikana

Tarkkaile kokoajan oikeaa lämpötilaa ja vertaile sitä Jakorasian antamaan lämpötilaan. Käyttäjän on saatava ilmoitukset reaaliajassa.

### Testin lopputilanne (End-State)

Laitteessa on haluttu määrä ruokaa. Jakorasia ilmoittaa tämän määrän oikein.
Lämpötila on sama kalibroidussa lämpömittarissa sekä Jakorasian ilmoituksissa.

### Testin "tuomio"/tulos (Pass/Fail Criteria):
- PASS
   * Jos laite ilmoittaa halutut arvot niitä kysyttäessä, reaaliajassa.
- FAIL
   * Jos laite ei ilmoita haluttuja arvoja reaaliajassa.