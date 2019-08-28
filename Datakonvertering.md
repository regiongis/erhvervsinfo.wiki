# FME 
Feature Manipulation Engine (FME) er software fra Safe, som kan læse og skrive i 300+ dataformater, som gør det rigtig godt til at flytte data i Postgresql database. Man kan bearbejde geodata på almindelig vis, berige data, lave joins og den slags.   
Programmet er ikke kun til konvertering og bearbejdning af geodata, og kan uden problemer bruges til almindelig databearbejdning eller datavask af f.eks. excel filer eller kommasepererede filer (.csv).

# LOIS => PostgreSQL
Herunder ses ogr2ogr til at indlæse data fra SQL Server (LOIS) til PostgreSQL<br>
`ogr2ogr -overwrite -f PostgreSQL PG:"host=my_host port=5432 user=postgres dbname=my_db password=password" -lco SCHEMA=my_schema -nln tablename MSSQL:server=server_name;database=db_name;trusted_connection=yes;Tables=my_table`

