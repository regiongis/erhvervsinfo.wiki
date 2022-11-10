På denne side lægges dokumentation for de analyser der er udgangspunkt for Kibana-dashboards og faste udtræk.
# **Flyttemønstre**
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


# Analyse af LIFE-Science segmentet
Life science-virksomheder er defineret som virksomheder med:
* Branchekode 21 Fremstilling af farmaceutiske råvarer og farmaceutiske præparater
* 7211 Forskning og eksperimentel udvikling inden for bioteknologi
* 26.60.10 Fremstilling af høreapparater og dele hertil
* 26.60.90 Fremstilling af bestrålingsudstyr og elektromedicinsk og elektroterapeutisk udstyr
* 32.50.00 Fremstilling af medicinske og dentale instrumenter samt udstyr hertil. <br><br>
Elasticsearch-forespørgsel ser sådan ud:<br><br>
`properties.hovedbranche_kode: [210000 TO 219999] OR properties.hovedbranche_kode: 7211 or properties.hovedbranche_kode: 266010 OR properties.hovedbranche_kode: 266090 OR properties.hovedbranche_kode: 325000` <br><br>
Eksempel på Kibana DASHboard findes her (ikke live data): [Life-Science Dashboard](http://kibana.drayton.mapcentia.com/goto/36d77985a3154b07e0eb6022a15c4875)

# Videnserhverv
Med udgangspunkt i et projekt, hvor Københavns, Lyngby-Taarbæk og Frederiksberg kommuner havde bedt COWI a/s om at vise lokalisering af videnerhvervvirksomheder i nærheden af de tre universiteter, har RH29-data leveret geografiske data og haft en dialog om definitionen af videnserhverv ud fra branchekoder. Der ligger definitioner fra tidligere analyser [henvisninger kommer her] baseret på DB03, COWI a/s har if. arbejdet for de tre kommuner omsat DB03 til DB07 og det er denne Videnserhverv-definition der er bredt ud til hele landet med dette Dashboard (ikke live data): [Videnserhverv DK](http://kibana.drayton.mapcentia.com/goto/60555a6a54143dc67a69e1a3ece3e6a3)<br/>
<br/>
Elasticsearch-forespørgsel ser sådan ud:<br/>
`properties.hovedbranche_kode: (61000 OR 91000 OR 181200 OR 181300 OR 182000 OR 201100 OR 201400 OR 211000 OR 212000 OR 261200 OR 263000 OR 264000 OR 265100 OR 266090 OR 267000 OR 275100 OR 279000 OR 281110 OR 281200 OR 281300 OR 281400 OR 282500 OR 282900 OR 322000 OR 323000 OR 324000 OR 325000 OR 329900 OR 332000 OR 351400 OR 352300 OR 353000 OR 411000 OR 581100 OR 581300 OR 581410 OR 581420 OR 581900 OR 582100 OR 582900 OR 591110 OR 591120 OR 591200 OR 591300 OR 592000 OR 602000 OR 611000 OR 612000 OR 619000 OR 620100 OR 620200 OR 620900 OR 631100 OR 631200 OR 639900 OR 641900 OR 642010 OR 642020 OR 643030 OR 643040 OR 649100 OR 649210 OR 649230 OR 649900 OR 651100 OR 651200 OR 653010 OR 661900 OR 662100 OR 662200 OR 662900 OR 663000 OR 681000 OR 691000 OR 692000 OR 702100 OR 702200 OR 711100 OR 711210 OR 711220 OR 711240 OR 711290 OR 712020 OR 712090 OR 721100 OR 721900 OR 722000 OR 731110 OR 731190 OR 731200 OR 732000 OR 741010 OR 741020 OR 741030 OR 742000 OR 743000 OR 749090 OR 869090 OR 464610 OR 464620 OR 465100 OR 465210 OR 465220 OR 466900 OR 467500 OR 467600 OR 701020 OR 941100)`


