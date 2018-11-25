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

## Komponentit

**ServerCards**

  Containeri Server componenteille. Myös logiikka näytettävälle sisällölle.

**getAllServerCards()**

  Hakee kaikki Server kortit näkyviin overview/etusivu näkymää varten.

**getOneServerCard()**

  Hakee yhden Server kortin. Yksittäisnäkymää varten.

**handleClick(id)**

  Hoitaa overviewissä palvelinpainikkeen klikkauksen.

  id = palvelimen UID

**render()**

  Jos view[0] on 0, ajetaan getAllServerCards() funktio ja näkyviin tulee kaikki palvelimet.

  jos view[0] on 1, ajetaan getOneServerCards() funktio ja näkyviin tulee yhden serverin data.

### Server

**openServer()**

**render()**



### ChartCard

### Nav


