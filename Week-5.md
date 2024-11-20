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