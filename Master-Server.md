Node.js serveri.

Kaksisuuntainen Web Socket yhteys Web Clienttiin sekä Slaveihin.
Defaultisti portissa 6152.
Kaikki data kulkee komponenttien välillä json muodossa.

Hoitaa tietokantatoiminnot ulkoisen MySQL palvelimen avulla.

SQL-kartta

![SQL](https://i.imgur.com/G9lKP9K.png)

Palvelin vastaanottaa JSON viestissä komennon, jonka avulla palvelin osaa parsia viestin ja tehdä tarpeelliset komennot.
Slave clientin komennot:

`DATA`
* Vastaanottaa dataa slave clientiltä
* Suurin osa slaven datasta tulee tämän komennon alla

`SERVICE_CHANGE`
* Palveluiden vaihto logataan täällä

Web clientiltä:

`REQS`
* Pyytää palvelun statuksen slavelta

`REQH`
* Pyytää Master palvelimelta historia dataa

`MISC`
* Sekalaisia komentoja
  * `SERVERS`
    * Hakee palvelimet
  * `SETN`
    * Asettaa slaven nimen

