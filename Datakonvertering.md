## PostGIS => ElasticSearch

Herunder gennemgås mulighederne for at flytte data fra PostGIS til ElasticSearch (ES), hvilket er nødvendigt for at visualisere i [Kibana](https://github.com/regiongis/regionaldata/wiki/kibana). Det er muligt at gøre i GeoCloud2 eller ved brug af GDAL's ogr2ogr.

### ogr2ogr
ogr2ogr er et Open Source redskab, som kan konvertere geodata til en lang række forskellige formater. ogr2ogr  følger med QGIS og kommandoerne kan der skydes af i OSGeo4W Shell som medfølger installation i Windows. Herunder ses et eksempel på hvordan data kan flyttes fra PostGIS til ElasticSearch med ogr2ogr. <br>

`ogr2ogr -progress --config ES_OVERWRITE 1 --config ES_BULK 10000 --config ES_META mapping.json -f "ElasticSearch" http://localhost:9200 PG:"host=my_host port=5432 user=postgres dbname=my_db password=password" "my_postgistable" -nln thetable`<br>

`-progress` Viser status på hvor meget data, som er overført mens konverteringer i gang.<br>
`--config ES_BULK 10000` Gør konverteringen af større datasæt hurtigere.<br>
`--config ES_META mapping.json` Her angives en fil hvor mapping opsættes i json format.<br>
`--config ES_OVERWRITE 1` Overskriver indeks, hvis det allerede eksisterer i ES.
<br>
<br>
**Dokumentation**<br>
[ogr2ogr generelt](http://www.gdal.org/ogr2ogr.html)<br>
[ElasticSearch driveren](http://www.gdal.org/drv_elasticsearch.html)<br>
[Understøttede vektorformater](http://www.gdal.org/ogr_formats.html)

###Indexering i ES i GeoCloud2 (GC2)
I GC2 er der mulighed for at indeksere tabeller i ES. Det gøres i under "Database"-fanen hvor mapping og analyzers også kan opsættes inden indeksering laves.

###FME 
Her kan Daniel evt. komme med dokumentation for konvertering i FME.