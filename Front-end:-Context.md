## Wat is context?
Context is de waarde van het ` this ` keyword. Het keyword refereert naar de functie waar hij bij hoort. Als je het aanroept in de globale console krijg je het window object terug omdat dit een globaal object is. 

### Manieren om ` this ` the gebruiken
De waarde van ` this ` is dus afhankelijk van de plek waar het aangeroepen wordt. Er zijn verschillende manieren om ` this ` aan te roepen.

### 1 
``` JS
// function declaration
function foo() {
    console.log(this.a);
}var a = 1;// call-site
foo(); // 1
``` 
In dit voorbeeld refereert ` this ` naar de globale var ` a `. Dit is omdat de functie geen parameters of andere specificaties meekrijgt. In dat geval refereert this altijd naar het globale object.

### 2 
``` JS
function foo() {
    console.log(this.a)
}var a = 5;var bar = {
    a: 1,
    foo: foo
}//call-site
bar.foo(); // 1
```
Omdat er bij dit voorbeeld een context wordt megegeven aan de functie zal ` this ` de waarde van het ` bar ` object meegeven.

### 3
``` JS
function foo() {
    console.log(this.a)
}var a = "global";var bar = {
    a: "local",
    foo: foo
}var wiz = bar.foo;//call-site
wiz(); // global
``` 
Binnen dit voorbeeld lijkt het alsof de context local zal zijn. Maar omdat ` this ` afhangt van de manier waarop het aangeroepen wordt, wat in dit geval de standaard manier is, blijft de waarde ` global `.

### 4
Bij het aanroepen van een functie kun je context meegeven door middel van call, apply en bind.

``` JS 
// function declaration
function foo() {
    console.log(this.a);
}var obj = {
    a: "Obj reference"
};foo.call(obj); // Obj reference
``` 

In dit voorbeeld wordt er expliciet een object vermeld en refereert ` this ` dus naar ` var obj `.

### BONUS ARROW FUNCTIONS
Arrow functions nemen de ` this ` binding over van de scope waar ze inzitten (Global of Local).

### Bronnen: 
Chawla, G. (2020, November 15). This in javascript. What is context of function in javascript. What is this keyword in javascript. | The Startup. Medium. https://medium.com/swlh/understanding-this-in-javascript-166164e7fa2b
