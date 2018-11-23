Tervetuloa Observer -wikiin!

Observer on linux palvelimien valvomiseen tarkoitettu sovellus joka toimii selaimessa mobiilissa tai työpöydältä.

Observer koostuu kolmesta tärkeästä osasta: 
1. Client
* React -kirjastolla rakennettu käyttöliittymä
* WebSocket yhteys Master Serveriin
1. Master Server
* Node.js pohjainen komentorivisovellus
* Yhteys MySQL-palvelimeen
* WebSocket yhteys Clienttiin ja Slaveihin
1. Slave
* Kevyt ohjelma joka kerää dataa koneesta ja lähettää ne Master Serverille

Projektin avainsanat:
* Node.js
* Npm
* React
* WebSocket
* Bootstrap
* vis.js
* MySQL
* JavaScript
* Linux
* C/C++

```
Ryhmä:
Oskari Seppä M0375
Ilpo Loikkanen L4538
```