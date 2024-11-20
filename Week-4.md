## Kaart met lanceringen 
Wat heb ik nodig en hoe ga ik dit aanpakken:
1. Een wereld kaart hiervoor ga ik een GeoJson gebruiken;
2. Lanceer data API van https://ll.thespacedevs.com/2.3.0/launches/?ordering=-last_updated;
3. Locaties met coördinaten waar de lanceringen plaatsvinden;
4. Punten zetten op de kaart waar deze locaties zijn;
5. Klik of hover over de locaties van lanceringen die dan een pop-up toont en jouw informatie over de raket geven.

Als je op 1 van deze punten (locaties) klikt zul je informatie zien over deze lanceerplaats van de raket die hier gelanceerd zal worden, wellicht zelfs in realtime aftellen. Al zou dat wel erg moeilijk worden aangezien deze api wordt echt dagelijks bijgewerkt en wordt altijd afgeteld. Oftewel ik zou constant de API in mijn eigen code file moeten bijwerken zodat de lanceringen kloppen.

Voor de kaart gebruik ik de een: geoMercator() https://observablehq.com/@d3/web-mercator-tiles hiermee laat ik een wereld kaart zien. Wegens de vreemd uitziende vooral verticale weergaven ben ik voor een: geoEquirectangular() gegaan. 

En als GeJson: https://geojson-maps.kyd.au/ voor de locaties en coördinaten. 

Na het zoeken hoe ik een popup kan maken kwam ik er heel snel al achter dat ik hiervoor een tooltip voor kan gebruiken, om een popup te creëren bij een hover.

## Een hergeformuleerd onderzoeksvraag

Hoe kan ik doormiddel van een interactieve kaart actuele raket lanceringen tonen op de wereld? 

