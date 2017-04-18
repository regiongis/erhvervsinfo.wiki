# Historik og materializered views
Den første hver måned tilføjes et dump af CVR produktionsenheder som datostemples. Efter dette skal views opdateres i følgende rækkefølge så de nyeste data bliver tilgængelig i f.eks. Kibana:
<br>
`refresh materialized view cvr.cvr_prod_nyeste;`<br>
`refresh materialized view data.cvr_lokalplan_vedtaget;`<br>
`refresh materialized view data.cvr_region;`<br>
`refresh materialized view kibana.cvr_prod_beriget;`<br>
<br>
<br>
Herefter skal data skydes over i ElasticSearch

# Todo
* Designe og reorganisere strukturen for den relationelle database
* Opsætte jobs fra LOIS -> PostgreSQL -> Elasticsearch
* Lave filtre/analyser
* Lave dashboards
* Dokumentere ovenstående