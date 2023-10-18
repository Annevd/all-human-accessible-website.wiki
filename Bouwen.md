# Process
### 18 oktober 2023

Voor deze verbeterde toegankelijke website ben ik met de feedback en toegankelijkheidspunten in gedachten begonnen met het opnieuw schrijven van de code. Dingen die beter konden of onnodig waren heb ik zoveel mogelijk verbeterd en veranderd. Ook heb ik verschillende dingen toegevoegd.

Ik ben weer mobile-first begonnen en heb dezelfde lay-out voor mobiel aangehouden met `display:flex;` en `flex-direction: column;`
De media-query om de boekenlijst naast elkaar te zetten in plaats van onder elkaar heb ik nu iets verkleind zodat het eerder al naast elkaar komt.
```CSS
@media (min-width: 47rem) {
```
Op basis van de feedback van de opdrachtgever en de testresultaten heb ik de rode kleur naar een iets donkerdere rood veranderd, namelijk `#EB0000`. Met een contrast ratio van [4.63:1](https://webaim.org/resources/contrastchecker/?fcolor=EB0000&bcolor=FFFFFF) in combinatie met wit voldoet deze kleur nu wel aan de minimale contrast eisen.

Ook heb ik de infoknop een box-shadow gegeven zodat deze goed zichtbaar is op de achtergrond.
```CSS
box-shadow: 3px 3px 2px rgb(187, 187, 187);
```
![Schermafbeelding 2023-10-18 175810](https://github.com/Annevd/all-human-accessible-website/assets/144004647/179ad748-0e7e-49a3-a602-282a332d8a66)




- nieuw popup venster
- je kan op boeken klikken
- infoknop heeft box-shadow
- naamgeving aanbevolen activiteiten veranderd