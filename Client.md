Web-selain clientti on rakennettu React kirjastolla.

Vaatimukset clientiltä:
* Yhteensopivuus Firefox ja Chrome selaimille. 
* CPU käyttö% valvonta
* Muistin käytön valvonta
* Lämpötilojen valvonta
* Vanhan datan tarkasteleminen
* Overview näkymä
* "Mobile first" -käyttöliittymä
* Siisti ulkoasu
* HP-health -yhteensopivuus
  - HP-palvelimien valvonta ja ylläpitorajapinta

Projektissa käytetään seuraavia kirjastoja:
- [React](https://reactjs.org/)
- [Bootstrap](https://getbootstrap.com/)
  * CSS/JS-kirjasto ulkoasua varten
- [reactstrap](https://reactstrap.github.io/)
  * Kokoelma bootstrap komponentteja reactille.
- [react-vis](https://uber.github.io/react-vis/)
  * Chart -library
- [react-popup](https://react-popup.elazizi.com/)
  * Popup ja modal library

***

# Komponentit

## **App**

Main app. Sisältää logiikan WebSocketille sekä 



## **ServerCards**

Props:
* servers
  - Array joka sisältää kaikki Serverit ja niiden datat.
* allClick
  - Painike viewinmuuttamiseen.

Containeri Server componenteille. Myös logiikka näytettävälle sisällölle.

**getAllServerCards()**

> Hakee kaikki Server kortit näkyviin overview/etusivu näkymää varten.

**getOneServerCard()**

> Hakee yhden Server kortin. Yksittäisnäkymää varten.

**handleClick(id)**

> Hoitaa overviewissä palvelinpainikkeen klikkauksen.

id = palvelimen UID

**render()**

> Jos view[0] on 0, ajetaan getAllServerCards() funktio ja näkyviin tulee kaikki palvelimet.

> jos view[0] on 1, ajetaan getOneServerCards() funktio ja näkyviin tulee yhden serverin data.

## Server

Props:
* Slave
  - Valitun serverin data. Objekti App komponentin servers -arraysta.
* selectServer
  - Painike "extended viewiä" varten
* extendedView
  - Valinta näytetäänkö palvelin korttina vai extended viewissä.

Server componentti. Joko kortti overview näkymässä tai "extended view" jossa tarkka kuvaus palvelimesta ja graafeja.

**openServer()**

> Painike ServerCardsin handleclick funktiolle.

**render()**

> Jos extendedView on 0, näkyviin tulee kortti palvelimesta jossa on CPU ja muistinkäyttö, online status sekä painike tarkemman tiedon näyttämiseksi.

> Jos extendedView on 1, näkyviin tulee palvelimen nimi, IP-osoite, graafi CPU:n käytöstä sekä graafi Muistinkäytöstä.

## ChartCard

Props:
* data 
  - Näytettävä data
* max
  - Graafin maksimi
* title
  - Graafin otsikko

Graafikortti. Näyttää react-vis kirjaston avulla graafin propseissa annetusta datasta.

## Nav

Props:
* servers
  - Array joka sisältää kaikki Serverit ja niiden datat.
* allClick
  - Painike viewinmuuttamiseen.


