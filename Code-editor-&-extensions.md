# Code editor & extensions:

## Code editor:

Aan het begin van het project gebruikte ik Brackets als code-editor. Dit was een vertrouwd en simpel programma om mee te werken. Tijdens de eerste weken van project merkte ik toch dat ik niet alles kon met Brackets. Er miste een aantal extensions en het werken met Brackets ging niet altijd meer even soepel. Vervolgens ben ik gaan kijken naar verschillende code editors en kwam ik bij Visual studio code uit. Ik deed hier wat onderzoek naar en dit leek bij een goede code editor.

## Waarom overstappen naar visual studio code

Vs code is nog steeds makkelijk te gebruiken, maar bevat veel meer features dan Brackets. 

**Handige functies waarover Vs code beschikt:**
* Je kunt gemakkelijk debuggen en bouwen.
* Je kunt het je eigen "app" maken en helemaal stijlen zoals je dat zelf wilt met een leuk thema.
* De extensions zijn makkelijker te installeren en sneller.
* Er zijn veel meer extensions aanwezig dan bij Brackets.
* Als je nieuw bent bij Vs code kun je makkelijk leren en zijn er verschillende tutorials aanwezig

## My rules

```
"eslintConfig": {
  "env": {
    "browser": true,
    "commonjs": true,
    "es6": true,
    "node": true
  },
  "extends": "eslint:recommended",
  "parserOptions": {
    "ecmaVersion": 2018
  },
  "rules": {
    "indent": [
      "error",
      "tab"
    ],
    "linebreak-style": [
      "error",
      "unix"
    ],
    "quotes": [
      "error",
      "single"
    ],
    "no-var": "error"
  }
},
"stylelint": {
  "extends": "stylelint-config-standard",
  "rules": {
    "indentation": "tab",
    "number-leading-zero": "never",
    "no-descending-specificity": null
  }
}
}
```