## Uploaden naar Vercel
Hierbij liep ik vast in het weekend, tijdens de les heb ik hierbij hulp gekregen. Om je code te up te loaden heb je een adapter voor nodig.
De adapter zorgt ervoor dat SvelteKit de benodigde uitvoer genereert in een formaat dat Vercel begrijpt. Zonder dit werkt hij niet, dat was iets dat ik niet wist.

Verder is het koppelen van Github met Vercel is gelukt en kan ik zelfstandig updaten wanneer nodig.

## Verder in de week
Vandaag ben ik vooral bezig geweest met het goed werkend krijgen, van mijn kleuren van de stippen die de status tonen. Dit blijkt toch wel ingewikkeld te zijn. Het heeft even gewerkt al kon ik alleen tonen of een raket gelanceerd is/wordt gelanceerd of niet, dat vindt ik niet genoeg en heb je niet zoveel aan. Na een uur mee bezig zijn geweest een pauze en vervolgens weer eens 1 uur denk ik een antwoord te hebben gevonden. Ik ben uiteindelijk alles van de API in de console gaan loggen om te kijken wat daar wordt weergeven. Hier ben ik erachter gekomen dat ik de lanceer statussen in afkortingen staan. Ik riep ze aan in volledige naam daarom kreeg ik ze niet te pakken.

Het stuk in de console dat het verschil maakte:
Object
abbrev : "TBC" 
description :  "Awaiting official confirmation - current date is known with some certainty." 
id :  8 
name :  "To Be Confirmed"

Object
abbrev : "Go"
description : "Current T-0 confirmed by official or reliable sources."
id : 1
name : "Go for Launch"

abbrev is een afkorting voor abbreviation en TBC een afkorting voor "To Be Confirmed" nu wist ik dat ik wat ik moest doen: 
.attr('fill', (d) => statusColors[d.status.abbrev.toLowerCase()])

Waarom ook to toLowerCase()omdat de afkorting niet voor elke status altijd in hoofdletters staat. Zonder .toLowerCase(), als d.status.abbrev 'GO' was en als 'go' had gedefinieerd in statusColors, zou de zoekopdracht mislukken aangezien JavaScript-objectsleutels hoofdlettergevoelig zijn. Dit was iets dat ik in eerste instantie niet door had totdat ik het verschil zag in abbrev. 