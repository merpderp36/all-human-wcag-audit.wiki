![image](https://user-images.githubusercontent.com/112861016/199956521-6642be07-e549-48ed-81e6-bae01eb3d9c4.png)

Omdat de site erg simpel maar overzichtelijk in elkaar zit gaf de lighthouse audit het 100%. Het zwart op wit is duidelijk te lezen, maar je kan ook erg gemakkelijk andere themas aanzetten die mogelijk beter voor je werken, hetzelfde verhaal dat het heel makkelijk is om je lettertype te vergroten en verkleinen als dat nodig is. Ik heb mogelijk een iets te goede/simpele site uitgekozen.

**Handmatig testen**

_Checklist_
* Use plain language and avoid figures of speech, idioms, and complicated metaphors: Hoewel dit niet het geval is met sommige verhalen/titels zodra je dieper de site ingaat, is de homepagina erg duidelijk in hun taalgebruik. Movies gaat naar de lijst met fanfiction over movies, games naar fanfictions over games, zelfde verhaal met de updates en beschrijvingen die verder op de homepagina staan.
* Make sure that button, a, and label element content is unique and descriptive: Hoewel het voor veel gebruikers wel duidelijk is dat de tekst met de >> ervoor de links zijn bijvoorbeeld, hadden ze zit iets duidelijker kunnen maken op de homepagina. Op de overview paginas zijn de links wel netjes onderstreept en krijgen een rode achtergrond met witte letters als je eroverheen hovert. De buttons op individuele paginas van verhalen zijn wel vrij duidelijk buttons.
* Terms like “click here” and “read more” do not provide any context. Some people navigate using a list of all buttons or links on a page or view. When using this mode, the terms indicate what will happen if navigated to or activated.
Ook hier zijn ze vrij duidelijk mee, in hoeverre er "click here"s en "read more"s zijn.


* Validate your HTML: Woeps, er duiken problemen op, al moet ik zeggen dat het voornamelijk "dit hoef je er niet in te zetten, het doet niets"-problemen zijn.
* Use a lang attribute on the html element: yep, de site is in het engels en heeft keurig een lang attribute voor de taal.
* Provide a unique title for each page or view: Jep, hebben allemaal een duidelijke titel!
* Ensure that viewport zoom is not disabled: It is not. It works just fine.
* Use landmark elements to indicate important content regions: Het is niet extreem, je hebt keurig alle tags en fandom info in een blokje met een border staan, de titel is in het midden outlined en groter dan de rest van de tekst etc, samenvatting is anders outlined dan de rest van de tekst?
* Ensure a linear content flow: Lijkt volledig goed te gaan van wat ik van dit punt begrijp?
* Avoid using the autofocus attribute: Ook hier gaat het weer helemaal goed.
* Allow extending session timeouts: geen probleem! Niet alleen qua ingelogd blijven, maar tenzij je browser crasht etc, staat je pagina nog precies hetzelfde zoals je hem eerder had gebruikt.
* Remove title attribute tooltips: i mean ik zag ze niet?


* Make sure there is a visible focus style for interactive elements that are navigated to via keyboard input: bij de overview paginas krijgt de geselecteerde link een helaas erg vage border om zich heen.
* Check to see that keyboard focus order matches the visual layout: Yep, volgt wel een logische volgorde als je er bijvoorbeeld doorheen tabt.
* Remove invisible focusable elements: Yep, kan inderdaad niet

* Make sure that all img elements have an alt attribute: Dit helaas iets waar de uploader van de fanfiction/fanart zelf verantwoordelijk voor is als ze een foto toe besluiten te voegen. Dus technisch gezien, als de uploader het toevoegd heeft het een alt, maar het is niet de schuld van de programmeurs dat veel foto's het niet hebben
* Make sure that decorative images use null alt (empty) attribute values: Helaas. Wordt niet automatisch leeg toegevoegd als men een foto zonder alt toevoegd.
* Provide a text alternative for complex images such as charts, graphs, and maps: De site zelf gebruikt amper andere dingen dan gewoon tekst. De text alternative is helaas weer in de handen van de schrijver van de fanfiction/fanart poster zelf. Daardoor zelden een alternatief.
* For images containing text, make sure the alt description includes the image's text: Once again: De site zelf doet dit keurig, maar het probleem zit hem in het feit dat de meeste van de foto's worden gepost door de makers die die moeite niet doen of niet snappen hoe het moet.

* Use heading elements to introduce content: They sure do.
* Use only one h1 element per page or view: Yep!
* Heading elements should be written in a logical sequence: This is going well, they sure are!
* Don't skip heading levels: Hoewel de H1 op mystrieuze wijze is verdwenen is het keurig op volgorde verder!

* Use list elements (ol, ul, and dl elements) for list content: They sure do!

* Use the a element for links: Yep!
* Ensure that links are recognizable as links: zijn de links naar tags onderlijnd? Ja. Is het nogal subtiel gedaan? Ook ja. Toegevoegde links in summaries en de fanfiction zelf daarentegen krijgen een minder subtiele onderlijning. Ook veranderen de tag-links van kleur als je eroverheen hovert.
* Ensure that controls have :focus states: Ik kan dit helaas niet vinden in de code?
* Use the button element for buttons: they sure use those!
* Provide a skip link and make sure that it is visible when focused: Lijken ze inderdaad te gebruiken!
* Identify links that open in a new tab or window: Ah... Dat doen ze technisch gezien allemaal, alleen de buttons worden gebruikt voor het openen van dingen op dezelfde pagina.

* Use the table element to describe tabular data: Geen tabellen
* Use the th element for table headers (with appropriate scope attributes): Geen tabellen

* Use the caption element to provide a title for the table: Geen tabellen

* All inputs in a form are associated with a corresponding label element: Yep
* Use fieldset and legend elements where appropriate: lijkt niet zo te zijn, al snap ik niet 
* Inputs use autocomplete where appropriate: They sure do.
* Make sure that form input errors are displayed in list above the form after submission: Jep!
* Associate input error messaging with the input it corresponds to: Doen ze ook goed
* Make sure that error, warning, and success states are not visually communicated by just color: Nope, staat keurig uitgelegd, in een boze kleur

* Make sure that media does not autoplay: Nope, je moet zelf beslissing of je op play wil klikken of niet
* Ensure that media controls use appropriate markup: Yep
* Check to see that all media can be paused: Yep!

* Confirm the presence of captions: Ik ben nog nooit videos tegengekomen op deze site, maar aangezien dit weer iets is waar de uploader van de video zelf verantwoordelijk voor zou zijn gok ik op een nee.
* Remove seizure triggers: Weer de verantwoordelijkheid van de uploader helaas.

* Confirm that transcripts are available: weer het probleem dat de audio bestanden weer iets is waar de uploader verantwoordelijk voor is. Nou zijn veel van deze audio bestanden podcast achtige versies van een al bestaande fanfiction dus vaak is er technisch gezien een transcript voor.

* Check your content in specialized browsing modes: Blijft hetzelfde, wel makkelijk aan te passen op de website zelf (zodat als je op meerdere apparaten bent ingelogd je altijd je preference aan hebt)
* Increase text size to 200%: Werkt nog keurig!
* Double-check that good proximity between content is maintained: Yep, prima
* Make sure color isn't the only way information is conveyed: Alles is zwart wit met een klein beetje rood hier en daar
* Make sure instructions are not visual or audio-only: Haas alles is alleen maar tekst
* Use a simple, straightforward, and consistent layout: this may be the straightforwardest a site can be.

* Ensure animations are subtle and do not flash too much: van de site zelf zit dit allemaal goed, again, uploaders zijn hier de schuldigen in als ze te veel flashen.
* Provide a mechanism to pause background video: er zijn geen background videos om te pauzeren
* Make sure all animation obeys the prefers-reduced-motion media query: Yep

* Check the contrast for all normal-sized text: Yep, zwart/wit is erg duidelijk
* Check the contrast for all large-sized text: Yep, zwart/wit is erg duidelijk
* Check the contrast for all icons: Yep, de rood/wit is erg duidelijk
* Check the contrast of borders for input elements (text input, radio buttons, checkboxes, etc.): Yep, zwart/wit is erg duidelijk
* Check text that overlaps images or video: Geen overlappende tekst op de site dusssss....
* Check custom ::selection colors: De automatische blauw/wit, erg duidelijk dus.

* Check that the site can be rotated to any orientation: It sure can
* Remove horizontal scrolling: Yep! Hele goeie mobiele site
* Ensure that button and link icons can be activated with ease: Yep
* Ensure sufficient space between interactive items in order to provide a scroll area: There sure is!

_Handmatig_

Grootste deel is hiervoor al besproken. Je kan vrijwel alles bereiken door er vrolijk heen te tabben.
Met de screenreader is het duidelijk wat je aan het selecteren bent? Voorlezen lijkt ie niet te doen though helaas (of ik ben gewoon te slecht met said screenreader, eerste keer dat ik hem gebruik...)

Ik weet niet wat er verder nog valt toe te voegen, alles over de tekst en de interactieve links etc heb ik al behandeld in het deel met de checklist?

