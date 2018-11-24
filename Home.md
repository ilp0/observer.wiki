Tervetuloa Observer -wikiin!

Observer on linux palvelimien valvomiseen tarkoitettu sovellus joka toimii selaimessa mobiilissa tai työpöydältä.

Observer koostuu kolmesta tärkeästä osasta: 
* Client
  - React -kirjastolla rakennettu käyttöliittymä
  - WebSocket yhteys Master Serveriin
* Master Server
  - Node.js pohjainen komentorivisovellus
  - Yhteys MySQL-palvelimeen
  - WebSocket yhteys Clienttiin ja Slaveihin
* Slave
  - Kevyt ohjelma joka kerää dataa koneesta ja lähettää ne Master Serverille

![](https://imgur.com/CkAZnUN.png)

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
