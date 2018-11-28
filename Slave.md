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

## Metodit

`bool read_conf()`
* Lukee config tiedoston /etc/observer hakemistosta
* Palauttaa true jos tiedoston luku onnistui

`bool hostname_to_ip(const char * hostname , char* ip)`
* Hakee IP osoitteen hostnamen perusteella
* Palauttaa true jos ip löytyi

`void transmit_powermeter_hp()`
* Lähettää HP powermeterin palvelimelle

`void transmit_temp_hp()`
* Lähettää HP lämpötilat palvelimelle

`void transmit_service_status (std::string service)`
* Lähettää palvelun statuksen palvelimelle
* Ottaa parametriksi palvelun nimen

`void transmit_cpu ()`
* Lähettää prosessorin käytön palvelimelle

`void transmit_memory ()`
* Lähettää käytössä olevan muistin määrän palvelimelle

`std::string exec_comm (std::string cmd, int *returncode)`
* Ajaa komennon
* Palauttaa komennon vastauksen
* Parametreina komento ja osoite, mihin palautetaan komennon vastauskoodin

`bool file_exists(const char *fileName)`
* Tarkistaa tiedoston olemassaolon

`void onmessage (char *data, uint16_t length)`
* Onmessage callback
* Asetetaan main() funktiossa
* Vastaanottaessa tämä funktio saa parametreiksi WebSocketista tulleen datan ja sen pituuden

