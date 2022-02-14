# Maandag 14 februari 2022

Vandaag hebben we de eindopdracht te horen gekregen. Ik heb gekozen voor de foodie user story:

### Healthy Food Checker
#### User story:
Als foodie, wil ik tijdens het boodschappen doen een product kunnen scannen, zodat ik meer informatie over het product kan lezen en een goede keuze kan maken of het bij mijn dieet past.

### Healthy Food Checker (API):
Met behulp van de Healthy Food Checker kun je betere voedselkeuzes maken. Even snel als je boodschappen doet of als je in een restaurant zit, of als je thuis een uitgebreid en gedetailleerd dieet plan wil opstellen? Ontwerp een website waarmee je dit kan doen. De Healthy Food Checker is gebaseerd op Open Food Facts een productendatabase over voedsel door iedereen en voor iedereen. Je kan er heel veel informatie vinden, maar ook aan bijdragen producten toe te voegen en/of teksten te verbeteren.

Lees hier meer over Open Food Facts: https://nl.openfoodfacts.org/discover

Er is een JSON-API beschikbaar om de productgegevens te kunnen lezen op basis van de barcode. Als je deze app wil maken moet je ook een bar-code scan functionaliteit gebruiken. Je kan zelf iets proberen te maken met behulp van de Barcode Detection API, of een bestaande library gebruiken.

De Healty Food Checker is gebaat bij mensen die ontbrekende data wil toevoegen aan het systeem. Informatie toevoegen kan ook met de Open Food Facts API.

Dit is de Open Food Facts API https://nl.openfoodfacts.org/data

***

Ik heb mij vandaag bezig gehouden met data fetchen, de opbouw en de styling van mijn web app. 

De functie hieronder heb ik overgenomen van een oud project en aangepast voor dit project. De barcode is nu nog hardcoded, dit moet later dynamisch worden.
```js
let barcode = '90162800'
const endpoint = 'https://world.openfoodfacts.org/api/v0/product/' + barcode + '.json';


async function fetchData(url) {

    try {
        const response = await fetch(url)
        const data = await response.json()
        return data;

    } catch (err) {
        console.log(err)

    }

}
```

De code hieronder was om templating in Vanilla JS uit te proberen.
```js
//https://wesbos.com/template-strings-html
fetchData(endpoint).then(data => {
    const markup =  `
        <h1>
        ${data.product['brands']}
        </h1>
        <img src="${data.product['image_front_url']}">`
    console.log(data)
    document
    .querySelector('.wrapper')
    .insertAdjacentHTML('afterbegin', markup )
})
```

![](https://github.com/kiara1404/web-app-from-scratch-2122/blob/main/img/screencap.png?raw=true)



