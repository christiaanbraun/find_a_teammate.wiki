## Wat is closure?
Een closure is een combinatie van een functie samen met de referenties naar de lexical environment. Het geeft toegang tot de scope van een outer functie vanuit een inner functie. Beetje onduidelijk natuurlijk maar lees lekker verder.

### Lexical scoping
``` JS
function init() {
  var name = 'Mozilla'; // name is a local variable created by init
  function displayName() { // displayName() is the inner function, a closure
    alert(name); // use variable declared in the parent function
  }
  displayName();
}
init();
```

` displayName `  is een inner function en alleen beschikbaar in de ` init ` function. Omdat inner functions toegang hebben tot variabelen van de outer function werkt deze code als gewenst. Dit is een voorbeeld van lexical scoping.

### Closure
``` JS 
function makeAdder(x) {
  return function(y) {
    return x + y;
  };
}

var add5 = makeAdder(5);
var add10 = makeAdder(10);

console.log(add5(2));  // 7
console.log(add10(2)); // 12

```
In dit voorbeeld wordt er door de ` makeAdder ` function een nieuwe function aangemaakt. De functions krijgen allebei een var met een andere waarde. Hierdoor kun je de zelfde function meerdere keren gebruiken met verschillende waardes. 

### Bronnen
MDN. (2021, February 19). Closures - JavaScript | MDN. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures