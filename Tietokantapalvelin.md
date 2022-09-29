#SQL Server
Verkkoon on asennettu tietokantapalvelin **DBServer1**, joka käyttää Microsoft SQL Server Standard 2019 tietokantamoottoria.

```
Asennushakemisto: C:\Program Files\Microsoft SQL Server\
Instanssi: MSSQLSERVER

Tavalliset tietokannat C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Data
Tapahtumaloki C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Data
Palautus C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Backup

Analysis service
Datahakemisto C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Data
Lokihakemisto C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Log
Väliaikahakemisto C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Temp
Palautushakemisto C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Backup

Asetukset: C:\Program Files\Microsoft SQL Server\150\Setup Bootstrap\Log\20220922_112533\ConfigurationFile.ini
```
Täydellinen konfiguraatio löytyy [tästä](https://github.com/CamillaPietila/Kyberturvallisuus/files/9672025/ConfigurationFile.txt)



## SQL Server palvelutilit
Tietokantapalvelimien keskitettyä hallintaa varten luotiin seuraavat tunnukset: 

| Name	| Type | Description|	
|---|---|---|
DBAgent | User | Hallinta-agentti 
DBAnalysis | User | SQL Server Analysis Service
DBIntegration | User |	SQL Integration Services (SIS)
DBServer | User | SQL Server Database engine

##Palomuuri
Tietokantapalvelimen paikalliseen palomuuriin on tehty sääntö `SQL Server`, joka sallii sisääntulevan liikenteen `TCP`-porttiin `1433`.


