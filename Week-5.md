Doordat mijn API zeer up to date is veranderd de kaart elke dag. Wat echt top is ben ik er achter gekomen dat wanneer er een lancering in New Zeeland plaatsvindt (echt op de rand van de viewport. Verdwijnt de tooltip buiten het scherm de tooltip moet zich herlokalisseren ten opzichte van de stip. Dit was voor op de x as niet zo moeilijk om op te lossen. Al heeft de zelfde wijze niet gewerkt voor de y as:  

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

Waarom dit niet werkte daar ben ik niet achter gekomen, wat ik wel heb gevonden is een oplossing om dit wel te doen.
Door tooltipElement.getBoundingClientRect() te gebruiken. Stuurt terug, een object met informatie over de afmetingen van het element en de positie ten opzichte van het venster. 
Dit zorgt ervoor dat de grootte van de tooltip dynamisch en nauwkeurig wordt berekend, zelfs als de inhoud erin verandert 
(bijvoorbeeld langere tekst).
Gebruikte video: https://www.youtube.com/watch?v=MjDOZmfsKvs&ab_channel=AndreasWik 

In de tooltip zelf laat ik de volgende data zien: naam van raket, status, bedrijf, locatie en lanceerdatum. 
De weergeven datum in de API is in een "ISO 8601" formaat dat begint met het jaar, gevolgd door de maand, de dag, het uur, de minuten, seconden en milliseconden. Hiermee kan ik heel precies aangeven wanneer wat gebeurt.

## Peerfeedback 
De peerfeedback heeft mij wat nieuwe inzichten gegeven: dat de stippen niet goed genoeg opvallen, een goed font maar gebruik hem wel consistent over de gehele visualisatie en gebruik maken van componenten.