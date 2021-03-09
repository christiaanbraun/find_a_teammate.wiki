## Wat is scope?
Scope is de beschikbaarheid van je variabelen, functies en objecten binnen een bepaalde plek in je code (Ahmed, 2019). Het bepaald welke elementen uit je javascript te gebruiken zijn. Zo kunnen variabelen die binnen een bepaalde functie gedeclareerd worden alleen binnen die functie gebruikt worden. 

### Verschillende soorten scope
Er zijn twee soorten scopes
* Global scope
* Local scope

## Global scope
Dit zijn alle elementen die buiten een functie gedeclareerd worden en dus door het hele document gebruikt kunnen worden. 
### Voorbeeld code
``` JS
// Deze var kan door alles gebruikt worden 
var naam = Chris 
``` 

## Local scope
Dit zijn alle elementen die binnen een functie gedeclareerd worden en dus alleen door die functie gebruikt kunnen worden. 
### Voorbeeld code
``` JS
function someFunction() {
    // Local Scope #1
    function someOtherFunction() {
        // Local Scope #2
    }
}
code van: https://scotch.io/tutorials/understanding-scope-in-javascript#toc-why-scope-the-principle-of-least-access
``` 


## Waarom scope?
Scope wordt onder andere gebruikt om de veiligheid van de code te verbeteren. Dit is omdat het de verschillende delen van je code geen toegang tot elkaar geeft. De verschillende code blokken hebben geen toegang tot elkaar en zo verspreidt een virus zich minder snel.

Daarnaast is bevorderd het scopen van je code de efficientie en helpt bij het opsporen van bugs.

### Bron

Ahmed, H. (2019, July 8). Understanding Scope in JavaScript. Scotch. https://scotch.io/tutorials/understanding-scope-in-javascript
