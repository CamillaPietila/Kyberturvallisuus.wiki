# Käytettävyyden ylläpito

## Varmuuskopiot
Varmuuskopioinnin suunnittelussa huomioitava:

1. Media, johon varmistetaan: Nauhat, levyt, pilvipalvelut.
2. Miten usein varmuuskopiot tehdään, kuinka kauan varmistaminen kestää -> varmuuskopiointistrategiat

* Täysvarmistus (full backup): kaikki tiedot varmistetaan ja kaikkien tiedostojen arkistointiatribuutti asetetaan
* Differentiaalivarmistus (differential backup): kaikki edellisen täysvarmistuksen jälkeen muuttuneet tiedostot varmistetaan, muttei merkitä varmistetuiksi
* Inkrementaalivarmistus (incremental backup): edellisen varmistusken jälkeen muuttuneet tai lisätyt tiedostot varmistetaan ja merkitään varmistetuiksi.

Palauttaminen:

Differentaalivarmistusstrategiassa palautetaan ensin täysvarmistus ja sitten viimeinen differentiaalivarmistus. Ajan myötä differentaalivarmistusten ottamiseen tarvittava aika kasvaa ja kaikkia järjestelmiä ei voi käyttää silloin, kun varmistusta ollaan ottamassa.

Inkrementaalivarmistuksessa palautetaan ensin täysvarmistus ja kaikki inkrementaalivarmistukset samassa järjestyksessä kuin ne on otettu. Päivittäisen inkrementaalivarmistuksen vaatima aika pysyy "lyhyenä", mutta palautusaika yleensä pidempi kuin viimeisen differentiaalivarmistuksen tekniikassa.

### Miten hoidetaan varmistusten välillä lisätyt tai muutetut tiedot.

Varmistusten välillä muuttuneet tiedot eivät sisälly varmuuskopioihin. Niiden säilymistä voidaan turvata:
1. Vikasietoisilla levyalijärjestelmillä -> **RAID** (Redundant Array of inexpensive disk), esim. peilaus (mirroring) tai kahdennus (duplexing)
[Raid tasot Wikipediassa](https://en.wikipedia.org/wiki/Standard_RAID_levels)

2. Ryvästämällä palvelimia (clustering): samat tiedot tallennetaan useamman eri palvelimen muodostamaan ryväkseen eli klusteriin. Tiedot voidaan tallentaa samanaikaisesti tai siten, että päivitys tapahtuu yhteen palvelimeen, josta tiedot kopioidaan muihin palvelimiin (replikointi, replication).

3. Tapahtumankäsittelyä (transaction) tukevia tietokantoja käyttämällä: Tietokantaan tehdyt muutokset (CUD, Create, Update, Delete) kirjoitetaan tietokantatiedoston (database file) lisäksi erilliseen tapahtumalokitiedostoon (transaction log), joka sijoitetaan eri fyysiselle levylle tai palvelimelle kuin varsinainen tietokanta.

Palautus: Täysvarmistus + viimeinen differentaalikopio / kaikki inkrementaalikopiot + häntäloki (tail log)

**Palauttamista pitää säännöllisesti testata testiympäristössä** , varmistusmedian sisältö pitää myös verrata alkuperäiseen mediaan -> verify.

### Harjoitus tietokanan palauttamisesta

```
-- ESIMERKKI TIETOKANNAN HÄNTÄLOKIN LUOMISTA JA TÄYSVARMISTUKSEN JA HÄNTÄLOKIN PALAUTUKSESTA
-- Siirry hallintatietokantaan
USE master;
GO
-- Yritä ottaa tuhoutunut tietokantaa ONLINE-tilaan
ALTER DATABASE Laiterekisteri SET ONLINE;
GO
-- Varmuuskopioi transaktioloki
-- Transaktioloki tuhotaan aina täysivarmistuksen ottamisen jälkeen, joten lokissa on vain uusia tapahtumia
-- Varaudutaan virhesiin CONTINUE_AFTER_ERROR-määreellä -> jatkaa suoritusta virheidstä huolimatta.
BACKUP LOG Laiterekisteri
TO DISK = 'C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Backup\LaiterekisteriTailLog.log'
WITH CONTINUE_AFTER_ERROR;
GO

-- Palautetaan viimeinen täysvarmistus tietodostosta
RESTORE DATABASE Laiterekisteri
FROM DISK = 'C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Backup\Laiterekisteri.bak'
WITH NORECOVERY;
GO

-- Palautetaan häntäloki 
RESTORE LOG Laiterekisteri
FROM DISK = 'C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Backup\LaiterekisteriTailLog.log';
GO
```