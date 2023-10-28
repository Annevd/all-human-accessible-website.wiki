### 🗓️ 19 oktober 2023

Na het toevoegen en veranderen van heel veel HTML en CSS heb ik opnieuw mijn website getest met Lighthouse.
Eerdere problemen zoals contrast en lists die niet in een `<ul>` zaten heb ik opgelost. Dit keer scoorde mijn website 100!

![Schermafbeelding 2023-10-19 135119](https://github.com/Annevd/all-human-accessible-website/assets/144004647/d7451c67-268f-4f14-a933-9a87e2ce3ef0)

Ook heb ik mijn website opnieuw door de HTML validator laten checken en ook hier heb ik alle vorige problemen opgelost.

![Schermafbeelding 2023-10-19 115535](https://github.com/Annevd/all-human-accessible-website/assets/144004647/90e95137-f664-4ad7-b0ee-94a5514aa15c)

Dit betekent natuurlijk niet gelijk dat mijn website toegankelijk is. Nog lang niet daarentegen.
Bij het tabben door de navigatie verdwijnt de tekst omdat de content buiten de sidebar uitsteekt. Ook kan je niet op de uitklapknop focussen en dus ook niet uitklappen. Daarnaast als je uit een popup venster tabt, begin je weer helemaal aan het begin van de navigatie. Dit kan dus nog beter.

Ook met een screenreader loopt nog niet alles soepel.
Bijvoorbeeld als je de popup vensters opent, begint de screenreader eerst met lezen door de navigatie heen, voordat het de tekst in het popup venster voorleest. Ook leest het de kopjes (h2, h3) eerder voor dan de koppeling van het boek waardoor je naar de boekpagina komt.

### 🗓️ 24 oktober 2023

Na het maken van een nieuwe navigatie ben ik weer opnieuw toegankelijkheidstests gaan doen. De lighthouse test geeft weer 100% aan. Over het algemeen gingen de handmatige tests niet super slecht, maar er zijn nog een aantal problemen.

**Problemen:**

* Als je op de zoekbalk binnen het menu klikt, sluit het menu. Hetzelfde voor de dark mode knop.

**Screenreader test:**
* Op automatische modus leest het niet het menu knopje voor.
* Op automatische modus gaat het niet automatisch door het dropdownmenu heen.
* Bij het handmatig tabben met een screenreader wordt niet automatisch het menu afgesloten.
* Bij het voorlezen van de boekenlijst wordt er nu voorgelezen: "uitleenpagina, afbeelding", dit is nog onduidelijk.
* Na het klikken op de infoknop stop het met automatisch voorlezen van de pagina. Je kan handmatig tabben op de links, maar de tekst wordt niet voorgelezen.
* Bij de knop om het popupvenster te sluiten las het "close, maal" voor, omdat voor het kruisje een &times; wordt gebruikt.

**Keyboard test:**
* Als je buiten het menu tabt, sluit het menu niet automatisch.
* Je kan niet focussen op dark mode.
* Als je uit het popupvenster gaat, begin je weer opnieuw bij de navigatie.
* Je kan niet automatisch door het dropwdownmenu heen, je moet er eerst op klikken.

### 🗓️ 26 oktober 2023

> * Op automatische modus leest het niet het menu knopje voor.

Opgelost door ```aria-label="navigation"``` Op de button te zetten.

### 🗓️ 28 oktober 2023


> * Als je op de zoekbalk binnen het menu klikt, sluit het menu. Hetzelfde voor de dark mode knop.

Opgelost met JavaScript: 
```JavaScript
document.getElementById("myDropdown").addEventListener("click",
function(e) {
e.stopPropagation();
});
```


> * Je kan niet focussen op dark mode.

Opgelost door het ```<p>``` element met de switch te veranderen naar een ```<input>``` element met ```type="checkbox"```. Als je deze nu focust en op spatie drukt, veranderd hij naar dark mode.


> * Bij de knop om het popupvenster te sluiten las het "close, maal" voor, omdat voor het kruisje een &times; wordt gebruikt.

Opgelost door ```aria-hidden: true;``` bij het element te zetten. Het leest nu alleen "close".

## Issues

Ik heb een groot deel van de [issues](https://github.com/Annevd/all-human-accessible-website/issues?q=is%3Aissue+is%3Aclosed) geclosed met een comment erbij.

![Schermafbeelding 2023-10-19 142026](https://github.com/Annevd/all-human-accessible-website/assets/144004647/f1be2a9e-841d-464c-a872-c4bc696b7632)


