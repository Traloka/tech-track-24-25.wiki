Wat heb ik gedaan om mijn cijfer omhoog te krikken?

1: lanceer variabelen
2: Popup

Ten eerste heb ik heb meer status variabelen toegevoegd namelijk: 
To Be Confirmed, On hold, en Launch failed naast de al bestaande Go for launch, To Be Determined, Launch successful. Hierdoor ontstond er wel een probleem, dat de legenda te groot werd en teveel van de kaart niet meer zichtbaar was. 
Dit heb ik opgelost door de legenda te verplaatsen van de rechter hoek, naar horizontaal in het midden onder het scherm. Hij staat nu wel op de Zuidpool al is dat geen probleem aangezien daar to geen lanceringen zijn.

Het tweede dat ik heb toegevoegd is een popup. Deze popup verteld wat deze website überhaupt inhoud verteld even in het kort wat het is en wat  je er kan doen. Om deze popup te maken heb ik een nieuw Vercel component aangemaakt genaamd "WelcomePopup.svelte" dit leek mij een logische naam. 

Logisch...ja.veel ruimte voor error ook ja ik had veel gefaalde deployments gehad omdat ik toch ergens weer een spellingsfout maakte dit is nu wel opgelost.

Nadat ik de popup had geplaatst heb ik ook een overlay gemaakt, hiermee doe ik een filter over de pagina zelf en wordt de popup beter uitgelicht.
 
let showWelcomePopup = true; 

gebruik ik om de popup te tonen en 

function closePopup() {
showWelcomePopup = false;
}

samen met de onClose functie, om de popup weg te klikken. 