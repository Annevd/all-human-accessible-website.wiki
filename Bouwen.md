# Conventies

Ik werk aan de hand van 5 gekozen code conventions uit [deze bron](https://google.github.io/styleguide/htmlcssguide.html). Daarnaast gebruik ik standaard een indentation van één tab.

## 3.1.4 Multimedia Fallback:

"For images that means use of meaningful alternative text (alt) and for video and audio transcripts and captions, if available."

![Schermafbeelding 2023-10-09 104836](https://github.com/Annevd/the-client-website/assets/144004647/d582627b-e5f8-43af-8e2a-9901ba980ff8)

## 3.2.1 General Formatting:

"Use a new line for every block, list, or table element, and indent every such child element."

![Schermafbeelding 2023-10-09 105127](https://github.com/Annevd/the-client-website/assets/144004647/e1cf6feb-094d-48dc-b33f-5aaa506b8a51)

## 3.2.3 HTML Quotation Marks:

"When quoting attributes values, use double quotation marks."

![Schermafbeelding 2023-10-09 104836](https://github.com/Annevd/the-client-website/assets/144004647/7e1fabf7-e897-4fba-8a07-c46a112952f7)

## 4.1.10 Leading 0's:

"Put 0s in front of values or lengths between -1 and 1."

![Schermafbeelding 2023-10-09 105525](https://github.com/Annevd/the-client-website/assets/144004647/37f1e9f2-cfe5-40e2-9de3-0c04aa4b2cc7)

## 4.2.6 Selector and Declaration Separation:

"Always start a new line for each selector and declaration."

![Schermafbeelding 2023-10-09 105725](https://github.com/Annevd/the-client-website/assets/144004647/0fa36650-7aef-487c-83e9-4e149caf994d)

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

### 📆 19 oktober 2023

Vandaag heb ik het contrast probleem voor de knoppen en tekst opgelost door het rood en de tekst kleur donkerder te maken.
Ook heb ik een popup venster gemaakt voor als je op de auteur klikt. Dit heb ik op de exact zelfde manier gedaan als het popup venster van de infoknop. Daarnaast heb ik deze link van de auteur en de boeken op de boekenlijst ook een hover gegeven.
```CSS
.book img:hover {
    translate: 0 -0.5rem;
}

.book a p:hover {
    text-decoration: underline;
}
```

### 📆 24 oktober 2023

Nadat bleek dat de gekregen navigatie van mijn pagina niet goed toegankelijk was, ben ik vandaag begonnen met het proberen om er zelf een te maken.
Ik heb gekozen voor een dropdown menu omdat deze ook op mobiel een stuk toegankelijker is. Dit heb ik gedaan door alle links en functionaliteiten zoals de zoekbalk en dark mode in de html te zetten en deze vervolgens te stylen met CSS en met JavaScript functioneel maken.

HTML:
```HTML
<header>
        <nav>
            <div class="dropdown">
                <button onclick="myFunction()" class='dropbtn bx bx-menu' role="navigation"></button>
                <div id="myDropdown" class="dropdown-content">

                    <form class="search">
                        <i class='bx bx-search icon'></i>
                        <input type="text" placeholder="Zoek...">
                    </form>

                    <a href="#"><i class='bx bx-home'></i>Welkom</a>
                    <a href="#"><i class='bx bx-list-ul'></i>Leeslijst</a>
                    <a href="#"><i class='bx bx-bar-chart-alt-2'></i>Uitleningen en verlengen</a>
                    <a href="#"><i class='bx bx-bell'></i>Uitleengeschiedenis</a>
                    <a href="#"><i class='bx bx-pie-chart-alt'></i>Betaalgeschiedenis</a>
                    <a href="#"><i class='bx bx-heart'></i>Reserveringen</a>
                    <a href="#"><i class='bx bx-wallet'></i>Desposito's</a>
                    <a href="#"><i class='bx bx-wallet'></i>Tellerstand abonnementen</a>

                    <div class="bottom-content">
                        <a href="#"><i class='bx bx-log-out'></i>Uitloggen</a>
                        <div class="mode">
                            <div class="sun-moon">
                                <i class='bx bx-moon icon moon'></i>
                                <i class='bx bx-sun icon sun'></i>
                            </div>
                            <p class="mode-text text">Dark mode</p>
        
                            <div class="toggle-switch">
                                <p class="switch"></p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <div class="person">
                <div class="img-text">
                    <p>Anne van Dijk</p>
                    <p> 5 jaar lid</p>
                </div>
                <img src="./images/foto-anne.jpg" alt="">
            </div>
        </nav>
    </header>
```
De belangrijkste CSS:
```CSS
 
  /* The container <div> - needed to position the dropdown content */
.dropdown {
    position: relative;
    display: inline-block;
}
  
  /* Dropdown Content (Hidden by Default) */
.dropdown-content {
    display: none;
    position: absolute;
    min-width: 160px;
    width: 100vw;
    background-color: white;
    z-index: 1;
    /* height: 100vh; */
    /*overflow: auto; */
    font-size: 1rem;
}

  /* Show the dropdown menu (use JS to add this class to the .dropdown-content container when the user clicks on the dropdown button) */
.show {
    display:block;
}
```

### 📆 26 oktober 2023

Door middel van ```position: fixed;``` op de ```<nav>``` staat de navigatie en het menu nu altijd vast op de pagina zodat als je scrollt, je nog steeds snel naar het menu kan gaan zonder naar boven te hoeven scrollen.

### 📆 28 oktober 2023

Ik wilde graag dat het dropdownmenu zo hoog was als mijn scherm dus had ik ```height: 100vh;``` gebruikt. Omdat ik geen rekening had gehouden met de navigatiebar was 100vh nog hoger dan mijn scherm. Dit heb ik opgelost door de hoogte van mijn navigatiebar van de 100vh af te halen d.m.v ```height: calc(100vh - 4rem);```. Nu is het menu mooi net zo hoog als het scherm en kan je door ```overflow: scroll;``` scrollen als er te weinig ruimte is.
