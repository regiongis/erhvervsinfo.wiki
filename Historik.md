# Dokumentation af historik på CVR data

Der er to sideløbende spor der skal bidrage med historiske data. Det første henter noSQL data fra Erhvervsstyrelsens system-til-system adgang for CVR data, og overfører disse til en Postgres database. Det andet spor laver løbende dumps af LIFA's database der indeholder det aktuelle og præcise antal ansatte for en produktionsenhed. Over tid vil dette kunne sammensættes til en database med historik over antal ansatte.

## Data fra Erhvervsstyrelsens system-til-system adgang
Erhvervsstyrelsen stiller data fra CVR, Det Centrale Virksomhedsregister, til rådighed. Ved at benytte Erhvervsstyrelsens system-til-system-adgang er det muligt at tilgå historiske CVR-data, eksempelvis virksomhedernes antal af ansatte (dog kun i intervaller) og tidligere adresser, samt i hvilken periode en adresse har været gyldig. 

Erhvervsstyrelsen stiller disse data til rådighed i en Elasticsearch-database med JSON-dokumenter. 

Erhvervsstyrelsens egen dokumentation for data i system-til-system-adgangen findes [her](https://data.virk.dk/sites/default/files/cvr-indeks_data_katalog-v73-20161024_1431.docx). 

Opslag i Elasticsearch-databasen kan endvidere automatiseres med Python vha. biblioteket [elasticsearch-dsl](http://elasticsearch-dsl.readthedocs.io/en/latest/index.html), hvilket gør det nemmere at udtrække bestemte data for en stor mængde virksomheder. Et eksempel på dette ses i python scriptet [json_downloader.py](https://github.com/regiongis/regionaldata/blob/master/historik/json_downloader.py)

### Databasens indhold og opbygning

Erhvervsstyrelsens Elasticsearch-database indeholder informationer om virksomheder, produktions-enheder (p-enheder) og deltagere. Alle virksomheder i databasen har et CVR-nummer og mindst ét p-nummer for hver fysisk beliggenhed, hvorfra virksomheden driver virksomhed. Én virksomhed kan derfor have flere p-numre. Eksempelvis har Dansk Supermarked A/S kun ét CVR-nummer, men en p-enhed for både Bilka i Odense, Bilka i Ishøj og så videre. På samme måde har LEO PHARMA ét CVR-nummer, men en p-enhed for både LEO PHARMA A/S i Ballerup og LEO PHARMA A/S i Esbjerg. 

Deltagere er ejere i personligt ejede virksomheder, dvs. enkeltmandsvirksomheder og interessenter i interessentskaber.  

Hver virksomhed, p-enhed og deltager har en række attributter i databasen. For virksomheder og p-enheder er dette blandt andet antal ansatte, ”aarsbeskaeftigelse”, og adresse, ”beliggenhedsadresse”. 

Erhvervsstyrelsen stiller endvidere en datamodel til rådighed, som er en skabelon over databasens opbygning. En guide til at finde datamodellen kan findes [her](http://datahub.virk.dk/dataset/system-til-system-adgang-til-cvr-data) (under **Søgning i data**). Modellen er meget brugbar til at danne sig et overblik over hvilke attributter, det er muligt at hente ned, men den er også rimeligt omfattende. For at overskueliggøre hvilke attributter der har historik kan python scriptet [json_structure.py](https://github.com/regiongis/regionaldata/blob/master/historik/json_structure.py) anvendes.


## Data fra løbende dumps af LIFA's database
LIFA's database indeholder det aktuelle og præcise antal ansatte for virksomheder og produktionsenheder (i modsætning til system-til-system adgangen, der kun indeholder antal ansatte inddelt i intervaller), men det er ikke muligt at få en historik på disse data. Derfor bliver der i øjeblikket foretaget løbende dumps af LIFA's database. Målet er at disse dumps med tiden vil kunne sammensættes til en database med historik over det præcise antal ansatte. 

# Systematisk opbygning af databasen
Databasen er baseret på udtræk af LIFA's data, som er tilføjet bagudrettede data fra Erhvervssyrelsen. Der hentes automatisk et dump af LIFA's data cirka en gang om måneden. Det første af disse dumps udgør "kernen" i databasen, idet det er basis for den såkaldte stamtabel, hvortil tabeller med historik er knyttet. Hvis det første dump bliver lavet 1. januar vil situationen se således ud:

![](https://cloud.githubusercontent.com/assets/6793349/26584234/68c248d4-4548-11e7-886a-a569634bd2c2.png)

Data i historiktabellerne kommer fra Erhvervstyrelsen via python-scriptet indlaes_cvr_i_db.py.

Når det næste dump laves (f.eks. 1. februar) ser situationen således ud:

![](https://cloud.githubusercontent.com/assets/6793349/26584436/072449fa-4549-11e7-8573-fa3f7dca7bd3.png)

Data i stamtabellen bliver overskrevet i det nye dump, men pNumre som er udgået, får lov at blive. 

Historiktabllerne opdateres nu, så alle ændringer siden første dump nu afsepjles i historiktabellerne.
Således fortsætter processen:

![](https://cloud.githubusercontent.com/assets/6793349/26584703/044f1420-454a-11e7-8a0e-ec6b6a24f32f.png) 

