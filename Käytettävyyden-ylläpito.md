# Käytettävyyden ylläpito

## Varmuuskopiot
Varmuuskopioinnin suunnittelussa huomioitavaa:

1. Media, johon varmistetaan: Nauhat, levyt, pilvipalvelut.
2. Miten usein varmuuskopiointi tehdään, kuinka kauan varmistaminen kestää -> varmuuskopiointistrategiat

* Täysvarmistus (full backup): kaikki tiedot vamistetaan ja kaikkientietostojen arkistointiatribuutti asetetaan
* Differentaalivarmistus (Differential backup) kaikki edellisen täysvarmistuksen jälkeen muuttuneet tiedostot varmisteaan, muttei merkitä varmistetuksi.
* Inkrementaalivarmistus (incremental backup): edellisen varmistuksen jälkeen muuttuneet tai lisätyt tiedostot varmistetaan ja merkitään varmistetuiksi.

Palauttaminen:

Differentaalivarmistusstrategiassa palautetaan ensin täysvarmistus ja sitten viimeinen differentiaalivarmistus. Ajan myötä differentaalivarmistusten ottamiseen tarvittava aika kasvaa ja kaikkia järjestelmiä ei voi käyttää silloin, kun varmistusta ollaan ottamassa.

Inkrementaalivarmistuksessa palautetaan ensin täysvarmistus ja kaikki inkrementaalivarmistukset samassa järjestyksessä kuin ne on otettu. Päivittäisen inkrementaalivarmistuksen vaatima aika pysyy "lyhyenä", mutta palautusaika yleensä pidempi kuin viimeisen differentiaalivarmistuksen tekniikassa.

### Miten hoidetaan varmistusten välillä lisätyt tai muutetut tiedot.

Varmistusten välillä muuttuneet tiedot eivät sisälly varmuuskopioihin. Niiden säilymistä voidaan turvata:
1. Vikasietoisilla levyalijärjestelmillä -> **RAID** (Redundant Array of inexpensive disk), esim. peilaus (mirroring) tai kahdennus (