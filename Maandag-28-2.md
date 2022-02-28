Wat heb ik vandaag gedaan?

Vandaag heb ik mij bezig gehouden met de refactoring van mijn code. Ik had alles in één anonieme functie onder elkaar staan en heb dit veranderd naar allemaal losse functies. Ook heb ik het opgedeeld in modules.

mijn index.js is van dit 
```js
(async () => {
// addeventlistener (knop) vraag toestemming om camera te gebruiken

    // access camera
    const stream = await navigator.mediaDevices.getUserMedia({
        video: {
            facingMode: {
                ideal: "environment"
            }
        },
        audio: false
    });
    const list = document.getElementById('barcode-list');
    let itemsFound = [];

    // video block ( feedback voor gebruiker)
    const videoEl = document.querySelector("video");
    videoEl.srcObject = stream;
    await videoEl.play();

    const barcodeDetector = new BarcodeDetector();
    window.setInterval(async () => {
        const barcodes = await barcodeDetector.detect(videoEl);
        barcodes.forEach(barcode => {
            if (!itemsFound.includes(barcode.rawValue)) {
                itemsFound.push(barcode.rawValue);
                let newBarcode = barcode.rawValue
                const API_URL = 'https://world.openfoodfacts.org/api/v0/product/' + newBarcode + '.json';
                fetchData(API_URL).then(data => {
                    const markup = `
                            <h1>
                            ${data.product['brands']}
                            </h1>
                            <section class="img-wrapper">
                                <img src="${data.product['image_front_url']}">
                            </section>
                            <ul>
                                <h3>Voedingswaarde per 100 gram </h3>

                                <li><span>kcal</span>${data.product['nutriments']['energy-kcal']}</li>
                                <li><span>koolhydraten</span>${data.product['nutriments']['carbohydrates']}</li>
                                <li><span>Proteine</span>${data.product['nutriments']['proteins']}</li>
                                <li><span>Vet</span>${data.product['nutriments']['fat']}</li>
                            </ul>`

                    console.log(data)
                    document
                        .querySelector('.wrapper')
                        .insertAdjacentHTML('afterbegin', markup)
                })
            }
        });
    }, 1000)

// button scanner 
let buttonScanner = document.getElementById('scan')
buttonScanner.addEventListener('click', function () {
    changeDisplay()


// change display in css -- niet de beste manier maar werkt voor nu --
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
})
})();

```


naar dit veranderd:

```js
import { startScanner } from '../js/modules/startScanner.js';

// button scanner 
let scanButton = document.getElementById('scan')
scanButton.addEventListener('click', function () {
    changeDisplay()
    startScanner()
})

// make sure camera doesnt turn on before clicked on btn
let startScanButton = document.querySelector('.scanner')

startScanButton.addEventListener('click', function () {
    startScanner()
})


// change display in css -- niet de beste manier maar werkt voor nu --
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

```

Verder heb ik ervoor gezorgd dat de camera pas aan gaat wanneer er op de scan knop gedrukt wordt. Voorheen ging de camera al aan wanneer de pagina geladen werd. Dit was een kwestie van de bestaande code opdelen in een aparte functie ook weer.

### Loading state
Ik heb een loading state toegevoegd. Het duurt namelijk een paar seconde voordat de scanner zichbaar (video element eigenlijk) wordt en ik wilde graag feedback geven aan de gebruiker. 

```html
 <div class="loading"></div>
```

```css
.loading {
    display: flex;
    justify-content: center;
}

.loading::after {
    content: '';
    width: 80px;
    height: 80px;
    border-radius: 50%;
    border: 15px solid rgba(255, 255, 255, 0.75);
    border-top-color: rgb(255, 65, 81); 
    box-shadow: 2px 2px 15px 0px  rgb(90, 172, 124);
    animation: load 1s ease infinite   ;
}

@keyframes load {
    to {
        transform: rotate(1turn);

    }
}
```


```js
export function loader() {
    const spinner = document.querySelector('.loading')
    const state = document.readyState
    if (state == 'complete') {
        spinner.style.display = 'none'
    }
}

// bron:  http://jsfiddle.net/p8h4an1g/1/

```