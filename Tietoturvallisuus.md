# Tietoturvan määritelmä

Tietoturvan klassiseen määritelmään kuuluu 3 osa-aluetta:
1. Luottamuksellisuus (Confidentality)
2. Eheys(Integrity)
3. Käytettävyys (Availability)

Nykyisin ajatellaaa, että näiden lisäksi on huolehdittava myös:
4. Pääsyn valvonnasta (Access control)
5. kiistämättömyydestä (Non repudiation)

## Luottamuksellisuus
Tiedot ovat vain niihin oikeutettujen henkilöiden käytössä.
-> käyttöoikeuksien hallinta

## Eheys
Tiedot ovat paikkansa pitäviä ja liittyvät toisiinsa oikealla tavalla.

## Käytettävyys
Tiedot ovat tarvitsijan saatavilla järjellisessä ajassa. Tiedot eivät pääse häviämään tai yhteydet tietovarastoihin eivät katkea liian pitkäksi ajaksi.

## Pääsynvalvonta
Ulkopuoliset henkilöt eivät pääse luvatta käyttämään laitteistoja tai tietoverkkoja.

## Kiistämättömyys
Tiedetään kuka tietojärjestelmiä käyyttää ja voidaa osoittaa kuka teki muutoksia tietoihin tai katseli niitä -> lokijärjestelmät ja sähköinen tunnistus eli autentikaatio (authentication)

## Riskien hallinta
Tietoturvallisuuden ylläpito on osa riskienhallintaa. Siihe kuuluu riskien tunnistaminen (etsiminen, assesment), niiden vaikutusten arviointi (mitä vaikuttaa, jos vahinko tapahtuu) se mite riskeihin reagoidaan.

## Riskikartoitus
Mitä vahinkoja on tapahtunut ja mitä voisi tapahtua -> realisointuneet riskit ja potentiaaliset riskit, sekä tulevaisuus eli uhkakuvat 

## Vaikutusten arviointi
Mitä vahingon tapahtuminen aiheuttaa organisaatiolle. Luokitus apuna:

* Hyväksyttävä riski -> ei vaikutusta toimintaan
* Tavanomainen riski -> haittaa toimintaa, todellisia menetyksiä
* Sietämätön riski -> toiminta keskeytyy tai päättyy kokonaan, suuria taloudellisia menetyksiä, kenties konkurssi

Luokitus voi olla moniportainen tai yksinkertaistettu, kuten edellä.

## Riskin realisointumisen todennäköisyys
Miten usein riski todennäköisesti realisoituu esim.

* Äärimäisen harvoin 0 pistettä
* N. viiden vuoden sisällä 1 pistettä
* Vuoden parin välein 2 pistettä
* Useammin 3 pistettä

![riskienevalointitaulukko](https://user-images.githubusercontent.com/111054188/187872557-d37eb717-9635-4c14-83aa-a52ac326f5d2.png)

Organisaation ylin johto määrittelee hyväksyttävän riskin rajat eli kuinka yleinen tai vaikutuksiltaan suuri riski voidaan hyväksyä.

## Riskeihin varautuminen

Riskeihin voi (ainakin ISO standardien mukaan) reagoida ainoastaan 3:lla tavalla

* Hyväksytään riski, otetaan tietoisesti riski, koska vahinko on vaaraton tai äärimmäisen harvinainen.
* Pienennetään riskiä, tehdään varatoimenpiteitä, ettei vahinko sattuisi -> Varaudutaan
* Siirretään riski jonkun muun kannettavaksi -> ulkoistaminen tai vastuuvakuutukset

## Rasekon tietojärjestelmät

Rasekolla on n. 400 yksittäistä työasemaa, joitakin omia palvelimia sekä pilveen sijoitettuja tietojärjestelmiä, RASEKO:n tietotekniset palvelut ylläpitävät kampusalueen verkkoja. Internet-yhteyksistä vastaa 3 vuoden välein kilpailuttava operaattori.

![Rasekonverkkojarjestelma](https://user-images.githubusercontent.com/111054188/187894766-dc8d5ddc-d965-43cd-a5f2-ce122914ba63.png)

## Riskikartoitus
Tehävänäsi on lähteä ryhmäsi kanssa miettimään riskejä: 
* "Mikä tapahtuma voisi vaarantaa turvallisuuden?"
* "Mihin tietoturvallisuuden osa-alueeseen tai -alueisiin se vaikuttaisi?"

Kartoituksen apuvälineenä käytetään miellekarttoja (mind map), jolloin tapahtumien (incident) väliset yhteydet saadaan näkyviin.

![TietoturvaMindMap](https://user-images.githubusercontent.com/111054188/187905279-f570eb04-f4a4-4901-a268-2057efbee1e9.png)

# VM-Virtuaaliympäristö
![Verkkoympäristö](https://user-images.githubusercontent.com/111054188/192960809-de2df83b-8ccb-4225-bf9f-f8f4bd3c40d4.png)

