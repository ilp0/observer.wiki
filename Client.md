Web-selain clientti on rakennettu React kirjastolla.

Sisältö:
* [Desktop-näkymä](#Desktop-näkymä)
* [Desktop-extendedview](#Desktop-extendedview)
* [Mobiilinäkymä](#Mobiilinäkymä)
* [Vaatimukset](#Vaatimukset-clientiltä)
* [Käytetyt kirjastot](#Käytetyt-kirjastot)
* [Komponentit](#Komponentit)
  - [App](#App)
  - [ServerCards](#ServerCards)
  - [Server](#Server)
  - [ChartCard](#ChartCard)
  - [Nav](#Nav)
 

## Desktop-näkymä
![Observer-UI](https://imgur.com/0z2nTIM.png) 

## Desktop-extendedview
![extendedview](https://imgur.com/N1YmYMV.png)

## Mobiilinäkymä
![Mobile-UI](https://imgur.com/Gzaoi2q.png)

***

## Vaatimukset clientiltä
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

***

## Käytetyt kirjastot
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

Containeri Server componenteille. Myös logiikka näytettävälle sisällölle.

Props:
* servers
  - Array joka sisältää kaikki Serverit ja niiden datat.
* allClick
  - Painike viewinmuuttamiseen.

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

Server componentti. Joko kortti overview näkymässä tai "extended view" jossa tarkka kuvaus palvelimesta ja graafeja.

Props:
* Slave
  - Valitun serverin data. Objekti App komponentin servers -arraysta.
* selectServer
  - Painike "extended viewiä" varten
* extendedView
  - Valinta näytetäänkö palvelin korttina vai extended viewissä.

**openServer()**

> Painike ServerCardsin handleclick funktiolle.

**render()**

> Jos extendedView on 0, näkyviin tulee kortti palvelimesta jossa on CPU ja muistinkäyttö, online status sekä painike tarkemman tiedon näyttämiseksi.

> Jos extendedView on 1, näkyviin tulee palvelimen nimi, IP-osoite, graafi CPU:n käytöstä sekä graafi Muistinkäytöstä.

## ChartCard

Graafikortti. Näyttää react-vis kirjaston avulla graafin propseissa annetusta datasta.

Props:
* data 
  - Näytettävä data
* max
  - Graafin maksimi
* title
  - Graafin otsikko

## Nav

Props:
* servers
  - Array joka sisältää kaikki Serverit ja niiden datat.
* allClick
  - Painike viewinmuuttamiseen.


