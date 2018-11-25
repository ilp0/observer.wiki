[Slave Client Repo](https://github.com/ilp0/observer-slave-client)

C++ kielellä kirjoitettu kevyt client.

* Lukee config-tiedostosta IP osoitteen ja portin johon palvelin yhdistää
* Lähettää muistin käyttöä, prosessorin kuormitusta, palveluiden tilaa sekä mahdollisesti lämpötilaa
* Pystyy vastaanottamaan pyyntöjä palvelimelta, kuten palveluiden tämänhetkisen tilan
* Tunnistautuu palvelimelle avaimella

Projektissa käytössä:
* [C++ JSON kirjasto](https://github.com/nbsdx/SimpleJSON)
* [C WebSocket kirjasto](https://github.com/osmakari/tinyws)
* POSIX-threads