## Wat is het, wat doet het en hoe ben ik erop gekomen.
Tijdens het maken van de "Rocket Launch Map" liep ik tegen een probleem aan, oké ik liep tegen meerdere problemen aan. Al gaan we hier wat dieper op in. Het probleem was dat wanneer er bijvoorbeeld een lancering in Nieuw-Zeeland is de tooltip buiten de viewport valt, aangezien deze rechts van de muis wordt getoond. In eerste instantie niet zo leek het wel goed te doen en kwam ik met het volgende:

***

Deze functie zorgt ervoor dat de tooltip binnen de zichtbare grenzen van het browservenster wordt weergegeven.

function adjustTooltipPosition(x, y, tooltipWidth, tooltipHeight) {
const windowWidth = window.innerWidth;
const windowHeight = window.innerHeight;

***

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

En ja het werkt wel alleen niet helemaal. Aangezien ik data van een API gebruik is deze dynamisch (dynamisch een belangrijk woord). Ik heb iets nodig dat het positioneren van de tooltip kan bepalen met veranderende data erin? Waar ga je dan naar op zoek? 

Een dynamisch element wat zoek ik op in Google: "variable positioning elements javascript" want dynamisch was iets waar ik nog niet op gekomen. Het eerste wat ik vond was: https://developer.mozilla.org/en-US/docs/Web/API/Document/elementsFromPoint

Wat het doet hij geeft een array van alle elementen op de opgegeven coördinaten (ten opzichte van de viewport). Gaat de goede kanten op maar is het niet. Ik heb iets nodig dat de grootte van een element en de positie ervan ten opzichte van de viewport kan geven.