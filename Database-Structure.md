## De Database zelf

Voor dit project maak ik gebruik van MongoDB. MongoDB is een NoSQL database, dit houdt in dat niet gebasseerd is op een tabelstructuur. De files die gebruikt worden zijn van het format BSON (wat erg op JSON lijkt) (GeeksforGeeks, 2020). Deze manier van opslaan biedt veel vrijheid aan de gebruiker omdat hij zelf de structuur van de database kan bepalen.

<img src="images/db_structure.png" alt="De database structuur">

Een visuele representatie van de opbouw van mijn database.

## De documenten binnen de database

De documenten, de bovenste laag, in de database zijn als volgt opgebouwd:

```JS
username: {
    type: String,
    required: true,
  },
  platform: {
    type: String,
    required: true,
  },
  age: {
    type: String,
    required: true,
  },
  primary: {
    type: String,
    required: true,
  },
  secondary: {
    type: String,
    required: true,
  },
  perk1: {
    type: String,
    required: true,
  },
  perk2: {
    type: String,
    required: true,
  },
  perk3: {
    type: String,
    required: true,
  },
  operator: {
    type: String,
    required: true,
    }
```

## Bronnen

GeeksforGeeks. (2020, May 30). MongoDB : An introduction. https://www.geeksforgeeks.org/mongodb-an-introduction/
