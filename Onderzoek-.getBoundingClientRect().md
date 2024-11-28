## Wat is het, wat doet het en hoe ben ik erop gekomen.
Tijdens het maken van de "Rocket Launch Map" liep ik tegen een probleem aan, oké ik liep tegen meerdere problemen aan. Al gaan we hier wat dieper op in. Het probleem was dat wanneer er bijvoorbeeld een lancering in Nieuw-Zeeland is de tooltip buiten de viewport valt, aangezien deze rechts van de muis wordt getoond. In eerste instantie niet zo leek het wel goed te doen en kwam ik met het volgende:

***

Deze functie zorgt ervoor dat de tooltip binnen de zichtbare grenzen van het browservenster wordt weergegeven.

function adjustTooltipPosition(x, y, tooltipWidth, tooltipHeight) {
const windowWidth = window.innerWidth;
const windowHeight = window.innerHeight;

Controleert of de tooltip buiten de rechterrand van de viewport valt, als dat zo is wordt hij naar links verplaatst. 
En er word gekeken of de tooltip van de linkerrand van de viewport valt als dat zo is, 
verplaatst hij de tooltip naar rechts. Hetzelfde heb ik toegepast voor de y as.

  if (x + tooltipWidth > windowWidth) {
  x = windowWidth - tooltipWidth - 10; 
  }
  if (x < 0) {
  x = 10; 
  }

  if (y + tooltipHeight > windowHeight) {
  y = windowHeight - tooltipHeight - 10; 
  }
  if (y < 0) {
  y = 10; 
  }

  return { x, y };
}

***

En ja het werkt wel alleen niet helemaal. Aangezien ik data van een API gebruik is deze data dynamisch (dynamisch een belangrijk woord). Ik heb iets nodig dat het positioneren van de tooltip kan bepalen afhankelijk van de positie en de veranderende data erin? Wat heb ik hiervoor nodig?

Een dynamisch element, wat zoek ik op in Google: "variable positioning elements javascript" want dynamisch was iets waar ik nog niet op gekomen. Het eerste wat ik vond was al 13 jaar oud dat wordt hem niet, het tweede was: 
https://developer.mozilla.org/en-US/docs/Web/API/Document/elementsFromPoint

elementsFromPoint() Wat het doet hij geeft een array van alle elementen op de opgegeven coördinaten (ten opzichte van de viewport). Heb ik zelf niet zoveel aan. Ik heb iets nodig dat de grootte van een element en de positie ervan ten opzichte van de viewport kan geven.

Een veranderend element, een dynamisch element! Ik ga opzoek naar dynamische elementen: "dynamic positioning elements javascript"
Ik kom op: https://stackoverflow.com/questions/32516488/set-position-of-div-dynamically
Dit heeft te maken met positie verandering afhankelijk van de resultaten. Dit was al iets dat met getBoundingClientRect() werd opgelost al was dit nog niet duidelijk genoeg voor mij.  
Daarna dacht ik, ik doe veelte moeilijk zoek gewoon op: "tooltip goes off screen".

Hier kwam ik op: https://stackoverflow.com/questions/50970336/prevent-css-tooltip-from-going-out-of-page-window

Hier kwam ik weer getBoundingClientRect() tegen al dan wel met uitleg:

Use the .getBoundingClientRect() method to easily get the position and size of the tooltip,

Volgende zoekopdracht werd: "size of element and position relative to the viewport element javascript"