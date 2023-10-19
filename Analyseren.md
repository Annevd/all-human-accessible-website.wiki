### 📆 16 oktober 2023

In de analysefase inventariseer je wat er moet gebeuren om een taak uit te voeren en formuleer je een aantal uitgangspunten waar je ontwerp aan moet voldoen.
In de vorige sprint heb ik een opdracht voor een opdrachtgever ontworpen en gemaakt. Na 3 weken heb ik tijdens de sprint-review mijn opdracht laten zien en feedback gekregen. Deze sprint ga ik verder met de opdracht en de feedback verwerken. Ook ligt de focus dit keer op toegankelijkheid en ga ik daar ook extra op letten.

# Sprint review bespreken

Om te beginnen hebben wij als groep met iedereen van OBA de sprint review van donderdag 12 oktober besproken.
We hebben elkaars feedback doorgenomen en uitgewisseld en besproken hoe we verder gaan deze sprint. We hebben nog eens de opdracht doorgenomen en de user story in de To Do lijst bijgewerkt met de extra functies om verder aan te werken. Omdat ik nog aardig wat feedback had gekregen ga ik verder werken met de feedback en toegankelijkheid en niet aan een nieuwe user story beginnen. De feedback heb ik in de issues van deze repository gezet.

### 📆 17 oktober 2023
# Lighthouse test

## **Resultaten:**

![Schermafbeelding 2023-10-17 121948](https://github.com/Annevd/all-human-accessible-website/assets/144004647/610d2f67-5626-4735-8c9e-f48afb84e95a)

## **Problemen:**

* Background and foreground colors do not have a sufficient contrast ratio.

Doormiddel van de A11Y project checklist ben ik mijn website gaan controleren op kleurencontrast.

![Schermafbeelding 2023-10-18 105039](https://github.com/Annevd/all-human-accessible-website/assets/144004647/355e90fe-a56a-4681-8a59-659c0f7d3c7a)

Voor grote tekst is het contrast overal hoog genoeg. Bij kleine en normale tekst daarentegen voldoet het contrast niet aan de eisen.
Het contrast van de kleine grijze tekst van de auteurs op de lichtgrijze achtergrond is niet hoog genoeg. Om dit op te lossen zou je zwarte tekst kunnen gebruiken of een donkerdere grijs.

![Schermafbeelding 2023-10-18 104101](https://github.com/Annevd/all-human-accessible-website/assets/144004647/8944fc12-440d-4dc6-9ca5-c7c8a62eec44)

Zoals te zien op de color contrast analyzer heeft de witte tekst op de rode filter buttons niet een hoog genoeg contrast. Om dit op te lossen kan de rode kleur iets donkerder gemaakt worden. Dit geldt overigens voor álle elementen die deze combinatie van rood en wit gebruiken.

![Schermafbeelding 2023-10-18 110428](https://github.com/Annevd/all-human-accessible-website/assets/144004647/1f4d8614-04e5-416f-b2a0-bc803661aaa2)

Het contrast hierboven gaat over het contrast tussen de rode achtergrond van de filterknoppen en de achtergrond van de body. Voor tekst zou dit dus niet voldoen aan de eisen maar omdat niet-tekstuele content is voldoet het wel. Hetzelfde geldt voor de infoknop onder de boeken.


* Lists do not contain only `<li>` elements and script supporting elements (`<script>` and `<template>`).
* List items (`<li>`) are not contained within `<ul>`, `<ol>` or `<menu>` parent elements.

Voor deze problemen heb ik ook weer issues aangemaakt om mee te nemen in mijn nieuwe versie.

# Handmatige tests

## **Keyboard:**

Bij het tabben door mijn website ondervind ik al gelijk een aantal problemen. Ten eerste kan je niet focussen op de button om de navigatie uit te klappen. Daarnaast als je door de linkjes in de navigatie heen tabt in de ingeklapte state verdwijnt de tekst en kan je niet meer zien waar je op focust.
Eenmaal op de `<main>` aangekomen werkt het tabben overigens wel goed. Je kan focussen op elke button. Ook als je op de infoknop klikt en je bij het popup venster komt, kan je met tab focussen op het kruisje om deze weer weg te klikken en om door te gaan waar je gebleven was.

## **Screenreader:**

Bij de screenreader test ging het meeste wel goed. Het ging eerst langs alle koppelingen in de navigatie en daarna naar de `<main>` . Bij de zoekbalk word er "zoeken, bewerken" gezegd, het lijkt mij duidelijk dat je hier iets kan opzoeken en dat het niet vereist is. Daarna leest de verteller de filter knoppen voor als "knop, afgelopen week". Vervolgens leest het de alt tekst voor van de boekfoto die in dit geval "uitleenpagina boek" heet om duidelijk te maken dat er een foto van het boek staat en dat je naar de uitleenpagina van dat boek gaat als je er op klikt. Dan leest het de titel voor, de auteur en tot slot de koppeling van de infoknop. Dit doet de verteller voor elk boek die er staat.

Iets wat beter kon bij de aanbevolen activiteiten zijn de alt teksten van de foto's. Ik heb bevonden dat deze eigenlijk helemaal niet nodig zijn en dat ik ze beter leeg kan laten omdat de foto's er alleen voor de sier staan.

## **Interactive elements:**

Alle knoppen en links hebben een hover om duidelijk te maken dat het klikbaar is.

## **Headings & Landmarks:**

De pagina heeft een goede semantische HTML structuur. Er wordt maar één keer gebruik gemaakt van een `<h1>` element en de overige headings zoals `<h2>` en `<h3>` staan op de goede volgorde. Ook heeft deze website een `<nav>`, een `<main>`, `<section>`s en `<articles>`.

Ook voor deze tests heb ik de nodige issues aangemaakt.