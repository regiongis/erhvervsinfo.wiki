# Erhvervsinfo en fælles geografisk erhvervsportal for Greater Copenhagen
Her kan du læse mere om det fælles kommunale samarbejde i Region Hovedstaden om deling og visualisering af data på tværs af kommunegrænser. Samarbejdet er startet omkring erhvervssamarbejdet RH29, hvor flere kommuner vil bidrage til at udstille og bringe data i spil indefor erhvervsområdet.

## Hvad er Erhvervsinfo portalen?

Portalen er udviklet i et open source-system, der kobler åbne og frie **CVR-data** med andre relevante datasæt, så man brugervenligt kan se og trække oplysninger om et områdes erhvervssammensætning og branchestruktur. 

## Hvad kan løsningen anvendes til?

Inden brug af løsningen anbefales det at læse denne **[disclaimer](https://github.com/regiongis/erhvervsinfo/wiki/Disclaimer_CVR)**, da den aggregerede CVR-data skal behyttes med en vis varsomhed.

Løsningen kan bruges til at danne sig et overblik over virksomheders flyttemønstre i en given kommune i en given tidsperiode. Løsningen giver også adgang til viden om den enkelte virksomhed ved klik i kortet. På sigt er der mulighed for at berige med andre geografiske data med henblik på rumlige analyser – f.eks. Plansystem.dk og GeoDanmark. Det kan blandt andet bestemmes om virksomhederne ligger indenfor erhvervsområder, forurenet jord eller forskellige bebyggelsestyper. 

## Hvem står bag portalen?

En række kommuner i hovedstadområdet har i fællesskab udviklet løsningen: Gladsaxe, Høje-Taastrup, Ishøj, Egedal, Ballerup, Frederikssund, Furesø, Gribskov og Rødovre. Løsningen er udarbejdet af geodatamedarbejdere med involvering af medarbejdere indenfor erhvervsområdet.

## Hvad er omkostningerne?

Løsningen er Open source og CVR-data er gratis data. Da der ikke er en leverandør bag løsningen, er vilkårene for det bedste udbytte, at man som bruger selv er opsøgende omkring at opnå viden om løsningens systemmæssige fundament, dokumentation og dialog i det faglige netværk omkring anvendelse og udvikling af løsningen. I den enkelte kommune kan det således være nyttigt at knytte dialog og samarbejde mellem geodata- og erhvervsenheden for at komme godt i gang. 

## Hvem kan anvende portalen?

Portalen kan anvendes frit af alle i kommunerne. Den kan anvendes både i den lokale og specialiserede erhvervsservice. Portalen er til brug for medarbejdere i kommunerne og virksomheder.

## Hvordan kommer jeg i gang med at anvende løsningen? 

Du finder løsningen ved at dette **[Link](https://regiongis.github.io/erhvervsinfo/)**
Her er der links til selve løsningen og dokumentationen.

## Hvor finder jeg beskrivelse og dokumentation? Hvor finder jeg beskrivelse og dokumentation?

Dokumentation af løsning og datagrundlag er beskrevet i en wiki på GitHub. Den indeholder en række uddybende beskrivelser af teknisk karakter omkring database, services til udstilling af data, dataarkitektur og analyser. Denne information er primært målrettet geodatamedarbejdere og medarbejdere med teknisk interesse for system og data.
Link til Wiki: https://github.com/regiongis/regionaldata/wiki
Spørgsmål og ønsker kan meldes ind ved at oprette et issue på selve løsningen. Det kan gøres på det her link: https://github.com/regiongis/cvrflyt/issues
Kontakt din lokale geodatamedarbejder for hjælp til at komme i gang.

Løsningen er udviklet som en del af fælles værktøjer til understøtte _Den fælles fokuseret erhvervsindsats_ i ”Greater Copenhagen”. 

## Teknisk setup

![server_client](https://cloud.githubusercontent.com/assets/10085155/10137727/57f83136-65fb-11e5-8a2d-2a6452728cdf.png)

### Herunder er de forskellige løsninger vi bruger listet:
* [PostGIS](https://github.com/regiongis/regionaldata/wiki/postgis)
* [ElasticSearch](https://github.com/regiongis/regionaldata/wiki/elasticsearch)
* [GeoCloud2](https://github.com/regiongis/regionaldata/wiki/geocloud2)
* [Datakonvertering](https://github.com/regiongis/regionaldata/wiki/datakonvertering)

### Ønsker til udvikling
Kan meldes in på [Issue trackeren for projektet på GitHub](https://github.com/regiongis/cvrflyt/issues)
