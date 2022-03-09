### Routing
Alles moet via de router gaan

### Error state
Er zijn twee verschillende error states;
* Een barcode wordt wel gelezen maar staat niet in de API
* De barcode detector kan de code niet lezen

de vraag is nu, wat moet er als feedback naar de gebruiker gegeven worden?
* Wanneer de code wel gelezen is maar er geen product gevonden kan worden > 'Sorry, het product kan niet gevonden worden > Scan een andere barcode.
* Wanneer de barcode detector geen code kan lezen > timeOut na bepaalde tijd > Er kon geen barcode gescand worden > Scan het product nog een keer 

Ik heb een error state ingebouwd alleen loop ik tegen het probleem aan dat de content die geladen moet worden als er een erro is, niet zichbaar is.
Er zit iets met de render functie wat in de war raakt, alleen ik weet niet zo goed wat.
```js
//ik heb de opbouw van deze fuctie gezien bij: https://github.com/dannyfrelink/foodie-app/blob/main/scripts/checkBarcode.js

export async function verifyBarcode(data) {
   if (data.status_verbose === 'product found') {
      getProduct()

   } else {
      productNotFound()
   }
}
// DEEL VD ROUTING
 'products/:code': code => {
                getProduct(code).then(data => {
                    verifyBarcode(data)
                    stopScanner()
                    renderData(data, code)
                   updateUI('markup')
                 
                    
                    

                })
```

### Refactor code

Ik heb aardig wat code moeten refactoren;

#### Geen inline CSS 
Ik heb alle functies die inline CSS gebruikten omgezet naar het gebruik van classList. En doordat ik  nu gebruik maak van de routing, heb ik een updateUI functie geschreven, dit maakte een paar functies overbodig. Hieronder een voorbeeldje

```js
// deze functie had ik in eerste instantie geschreven
function changeDisplay() {
    let buttons = document.querySelector('.btn-primary')
    let products = document.querySelector('.products')
    let img = document.querySelector('.image')
    let scanner = document.querySelector('.scanner')

    buttons.style.display = 'none';
    products.style.display = 'none';
    img.style.display = 'none';
    scanner.style.display = 'block'
}
// deze functie heb ik overgenomen van het voorbeeld van Joost: https://github.com/cmda-minor-web/web-app-from-scratch-2021/blob/master/examples/modules/static/js/modules/ui.js
export function updateUI(route){
    const sections = document.querySelectorAll('section');
    const activeSection = document.querySelector(`[data-route=${route}]`);
    console.log(activeSection)
    sections.forEach(section => {
        section.classList.remove('active')
    });

    activeSection.classList.add('active')
}

//dit staat dan in de routie functie;
            'scan': () => {
                updateUI('scanner')
                console.log('test')
                startScanner()
            }

// overbodige functie

export function deleteMarkup() {
    const markup = document.querySelector('.markup')

    if (markup) {
        markup.style.display = 'none';
        spinner.style.display = 'flex'

    }
```

### Loader aangepast

```js
export function loader() {
    const state = document.readyState
    if (state == 'complete') {
        spinner.style.display = 'none'
}

is nu 

export function state() {
    const spinner = document.querySelector('.loading')

    const state = document.readyState
    console.log(state)
    if (state === 'complete') {
        spinner.classList.add('hide')
    }
}


```