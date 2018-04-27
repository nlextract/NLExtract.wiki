Vectortiles zijn een nieuwe manier om geoinformatie en attributen uit te wisselen met een kaartapplicatie.
In tegenstelling tot rastertiles of WMS wordt geometrie uitgewisseld tezamen met attributen.
Zoals in de naam al is opgesloten worden vectoren gebruikt, daarmee is het mogelijk om op iedere schermresolutie kaartmateriaal van een hoge kwaliteit te tonen.
Dit geeft het extra voordeel dat iedere laag in het kaartmateriaal, binnen de applicatie zelf, interactief kan worden voorzien van een eigen vormgeving.
De informatie die wordt uitgewisseld is inhoudelijk analoog aan een GeoJSON bestand, echter voor de uitwisseling wordt in de applicatie uitgewisseld middels het binaire ProtoBuf formaat.
De bestanden worden via de bekende Z/X/Y mappenstructuur met de applicatie uitgewisseld.

 
Om vectortiles aan te maken zijn er verschillende methodes bekend, het materiaal kan vooraf worden gegenereerd of op verzoek worden aangemaakt.
Bij de productie vooraf kan een pbf mappenstructuur gemaakt worden, of kunnen alle bestanden worden samengevoegd tot een enkel MBTiles bestand.
In met een normale mappen structuur kan een standaard webserver dienen als vector tile server, wanneer mbtiles wordt of directe generatie van pbf wordt gebruikt, is een specialistisch product benodigd.
Verschillende producten leveren ook een gecombineerde oplossing waar door het tijdelijk opslaan van pbf bestanden de belasting op de database wordt verlaagd en daarmee de snelheid aanzienlijk wordt verbeterd.
In deze introductie kijken we naar methodes om vanuit open data tot een interactieve kaart te komen.


# Van Open Geodata tot Kaartmateriaal
De geostandaarden die worden gebruikt om open data uit te wisselen staan niet in dezelfde vorm geschreven als het vectortile formaat waarmee we een kaartapplicatie willen voorzien.
De data die we hebben ingewonnen zullen we daarom moeten vertalen in het vector tile formaat.
In sommige gevallen zal het mogelijk zijn om rechtstreeks uit het bronformaat te converteren naar mbtiles, terwijl het voor andere producties eenvoudiger is om de data eerst in een database te laden en pas daarna te om te zetten.

## Rechtstreekse conversie via GDAL
Vanaf GDAL 2.3 is het mogelijk om vanaf ieder bestandsformaat dat GDAL ondersteunt via de Mapbox Vector Tile [(MVT) Driver](http://www.gdal.org/drv_mvt.html) MBTiles te produceren.
Op het moment van schrijven deze versie nog niet beschikbaar in gangbare distributies.

## De weg via een database
Op het moment dat er grootschalige bewerkingen moeten worden gedaan op data, is het vaak eenvoudiger en sneller om de gegevens eerst in een database te laden.
Binnen het OSGeo domein wordt de PostgreSQL database met PostGIS extensie het meeste gebruikt om deze transformaties in uit te voeren.
NLExtract levert de zowel de [software](http://www.nlextract.nl/download) om brongegevens zoals BAG of BRK in PostgreSQL te kunnen laden, als de [bestanden](https://data.nlextract.nl/) welke rechtstreeks in PostgreSQL kunnen worden geladen.

### Het laden van de brondata in PostgreSQL
Na het downloaden van de laatste database herstel bestanden van NLExtract, wordt de database herstel functie gedraaid.
Het resultaat is een actuele en volledig gevulde database.
In het voorbeeld wordt de gebruiker postgres ingezet om in de database te schrijven, het is voor veiligheid van het systeem verstandig om een nieuwe gebruiker aan te maken die alleen relevante tabellen mag lezen.
```
wget https://data.nlextract.nl/brk/postgis/brk-latest.backup
pg_restore -O -U postgres -d nlextract brk-latest.backup

wget https://data.nlextract.nl/bag/postgis/bag-laatst.backup
pg_restore -O -U postgres -d nlextract bag-laatst.backup
```