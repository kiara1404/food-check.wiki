### Routing
Alles moet via de router gaan

### Error state
Er zijn twee verschillende error states;
* Een barcode wordt wel gelezen maar staat niet in de API
* De barcode detector kan de code niet lezen

de vraag is nu, wat moet er als feedback naar de gebruiker gegeven worden?
* Wanneer de code wel gelezen is maar er geen product gevonden kan worden > 'Sorry, het product kan niet gevonden worden > Scan een andere barcode.
* Wanneer de barcode detector geen code kan lezen > timeOut na bepaalde tijd > Er kon geen barcode gescand worden > Scan het product nog een keer 

### Refactor code