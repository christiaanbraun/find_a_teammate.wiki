### Wat is hoisting?
Wanneer je een stukje JavaScript code runt, maakt de JS engine the global execution context. Deze context heeft twee fases: creatie en uitvoering. Tijdens de creatie fase verplaatst de JS engine alle variabele en functie declaraties naar de bovenkant van je code. Dit is hoisting (javascripttutorial.net, 2020).

### Variable hoisting

``` JS
console.log(party);
var party = 'Hell Yeah'; // undefined
```

De javascript compiler maakt van de vorige code dit:
``` JS
var party;
console.log(party); // undefined
var party = 'Hell Yeah';
``` 

Er komt undefined uit de console.log omdat hoisting alleen de delcaraties naar boven verplaatst, hij weet dus wel dat de var bestaat maar niet wat zijn waarde is.

### Function hoisting
Net als variabele hoist JS dus ook functies

``` JS
function partyTime (){
    console.log('Is it time yet? ' + party);
};
partyTime(); // Is it time yet? undefined
var party = 'Hell Yeah';
```
Compiler:

``` JS
function partyTime (){
    console.log('Is it time yet? ' + party);
};
var party;
partyTime(); // Is it time yet? undefined
var party = 'Hell Yeah';
```

### Bronnen:
javascripttutorial.net. (2020, April 30). JavaScript Hoisting Explained By Examples. JavaScript Tutorial. https://www.javascripttutorial.net/javascript-hoisting/

Sandhu, S. (2020, October 18). What is Hoisting in JavaScript? - JavaScript in Plain English. Medium. https://javascript.plainenglish.io/https-medium-com-javascript-in-plain-english-what-is-hoisting-in-javascript-a63c1b2267a1