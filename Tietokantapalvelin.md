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

Kaikkien palvelutunnusten salasana on `Q2werty`.

Palvelutunnukset voidaan luoda käyttämällä [tätä tiedostoa](https://github.com/CamillaPietila/Kyberturvallisuus/files/9672459/Palvelutilit.txt)


##Palomuuri
Tietokantapalvelimen paikalliseen palomuuriin on tehty sääntö `SQL Server`, joka sallii sisääntulevan liikenteen `TCP`-porttiin `1433`.

| Name | Group | Profile | Enabled | Action | Override | Program | Local Address | Remote Address | Protocol | Local Port | Remote Port | Authorized Users | Authorized Computers | Authorized Local Principals | Local User Owner | Application Package |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SQL Server | | Domain | Yes | Allow | No | Any | Any | Any | TCP | 1433 | Any | Any | Any | Any | Any | Any | 

Palomuuri asetukset löytyvät [Tästä](https://github.com/CamillaPietila/Kyberturvallisuus/files/9672430/FirewallRuleSQLServer.txt)


Protocol Name | Status
| --- | --- |
Shared Memory | Enabled
Named Pipes | Enabled
TCP/IP | Enabled

Name | Order | Enabled
| --- | --- | --- |
Shared Memory | 1 | Enabled
TCP/IP | 2 | Enabled
Named Pipes | 3 | Enabled




