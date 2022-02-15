### Dinsdag 15 februari 2022

Wat wil moet ik nog doen?
* Styling responsive maken. Het is nu alleen voor mobiel ontworpen. Grotere formaten ziet er nog lelijk uit.
* ~~Knoppen werkend maken.~~ (werkt alleen nog maar voor één knop... )
* ~~Barcode scanner werkend krijgen.~~
* Loading state
* empty state
* error state


# Wat heb ik vandaag gedaan?
Vandaag heb ik mij gefocust op de barcode scanner. Het heeft even geduurd maar dit werkt nu. 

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
})();
```
#### Knop werkend
Ook heb ik ervoor gezorgd dat wanneer je op de 'scan' knop drukt, je doorgaat naar de scanner. Ik moet alleen nog zorgen dat voordat de scanner start, er toestemming wordt gevraagd aan de gebruiker door om de code waarin je de camera aanzet, een evenlistener omheen te bouwen.
```js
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
```

Ik wil ook graag nog aan de detail pagina een opslaan knop toevoegen.