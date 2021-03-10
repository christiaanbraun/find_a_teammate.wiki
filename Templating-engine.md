## Wat is het?

Een templating engine helpt je bij het ontwikkelen van paginas met dynamische data. Je kunt data uit een database inladen in een HTML pagina doormiddel van een templating engine.

## Mijn keuze

Voor de keuze van een template engine hebben we drie aanraders gekregen. Even een korte indruk van deze en mijn uiteindelijke keuze.

### PUG

PUG lijkt totaal niet op HTML en geeft mij een onoverzichtelijke indruk. Voor mijn eerste keer wil ik graag een simpele templating engine die lijkt op iets wat ik al ken.

Code voorbeeld:

```JS
var user = { description: 'foo bar baz' }
var authorised = false
#user
    if user.description
        h2.green Description
        p.description= user.description
    else if authorised
        h2.blue Description
        p.description.
             User has no description,
             why not add one...
    else
        h2.red Description
        p.description User has no description
```

Code van A. Monus (2019).

### EJS

De EJS templating engine trekt mij het meeste, het lijkt mij de simpleste en goed voor een beginner als ik. De andere support paginas zijn onoverzichtelijker en ik verwacht deze veel te gaan gebruiken. De syntax van EJS is te vergelijken met HTML en daarom lijkt het de perfecte templating engine voor mij.

### Handlebars

Handlebars lijkt mij ingewikkeld als ik naar code voorbeelden kijk. Dus kom ik terug op mijn eerdere argument dat ik iets semi-bekends wil gebruiken.

# Bronnen

Monus, A. (2019, February 9). 7 JavaScript Templating Engines with Code Examples - Developer Drive. Web Development Blog, News and Tutorials | DeveloperDrive.Com. https://www.developerdrive.com/best-javascript-templating-engines/

https://pugjs.org/api/reference.html

https://ejs.co/#promo

https://handlebarsjs.com/guide/#what-is-handlebars
