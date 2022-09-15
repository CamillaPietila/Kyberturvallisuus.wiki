# Käytettävyyden ylläpito

## Varmuuskopiot
Varmuuskopioinnin suunnittelussa huomioitavaa:

1. Media, johon varmistetaan: Nauhat, levyt, pilvipalvelut.
2. Miten usein varmuuskopiointi tehdään, kuinka kauan varmistaminen kestää -> varmuuskopiointistrategiat

* Täysvarmistus (full backup): kaikki tiedot vamistetaan ja kaikkientietostojen arkistointiatribuutti asetetaan
* Differentaalivarmistus (Differential backup) kaikki edellisen täysvarmistuksen jälkeen muuttuneet tiedostot varmisteaan, muttei merkitä varmistetuksi.
* Inkrementaalivarmistus (incremental backup): edellisen varmistuksen jälkeen muuttuneet tai lisätyt tiedostot varmistetaan ja merkitään varmistetuiksi.

Palauttaminen:

Differentaalivarmistusstrategiassa palautetaan ensin täys varmistus ja sitten viimeinen differentaalivarmistus. Ajan myötä differentaalivarmistusten ottamiseen tarvittava aika kasvaaja kaikkia järjestelmia ei voi käyttää silloin, varmistusta ollaan ottamassa.

Inkrementaalivarmistuksessa palautetaan ensin täysvarmistus ja kaikki inkrementaalivarmistukset samassa järjestyksessä kuin ne on otettu. Päivittäisen inkrementaalivarmistuksen vaatima aika pysyy "lyhyenä", mutta palautusaika yleensä pidempi kuin viimeisen differentaalivarmistuksen tekniikassa.

### Miten hoidetaan varmistusten välillä lisätyt tai muutetut tiedot.