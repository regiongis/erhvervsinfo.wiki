# Dokumentation af historik på erhvervsdata

Formålet med at rekvirere historiske erhvervsdata er at danne et overblik over erhvervslivets udvikling bagudrettet. De historiske data omfatter virksomhedernes adresser, hovedbranche og antal ansatte (år og kvartal) for produktionsenheder (p-numre) og juridiske enheder (cvr-numre). På databasen ligger tillige en tabel for de nuværende FAD, fuldt ansvarlige deltagere (deltagernumre). Der dannes ikke historik for sidstnævnte tabel.   

Selve rammen for projektet og tilvejebringelsen af de historiske erhvervsdata er beskrevet [her](https://github.com/regiongis/erhvervsdata/blob/master/historik/Dokumentation%20af%20historik.pdf).

I denne nærværende dokumentation beskrives det, hvordan de historiske data er tilvejebragt, og hvordan historikken bliver genereret fremadrettet. Dokumentationen her beskriver altså selve dataflowet for databasen med historiske erhvervsdata. 

Der er to sideløbende spor, der bidrager med historiske erhvervsdata. Det første henter noSQL data fra Erhvervsstyrelsens system-til-system adgang og overfører disse til en Postgres-database. Det andet spor laver løbende dumps af LIFA's database og derved danner historik, som indeholder det aktuelle og præcise antal ansatte for virksomhederne. Derpå kan de to spor kobles sammen til én samlet database, som bagudrettet indeholder de data, der er tilgængelige fra Erhvervsstyrelsens database, og som fremadrettet indeholder adresser, hovedbrancher og det præcise antal ansatte over tid for de enkelte virksomheder. 

Data skal lægges lokalt i en postgres database, konfigureret med tabellerne defineret i scriptene [create_tables_prod.sql](https://github.com/regiongis/erhvervsdata/blob/master/historik/create_tables_prod.sql), [create_tables_jur.sql](https://github.com/regiongis/erhvervsdata/blob/master/historik/create_tables_jur.sql) og [create_tables_fad.sql](https://github.com/regiongis/erhvervsdata/blob/master/historik/create_tables_fad.sql) henholdsvist for produktionsenheder, juridiske enheder og fuldt ansvarlige deltagere.

## Indhold og opbygning af Erhvervsstyrelsens database

Erhvervsstyrelsens Elasticsearch-database indeholder informationer om produktionsenheder, juridiske enheder og deltagere. Alle virksomheder i databasen har et CVR-nummer og mindst ét p-nummer for hver fysisk beliggenhed, hvorfra virksomheden driver virksomhed. Én virksomhed kan derfor have flere p-numre. Eksempelvis har Dansk Supermarked A/S kun ét CVR-nummer, men en p-enhed for både Bilka i Odense, Bilka i Ishøj og så videre. På samme måde har LEO PHARMA ét CVR-nummer, men en p-enhed for både LEO PHARMA A/S i Ballerup og LEO PHARMA A/S i Esbjerg. 

Deltagere er ejere i personligt ejede virksomheder, dvs. enkeltmandsvirksomheder og interessenter i interessentskaber.  

Hver virksomhed, p-enhed og deltager har en række attributter i databasen. For virksomheder og p-enheder er dette blandt andet ”aarsbeskaeftigelse” og ”beliggenhedsadresse”. 

Erhvervsstyrelsen stiller endvidere en datamodel til rådighed, som er en skabelon over databasens opbygning. En guide til at finde datamodellen kan findes [her](http://datahub.virk.dk/dataset/system-til-system-adgang-til-cvr-data) (under **Søgning i data**). Modellen er meget brugbar til at danne sig et overblik over hvilke attributter, det er muligt at hente ned, men den er også ganske omfattende. For at overskueliggøre hvilke attributter der har historik kan python-scriptet [json_structure.py](https://github.com/regiongis/regionaldata/blob/master/historik/json_structure.py) anvendes.

## Data fra Erhvervsstyrelsens system-til-system adgang
Erhvervsstyrelsen stiller data fra CVR, Det Centrale Virksomhedsregister, til rådighed. Ved at benytte Erhvervsstyrelsens system-til-system-adgang er det muligt at tilgå historiske CVR-data, eksempelvis virksomhedernes antal af ansatte (dog kun i intervaller) og tidligere adresser, samt i hvilken periode en adresse har været gyldig. I registeret findes data også på produktionsenheds-niveau. 

Erhvervsstyrelsen stiller disse data til rådighed i en Elasticsearch-database med JSON-dokumenter. 

Erhvervsstyrelsens egen dokumentation for data i system-til-system-adgangen findes [her](https://data.virk.dk/sites/default/files/cvr-indeks_data_katalog-v73-20161024_1431.docx). 

Opslag i Elasticsearch-databasen kan endvidere automatiseres med Python vha. biblioteket [elasticsearch-dsl](http://elasticsearch-dsl.readthedocs.io/en/latest/index.html), hvilket muliggør udtrækning bestemte data for en stor mængde virksomheder. Data overføres til den lokale postgresdatabase med scriptet [indlaes_cvr_i_db.py](https://github.com/regiongis/erhvervsdata/blob/master/historik/indlaes_cvr_i_db.py).
Dette script skal kun køres en gang, så ligger alle historiske data i databasen (scriptet skriver alle data ind, pånær de allernyeste, da det antages at de allerede findes korrekt i LIFA's data).




## Data fra løbende dumps af LIFA's database
LIFA's database indeholder det aktuelle og præcise antal ansatte for virksomheder og p-enheder (i modsætning til system-til-system adgangen, der kun indeholder antal ansatte inddelt i intervaller), men det er ikke muligt at få en historik på disse data. Derfor bliver der i øjeblikket foretaget løbende dumps af LIFA's database, som kan sammensættes, hvilket over tid genererer historik for det faktiske antal ansatte. Hver gang der er lavet et nyt dump køres funktionerne cvr.update_tables_prod(), cvr.update_tables_jur() og cvr.update_tables_fad() for at opdatere de respektive tabeller og materialized views. Funktionernes script findes på [update_tables_prod.sql](https://github.com/regiongis/erhvervsdata/blob/master/historik/update_tables_prod.sql), [update_tables_jur.sql](https://github.com/regiongis/erhvervsdata/blob/master/historik/update_tables_jur.sql), [update_tables_fad.sql](https://github.com/regiongis/erhvervsdata/blob/master/historik/update_tables_fad.sql). 

Funktionen cvr.update_tables_prod() er sat op til at køre automatisk to gange om måneden via et cronjob. På sigt skal de to øvrige funktioner, cvr.update_tables_fad() og cvr.update_tables_jur() sættes op til også at blive kørt automatisk. 


## Indføring af ændringer i update_tables-funktioner

De tre funktioner til at opdatere tabellerne, cvr.update_tables_prod(), cvr.update_tables_fad() og cvr.update_tables_jur(), ændres nemmes ved at ændre i funktionerne direkte på serveren. Her er det vigtigt, at der i funktionens øverste linje tilføjes et "cvr." efter "CREATE FUNCTION" og foran funktionens navn. På denne måde ændres funktionen inde i skemaet "cvr" på serveren, og hvis ikke "cvr." tilføjes til funktionens navn oprettet i stedet en ny funktion i skemaet "public" på serveren. 

Efter man har lavet ændringer i funktionen bør funktionen på denne github opdateres. 


## Opbygning af database med historik for erhvervsdata

Databasen er baseret på udtræk af LIFA's data, som er tilføjet historiske data fra Erhvervsstyrelsen. Der hentes automatisk et dump af LIFA's data cirka en gang om måneden. Det første af disse dumps udgør "kernen" i databasen, idet det er basis for en stamtabel, hvortil tabeller med historik er knyttet. Ud fra LIFAs data genereres således stamtabel, som er et øjebliksbillede af virksomhederne. Databasen består derudover af yderligere én tabel for hver attribut, der genereres historik for, hvilket vil sige adresser, hovedbranche og antal ansatte (år og kvartal). 

Historik-tabellerne indeholder blandt andet kolonner med p-nummer og indlæsningsdato for uden selve ”indholdet” såsom hovedbranche, hovedbranchekode etc. Tabellerne har et forskelligt antal kolonner, fx har adresse-tabellen også kolonner med den geokodede adresse. Indlæsningsdatoen angiver den dato, hvorfra den givne adresse, hovedbranche og antal ansatte er gældende. Har en p-enhed eksempelvis hørt til på 4 forskellige adresser, så vil p-enheden have 4 rækker i tabellen med adresse-historik. Hvis p-enheden med pNummer 12345678 f.eks. har haft 5 ansatte 1/1-2017 og 7 ansatte 1/3-2017, vil der i tabellen ’antal ansatte’ være følgende rækker:

|p-nummer | Indlæsningsdato | Antal ansatte |
|--- | --- | --- |
| ... | ... | ... |
| 12345678 | 1/1-2017 | 5 |
| 12345678 | 1/3-2017 | 7 |
| ... | ... | ... |


<br>
<br>

Nedenstående diagram illustrerer databasens opbygning:

<br>

![](https://cloud.githubusercontent.com/assets/6793349/26727896/a9325618-47a8-11e7-8c43-ceef14d2893b.png)

<br>


## Løbende opdatering af databasen

Hvis det første dump bliver lavet 1. januar vil situationen se således ud:

![](https://cloud.githubusercontent.com/assets/6793349/26584234/68c248d4-4548-11e7-886a-a569634bd2c2.png)

Data i historiktabellerne kommer fra Erhvervstyrelsen via python-scriptet indlaes_cvr_i_db.py.

Når det næste dump laves (f.eks. 1. februar) ser situationen således ud:

![](https://cloud.githubusercontent.com/assets/6793349/26584436/072449fa-4549-11e7-8573-fa3f7dca7bd3.png)

Data i stamtabellen bliver overskrevet i det nye dump, men pNumre som er udgået, får lov at blive. 

Historiktabllerne opdateres nu, så alle ændringer siden første dump nu afspejles i historiktabellerne.
Således fortsætter processen:

![](https://cloud.githubusercontent.com/assets/6793349/26584703/044f1420-454a-11e7-8a0e-ec6b6a24f32f.png) 

## Sletning, genopbygning og genindlæsning af historik-databaser

Hvis man ønsker at "genstarte" historiktabellerne, fordi man vil lave om på strukturen, har fået nyt data eller lignende, så kan det gøres som beskrevet herunder. 

Først skal de eksisterende tabeller, dvs. stamtabellen og historik-tabellerne for hhv. antal ansatte (aar), antal ansatte (kvartal), hovedbranche og adresser enten slettes eller trunkeres (tømmes). Det kan gøres med de to queries: 

DROP TABLE [tabel-navn];
TRUNCATE TABLE [tabel-navn];

Det skal understreges, at det er **meget vigtigt** ikke at komme til at droppe eller trunkere de tabeller, som indeholder data dumps, dvs. tabellerne cvr.cvr_prod_enhed_geo, cvr.cvr_jur_enhed_geo og cvr.cvr_fad_view. Man skal derfor være påpasselig, hvis man sletter eller tømmer øvrige tabeller. 

Hvis man sletter historik-tabellerne skal man oprette dem igen, det gøres ved at køre de tre scripts "create_tables_prod.sql", "create_tables_jur.sql" og "create_tables_fad.sql", som vi linker til ovenfor og som findes som filer på nærværende GitHub. Vil man ændre i tabellernes struktur, så er det i disse scripts, man skal skrive ændringerne. Scriptene opretter stamtabellerne og de respektive historik-tabeller. 

Efter scriptene er kørt skal man genindlæse data fra datadumps til stamtabellerne og historik-tabellen. Dette gøres med scriptene "update_tables_prod.sql", "update_tables_jur.sql" og "update_tables_fad.sql". 

Når man kører et script for at genindlæse data skal man manuelt ændre de datoer, som man indlæser, så man først indlæser den ældste dato, derpå den næstældste og så videre. Det gør man for at sikre, at alle p-numre, juridiske enheder og deltagere læses med i historikken. Nogle p-numre har eksempelvis et kort liv i kun én måned, og dem ønsker vi stadig skal indgå i databasen. 

Datoerne skal ændres to steder. Når man sætter datoen til den ældste dato gøres det i scriptet "update_tables_prod.sql" i linjerne 111 og 221, hvor man fjerner "--" i begge linjer, og i stedet kommenterer man linjerne 115 og 225 ud (dem, der ellers vælger den seneste dato). Derpå kører man hele scriptet. Når det har kørt færdigt efter noget minutter, så tilføjer man igen "--" til linjerne 111 og 221, og fjerner dem fra linjerne 112 og 222, og kører hele scriptet igen - og så fremdeles. Det gøres, indtil man har været alle datoerne igennem, som findes i dump data. Denne iterative proces kan også løses ved at udvikle et loop. Processen er den samme for de to scripts "update_tables_jur.sql" og "update_tables_fad.sql". En oversigt over datoerne i dump data for produktionsenhederne kan findes med querien:

SELECT COUNT(\*), indlaest_dato FROM cvr.cvr_prod_enhed_geo GROUP BY indlaest_dato;

Når man har været alle datoerne igennem er alle data genindlæst i historiktabellerne. Derpå køres scriptet "materialized_view.sql" for at oprette de materialized views.

Nu er alle data genindlæst, og de holdes opdaterede ved at køre funktionerne "update_tables_\*.sql", som dels genindlæser data fra den seneste dump dato og opdaterer de materialized views. 

## Cronjob for opdatering af historik tabeller
Der opsat cronjob på Ballerups GIS server som to gange om måneden kører funktionen [update_tables_prod](https://github.com/regiongis/erhvervsinfo/blob/master/historik/update_tables_prod.sql) så historikken for CVR produktionsenheder dannes. Følgende kommando bruges i crontab:

```bash
0 6 2,16 * * psql -h drayton.mapcentia.com -p 5432 -d database -U user -c "SELECT cvr.update_tables_prod();"
```
