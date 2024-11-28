## Wat is het, wat doet het en hoe ben ik erop gekomen.
Tijdens het maken van de "Rocket Launch Map" liep ik tegen een probleem aan, oké ik liep tegen meerdere problemen aan. Al gaan we hier wat dieper op in. Het probleem was dat wanneer er bijvoorbeeld een lancering in Nieuw-Zeeland is de tooltip buiten de viewport valt, aangezien deze rechts van de muis wordt getoond. In eerste instantie niet zo leek het wel goed te doen en kwam ik met het volgende:

***

Deze functie zorgt ervoor dat de tooltip binnen de zichtbare grenzen van het browservenster wordt weergegeven (ik heb het als een lijst gemaakt in GitHub anders staat alles aan elkaar):

* function adjustTooltipPosition(x, y, tooltipWidth, tooltipHeight) {
* const windowWidth = window.innerWidth;
* const windowHeight = window.innerHeight;

Controleert of de tooltip buiten de rechterrand van de viewport valt, als dat zo is wordt hij naar links verplaatst. 
En er word gekeken of de tooltip van de linkerrand van de viewport valt als dat zo is, 
verplaatst hij de tooltip naar rechts. Hetzelfde heb ik toegepast voor de y as.

 *  if (x + tooltipWidth > windowWidth) {
 *  x = windowWidth - tooltipWidth - 10; 
 *   }
 * if (x < 0) {
 *  x = 10; 
 * }

 * if (y + tooltipHeight > windowHeight) {
 * y = windowHeight - tooltipHeight - 10; 
 * }
 * if (y < 0) {
 * y = 10; 
 * }

 * return { x, y };
 * }

***

En ja het werkt wel alleen niet helemaal. Aangezien ik data van een API gebruik is deze data dynamisch (dynamisch een belangrijk woord). Ik heb iets nodig dat het positioneren van de tooltip kan bepalen afhankelijk van de positie en de veranderende data erin? Wat heb ik hiervoor nodig?

Een dynamisch element, wat zoek ik op in Google: "variable positioning elements javascript" want dynamisch was iets waar ik nog niet op gekomen. Het eerste wat ik vond was al 13 jaar oud dat wordt hem niet, het tweede was: 
https://developer.mozilla.org/en-US/docs/Web/API/Document/elementsFromPoint

elementsFromPoint() Wat het doet hij geeft een array van alle elementen op de opgegeven coördinaten (ten opzichte van de viewport). Heb ik zelf niet zoveel aan. Ik heb iets nodig dat de grootte van een element en de positie ervan ten opzichte van de viewport kan geven.

***

Een veranderend element, een dynamisch element! Ik ga opzoek naar dynamische elementen: "dynamic positioning elements javascript"
Ik kom op: https://stackoverflow.com/questions/32516488/set-position-of-div-dynamically
Dit heeft te maken met positie verandering afhankelijk van de resultaten. Dit was al iets dat met getBoundingClientRect() werd opgelost al was het nog niet duidelijk voor mij hoe dit werd toegepast in de code.
Daarna dacht ik, ik doe veelte moeilijk zoek gewoon op: "tooltip goes off screen".

Waar ik vervolgens dit vond: https://stackoverflow.com/questions/50970336/prevent-css-tooltip-from-going-out-of-page-window

Ook hier werd getBoundingClientRect() gebruikt om het probleem op te lossen, nu dacht ik dit is iets dat ik waarschijnlijk ga gebruiken.
Hier zat wel een stukje uitleg bij:

Gebruik de methode .getBoundingClientRect() om de positie en grootte van de tooltip te bepalen. 

Dat is wat ik ongeveer nodig heb? Ik wist nog niet of .getBoundingClientRect() dynamisch en ging ik verder met: "getBoundingClientRect()"

Met gevonden link: https://developer.mozilla.org/en-US/docs/Web/API/Element/getBoundingClientRect

De methode Element.getBoundingClientRect() geeft een DOMRect-object dat informatie geeft over de grootte van een element en de positie ervan ten opzichte van de viewport. 
.getBoundingClientRect() kan ik beter zien als in een element die dynamische data verwerkt. In mijn geval haalt hij dynamische grootte en positie van de tooltip op. 

.getBoundingClientRect() geeft acht eigenschappen: links, boven, rechts, onder, x, y, breedte, hoogte.

* {
* x: <distance from viewport's left edge>,
*  y: <distance from viewport's top edge>,
* width: <element's width>,
* height: <element's height>,
* top: <distance from top edge of viewport>,
* bottom: <distance from bottom edge of viewport>,
* left: <distance from left edge of viewport>,
* right: <distance from right edge of viewport>
* }

***

Dit is hoe ik .getBoundingClientRect() heb toegepast (dit sluit direct aan op de code van eerder met de x en y as):

* $: if (showTooltipFlag && tooltipData) {
* const tooltipElement = document.querySelector(".tooltip"); 
* let tooltipRect;
* if (tooltipElement) {
* tooltipRect = tooltipElement.getBoundingClientRect();
* } else {
* tooltipRect = { width: 300, height: 100 };  

* const tooltipWidth = tooltipRect.width;
* const tooltipHeight = tooltipRect.height;

* adjustedTooltipPosition = adjustTooltipPosition(
* tooltipPosition.x,
* tooltipPosition.y,
* tooltipWidth,
* tooltipHeight
* );

Dit is wat er in de bovenstaande code gebeurt.

$: if (showTooltipFlag && tooltipData) { 
$ duidt reactieve aan, deze code in dit blok wordt dus automatisch opnieuw uitgevoerd wanneer de reactieve variabelen als 
showTooltipFlag of tooltipData veranderen.

$: if (showTooltipFlag && tooltipData) {
$ duidt reactief aan, deze code in dit blok wordt dust automatisch opnieuw uitgevoerd wanneer de reactieve variabelen namelijk showTooltipFlag of tooltipData veranderen.

const tooltipElement = document.querySelector(".tooltip");
Zoekt de tooltip op de pagina, zodat we de grootte en positie ervan kunnen achterhalen.

* if (tooltipElement) {
 * tooltipRect = tooltipElement.getBoundingClientRect();
Geeft informatie over de afmetingen van het element en de positie ten opzichte van de viewport. 
Dit zorgt ervoor dat de grootte van de tooltip dynamisch wordt berekend, zelfs als de inhoud erin verandert 
(bijvoorbeeld langere tekst).

* const tooltipWidth = tooltipRect.width;
* const tooltipHeight = tooltipRect.height;
wordt doorgegeven aan de functie AdjustTooltipPosition.
AdjustTooltipPosition zorgt ervoor dat de tooltip binnen de viewport blijft.
Elke keer dat showTooltipFlag of tooltipData verandert, wordt dit opnieuw uitgevoerd, waarbij de afmetingen en positie van de tooltip 
opnieuw worden berekend. Dat dan weer zorgt dat de tooltip altijd volledig zichtbaar is.

tooltipRect staan afmetingen en positie van het tooltip-element in. Met deze afmetingen word er bepaalt of de tooltip binnen de viewport van de browser past. Past het, niks aan de hand past het niet dan wordt de tooltip verplaatst door de code van eerder over x en y as toe te passen.

En dat is het hele verhaal zo punctueel als ik het maar kan bedenken.
