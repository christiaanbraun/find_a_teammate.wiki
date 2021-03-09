## Wat is scope?
Scope is de toegankelijkeid van je variabelen, functies en objecten binnen een bepaalde plek in je code (Ahmed, 2019). Het bepaald welke elementen uit je javascript zichtbaar zijn. Zo kunnen variabelen die binnen een bepaalde functie gedeclareerd worden alleen binnen die functie gebruikt worden. 

### Verschillende soorten scope
Er zijn twee soorten scopes
* Global scope
* Local scope

## Global scope
Dit zijn alle elementen die buiten een functie gedeclareerd worden en dus door het hele document gebruikt kunnen worden. 
### Voorbeeld code
`` // Deze var kan door alles gebruikt worden ` `
`` var naam = Chris ` `

## Local scope
Dit zijn alle elementen die binnen een functie gedeclareerd worden en dus alleen door die functie gebruikt kunnen worden. 
### Voorbeeld code
`` // Global Scope ``
`` function someFunction() { ``
``    // Local Scope #1      ``
``    function someOtherFunction() { ``
``        // Local Scope #2          ``
``    }                              ``
```
``            ``
`` // Global Scope ``
`` function anotherFunction() { ``
``    // Local Scope #3 ``
`` } ``
`` // Global Scope ``