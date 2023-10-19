# Process
### 📆 18 oktober 2023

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

Bij het popup venster als je op de infoknop klikt staan er nu ook 3 aanbevolen boeken eronder. Deze heb ik in hetzelfde popup element gezet en met `flex` naast elkaar gezet.
Op een klein scherm kan je door deze 3 boeken horizontaal scrollen zodat het popup venster niet de hele pagina in beslag neemt. Dit heb ik gedaan met `overflow: scroll;`.

![Schermafbeelding 2023-10-19 091911](https://github.com/Annevd/all-human-accessible-website/assets/144004647/237314c7-1c3c-4c60-afcc-db5c9d02d39c)
![Schermafbeelding 2023-10-19 091931](https://github.com/Annevd/all-human-accessible-website/assets/144004647/54e5c200-e3e2-4f4b-aaa0-bd799e963948)

Daarnaast kan je nu op de boekcover klikken om doorgeleid te worden naar de pagina om het boek weer uit te lenen. Dit heb ik gedaan door om de `<img>` een `<a>` element te zetten: `<a href="oba.nl"><img src="" alt=""></a>`.
