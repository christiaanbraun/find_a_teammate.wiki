## Verschillende JavaScript linters

Voor dit project zal ik voornamelijk JavaScript schrijven dus zoek ik een prettige linter voor deze taal.

<img src="images/eslint.png" alt="The ESLint logo" align="right">

### ESLint

Slant maakt een mooi overzicht van de pros en cons van ESLint (2021).

Pros:

<div align="right" display="inline">

[Bron](https://seeklogo.com/images/E/eslint-logo-4B5C528034-seeklogo.com.png)

</div>

- ES6 Support
- Custom regels
- Veel plugins
- Gedetailleerde errors

Cons:

- Instellen kan lastig zijn omdat er zoveel te customizen is
- Documentatie mist soms wat dingen

<img src="images/jslintbetter.png" alt="The JSLint logo" align="right" width="220px">

### JSLint

Op sitepoint vind ik een overzicht van verschillende linters, hiertussen staat JSLint. Hier volgen de pros en cons volgens Hartikainen (2015).

Pros:

<div align="right" display="inline">

[Bron](http://plugins.netbeans.org/data/images/1322663515_JSLInt-little1.png)

</div>

- JSLint is ready out of the box, geen config nodig

Cons:

- Er is geen config file
- Gelimiteerde config opties
- Geen custom regels
- Lastig te zien welke regel welke error veroorzaakt

<img src="images/jshint.png" alt="The JSHint logo" align="right" width="220px">

### JSHint

Hartikainen geeft ook een overzicht van JSHint.

Pros:

<div align="right" display="inline">

[Bron](https://i.pinimg.com/originals/f9/2b/28/f92b281193c17a4cf1bf1e3183a67444.png)

</div>

- Meeste settings kunnen aangepast worden
- Config file is aanwezig
- Basic ES6 support
- Out the box support voor jQuery, QUnit, NoteJS, etc.

Cons:

- Lastig te zien welke regel welke error veroorkzaakt
- Geen custom rules

## Mijn keuze

Ik kies voor ESLint omdat:

- Er veel tutorials over zijn
- Er een custom regelset gebruikt kan worden (Ik gebruik die van WesBos).
- De errors zijn overzichtelijk
- Het 13 miljoen keer gedownload is :O

> "Linting is the automated checking of your source code for programmatic and stylistic errors. This is done by using a lint tool (otherwise known as linter). A lint tool is a basic static code analyzer."
> (Chawla, 2020)

Een linter checkt dus of je foutjes maakt in je code. Het maakt de code consistent en overzichtelijk. Je kunt van allerlei instellingen aanpassen om het precies te krijgen zoals je wilt maar dit is voor mij iets te hoog gegrepen. Ik zal voor het installeren van ESLint een tutorial van Wes Bos gebruiken.

Mijn grote vriend Wes gaat me dus helpen bij het installeren van mijn linter. Door [deze](https://www.youtube.com/watch?v=lHAeK8t94as) fijne tutorial hoef ik zelf niet al te veel na te denken over wat mijn instellingen en helpt papa Wes me opweg. Ik gebruik de regels dezelfde regels als Wes door in mijn config `"extends": ["WesBos"]` te zetten. Het werkt heel prettig en helpt mij om de code leesbaar te houden. In de tutorial werd ook meteen prettier geïnstalleerd dus dat is mooi megenomen.

Kijk nou even hoe geweldig
<img src="images/linterepic.gif" alt="ESlint working as it should" witdh="1000">

### Stylelint voor CSS

Alhoewel ik nog niet (echt)bezig ben met het schrijven van CSS leek het mij toch een goed idee een CSS linter te installeren. Omdat ESLint zo goed bevalt verwacht ik dat Stylelint mij op dezelfde manier gaat helpen bij het schrijven van CSS.

## Bronnen:

Bellairs, R. (2019, March 19). What Is Lint Code? And Why Is Linting Important? Perforce Software. https://www.perforce.com/blog/qac/what-lint-code-and-why-linting-important

Hartikainen, J. (2015, March 15). A Comparison of JavaScript Linting Tools - SitePoint. Sitepoint. https://www.sitepoint.com/comparison-javascript-linting-tools/

Slant. (2021, March 14). Slant - 6 Best JavaScript linting tools as of 2021. https://www.slant.co/topics/2411/%7Ebest-javascript-linting-tools
