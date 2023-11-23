👋🏻 Welkom bij de wiki van de opdracht over Custom Properties

Voordat ik aan deze opdracht begon ben ik zorgvuldig de instructies en het artikel van CSS-tricks over Custom properties gaan lezen.
Toen heb ik de repository geforked en ben ik begonnen met coderen.

Ik heb besloten geen oude code te verbeteren, maar een nieuw stukje code te schrijven. Nu heb ik een header gemaakt met kleuren en navigatie items.

In de CSS maak ik gebruik van :root om het kleuren thema van onze living styleguide toe te passen.

```html

  /* Kleuren die vaker voorkomen op je website, handig om shortcuts te hebben */
:root {
    --primaireKleur: #ffffff;
    --hoverKleur: #46aa64;
    --secundaireKleur: #0a3250;
  }
```
Ik geef de kleuren niet de naam van de kleur zelf. Als je dit later naar een andere kleur veranderd en over nog de oude naam staat is dat erg lelijk en verwarrend. Dit gebruik je als volgt in je code:

```html
  .site-nav-grid {
    font-family: "AvantGardeGothicMedium";
    background-color: var(--secundaireKleur); /* hier is root van toepassing */
    color: var(--primaireKleur);
    height: 80px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    
}
```


