Kibana minder om Business Intelligence redskaber til at visualisere data på forskellige måder. Der kan blandt andet laves heatmaps, søjle- og lagkagediadrammer, som kan samles i et dynamisk dashboard.

![Kibana](https://cloud.githubusercontent.com/assets/10085155/10055234/67b42202-6235-11e5-93cd-276b0316de8b.png)

Du finder link til Kibana [her](http://kibana.drayton.mapcentia.com)

## Åben et Dashboard
Tryk på Dashboard-fanen og derefter mappen oppe i højre hjørne. Der er lavet en del forskellige dashboards, så søg evt. efter RH29 og find tre demo-dashboards.<br>
![aaben_dashboard](https://cloud.githubusercontent.com/assets/7534153/13631758/9c74b54e-e5e6-11e5-92ef-e261334bb89e.png)

## Søgning
Kibana har indbygget et søgefelt som er tilgængeligt i Discover, Visualize og Dashbord fanerne, hvor det er muligt at filtrere på data ved at bruge [Lucenes syntaks](https://lucene.apache.org/core/2_9_4/queryparsersyntax.html). Herunder er der eksempler på filtreringer:

Branchekoder i intervallet 260000 (26.00.00) til 270000 (27.00.00):<br> 
`properties.hovedbranche_kode: [260000 TO 270000]`

Hovedbrancherne Computerprogrammering eller Frisørsaloner i Ballerup Kommune:<br>
`properties.kommunenavn: "Ballerup Kommune" AND (properties.hovedbranche_tekst: "Computerprogrammering" OR properties.hovedbranche_tekst: "Frisørsaloner")`

## Dokumentation
[Kibana dokumentation](https://www.elastic.co/guide/en/kibana/current/)