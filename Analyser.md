På denne side lægges dokumentation for de analyser der er udgangspunkt for Kibana-dashboards.

**Analyse af LIFE-Science segmentet.**<br/>
Life science-virksomheder er defineret som virksomheder med:
*     Branchekode 21 Fremstilling af farmaceutiske råvarer og farmaceutiske præparater
*     7211 Forskning og eksperimentel udvikling inden for bioteknologi
*     26.60.10 Fremstilling af høreapparater og dele hertil
*     26.60.90 Fremstilling af bestrålingsudstyr og elektromedicinsk og elektroterapeutisk udstyr
*     32.50.00 Fremstilling af medicinske og dentale instrumenter samt udstyr hertil.<br/>
<br/>
Elasticsearch-forespørgsel ser sådan ud:<br/>
properties.hovedbranche_kode: [210000 TO 219999] OR properties.hovedbranche_kode: 7211 or properties.hovedbranche_kode: 266010 OR properties.hovedbranche_kode: 266090 OR properties.hovedbranche_kode: 325000<br/>
<br/>
DASHboard findes her: [Life-Science Dashboard](http://kibana.drayton.mapcentia.com/goto/36d77985a3154b07e0eb6022a15c4875)<br/>
<br/>**Videnserhverv**<br/>
Med udgangspunkt i et projekt, hvor Københavns, Lyngby-Taarbæk og Frederiksberg kommuner havde bedt COWI a/s om at vise lokalisering af videnerhvervvirksomheder i nærheden af de tre universiteter, har RH29-data leveret geografiske data og haft en dialog om definitionen af videnserhverv ud fra branchekoder. Der ligger definitioner