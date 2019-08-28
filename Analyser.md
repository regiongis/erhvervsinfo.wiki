På denne side lægges dokumentation for de analyser der er udgangspunkt for Kibana-dashboards og faste udtræk.
# Flyttemønstre
Historikken i CVR-registret kan bruges til at se flyttemønstre for produktionsenheder. Der er lavet funktion i PostgreSQL som tager kommunekode som input parameter og laver en liste med som er opdelt efter:
* Fraflytter 
* Tilflytter
* Nystartet
* Ophørt


Hvis du har adgang til PostgreSQL databasen kan udtrækket laves med følgende SQL:<br>

`SELECT * FROM cvr.flyttemoenster(<kommunekode>)` <br>

hvor `<kommunekode>` erstattes med nummeret for den kommune udtrækket ønskes for. Alternativt kan SQL API'et bruges ved at angive ovenstående SQL som parameter i en URL som returnere JSON. 

`http://drayton.mapcentia.com/api/v1/sql/ballerup?q=SELECT * FROM cvr.flyttemoenster(151)`

Se PostgreSQL funktionen [her](https://github.com/regiongis/regionaldata/blob/master/sql/flyttemoenstre.sql)
