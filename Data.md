## CVR
De åbne data fra CVR er udgangspunktet for samarbejdet mellem kommunerne. Produktionsenheder trækkes første hverdag i måneden fra LOIS-databasen leveret af [LIFA A/S](www.lifa.dk) og indlæses i PostgreSQL på fællesserveren. Herunder ses feltfoklaringer for produktionsenheder taget fra Virk.dk: <br>
[Dokumentation for CVR-data](https://hjaelp.virk.dk/sites/default/files/feltforklaringer_0.pdf)<br/>
Ved brug af de geokodede CVR-data skal LIFA A/S nævnes
#### Branchekoder
Vær opmærksom på at brancheklassifikationen (DB07) ændres/opdateres med jævne mellemrum, følg med på: www.dst.dk/db07

Pdf-version [her](http://www.dst.dk/Site/Dst/Udgivelser/GetPubFile.aspx?id=11119&sid=helepubl)<br>
Søg efter brancher hos [erhvervsstyrelsen](https://indberet.virk.dk/integration/180027)<br>
#### Brancheinddelinger
Her er en oversigt over NACE-koder og DB07, og DB07 og Danmarks Statistiks inddeling i 36 brancher<br/>
https://github.com/regiongis/erhvervsdata/files/1035753/Db07_struktur-.2016.1.xlsx<br/>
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
Anvendelse og videregivelse af CVR-data er reguleret i [CVR-loven](https://www.retsinformation.dk/forms/r0710.aspx?id=27293) - specielt bør følgende iagttages, mine highlights:<br/>
§ 18. <br/>
Enhver kan fra Det Centrale Virksomhedsregister få adgang til de grunddata, der er optaget i registret, med de undtagelser og på de betingelser, der er nævnt i stk. 2-8.<br/>
Stk. 2. **CPR-nummer må ikke videregives til private**.<br/>
Stk. 3. Erhvervs- og Selskabsstyrelsen kan i øvrigt fastsætte regler om, i hvilket omfang oplysning om navnet på en fuldt ansvarlig deltager, der er en fysisk person, samt hvorvidt og i hvilket omfang oplysning om dennes private bopæl kan videregives til private.<br/>
Stk. 4. Oplysninger om stilling, navn og adresse på personer omfattet af stk. 3 skal til enhver tid fremgå af Erhvervs- og Selskabsstyrelsens edb-informationssystem, medmindre Erhvervs- og Selskabsstyrelsen træffer anden beslutning. Dette gælder både i aktive og hævede virksomheder.<br/>
Stk. 5. Opdatering af personoplysninger efter stk. 4 ophører 20 år efter, at den pågældende person ophører med at være aktiv i virksomheder, som er registreret i Erhvervs- og Selskabsstyrelsens edb-informationssystem.<br/>
Stk. 6. Økonomiministeren kan fastsætte regler om, hvorvidt og i hvilket omfang oplysning om telefon- og telefaxnummer og elektronisk postadresse må videregives til private.<br/>
Stk. 7. **Oplysning om antal ansatte må kun videregives til private i form af en størrelsesgruppe efter regler, der fastsættes i registerforskrifterne for Det Centrale Virksomhedsregister, jf. lov om behandling af personoplysninger.**<br/>
Stk. 8. Udtagelse af grupper af enheder fra registret skal foretages således, at der herved kun videregives oplysninger, der kan meddeles de pågældende brugere i medfør af denne paragraf.<br/>
Stk. 9. **Offentlige myndigheder og institutioner, der har modtaget grunddata fra Det Centrale Virksomhedsregister, skal ved en eventuel videregivelse af de modtagne data overholde de bestemmelser, der er fastsat i stk. 2, 3 og 8 og i § 19, stk. 2, samt i regler fastsat i medfør af stk. 3-7.**<br/>
