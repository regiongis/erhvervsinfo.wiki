## CVR
De åbne data fra CVR er udgangspunktet for samarbejdet mellem kommunerne. Produktionsenheder trækkes første hverdag i måneden fra LOIS-databasen leveret af [LIFA A/S](www.lifa.dk) og indlæses i PostgreSQL på fællesserveren. Herunder ses feltfoklaringer for produktionsenheder taget fra Virk.dk: <br>
[Dokumentation for CVR-data](https://hjaelp.virk.dk/sites/default/files/feltforklaringer_0.pdf)<br/>
Ved brug af de geokodede CVR-data skal LIFA A/S nævnes
#### Branchekoder
Vær opmærksom på at brancheklassifikationen (DB07) ændres/opdateres med jævne mellemrum, følg med på: www.dst.dk/db07

Pdf-version [her](http://www.dst.dk/Site/Dst/Udgivelser/GetPubFile.aspx?id=11119&sid=helepubl)<br>
Søg efter brancher hos [erhvervsstyrelsen](https://indberet.virk.dk/integration/180027)<br>
#### Brancheinddelinger
Her er en oversigt over NACE-koder og DB07, og DB07 og Danmarks Statistiks inddeling i 36 brancher
### P-numre
Erhvervsstyrelsen fortæller nedenstående omkring eventuel ændring af p-numre ved f.eks. ændring af virksomhedsform:
 
Svaret er at ved f.eks. ændring fra personligt ejet virksomhed til APS, vil der ske en ændring af både CVR-nr og P-nr.
Der bevares altså ingen historik dér. 
Til gengæld vil CVR-nr ikke ændres hvis man omdanner et A/S til APS…
 
Vi kan læse mere på https://erhvervsstyrelsen.dk/cvr-numre-p-numre-og-se-numre
## Analyse og filtrering
Vi har lavet <br> 
###Videnserhverv
`Her er en syntaks`
### LIFE-science
#### Lucene
`properties.hovedbranche_kode: [210000 TO 219999] OR properties.hovedbranche_kode: 7211 or properties.hovedbranche_kode: 266010 OR properties.hovedbranche_kode: 266090 OR properties.hovedbranche_kode: 325000`
#### SQL
`select * from test`
## Andre data
CVR data kan beriges med oplysninger fra åbne data taget fra Plansystem.dk og GeoDanmark. Det kan blandt andet bestemmes om virksomhederne ligger indenfor erhvervsområder, forurenet jord eller forskellige bebyggelsestyper. Kom gerne med forslag til andre rumlige analyser til daniel.arnason@egekom.dk eller andb@balk.dk

## Afstandsberegning
Afstanden mellem virksomheder og forskellige POI (Motorvej, skov, offentlig transport m.m.) er beregnet på vejnettet ved brug af [Gis Groups](http://www.gisgroup.dk/) ruteberegnings plugin til QGIS.

## Brug af data
Ved anvendelse og videregivelse af CVR-data er reguleret i [CVR-loven](https://www.retsinformation.dk/forms/r0710.aspx?id=27293)
