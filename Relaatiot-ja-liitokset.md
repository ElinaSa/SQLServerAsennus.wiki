# Relaatiot
Termillä relaatio tarkoitetaan kaikkea tietokannan sisäistä rakennetta. Useimmin relaatiotermiä kuitenkin käytetään silloin kuin puhutaan, miten kaksi taulua kytketään toisiinsa perus-viite-avainparin avuolla. Pyrkimyksenä on estää virheellisen tiedon tallentaminen tietokantaan. Perus-viite-avainparin avulla voidaan myös rajoittaa tietojen päivittämistä ja poistamista tietokannasta.

Taulujen välisiä relaatioita on esim. seuraavat:

* Yksi-yhteen -> turha, taulut voidaan yhdistää yhdeksi tauluksi
* Yksi-moneen -> tavoite
* Monta-moneen -> puretaan välittävän käsitteen (taulun) avulla kahdeksi yksi-moneen-relaatioksi

![image](https://github.com/ElinaSa/SQLServerAsennus/assets/156064412/9f4deef0-b253-4679-a8e8-3b2bc1f29bcc)

Ylläolevassa kuvassa on yksi-moneen-relaatio `Työntekijä`-taulun ja `Liittymä`-taulun välillä. Pallo tarkoittaa nollaa, pystyviiva yhtä ja haarukka montaa. Relaation tyyppi luetaan "yhdellä työntekijällä on nolla, yksi tai monta liittymää". Kuvassa on standardisoitu esitystapa. Useimmat tietokannan hallintajärjestelmät esittävät tämän eri tavalla, esim. SQL Server näyttää relaation muodossa:

![image](https://github.com/ElinaSa/SQLServerAsennus/assets/156064412/c621ccd2-ba96-4986-96d3-d909bb18b902)

Avain kuvaa yhtä ja äärettömänmerkki monta.

## Yksi-yhteen relaatio
Seuraavassa esimerkissä yhdellä työntekijällä on yksi työnimike. Relaatio on sallittu mutta turha, sillä taulut voidaan yhdistää. 

![image](https://github.com/ElinaSa/SQLServerAsennus/assets/156064412/a35a5802-9699-462c-9cb5-e39fc2205fe7)

Yhdistämisen jälkeen tilanne on tämä:

![image](https://github.com/ElinaSa/SQLServerAsennus/assets/156064412/1276caa2-8a43-4b08-825d-9e13b34d3134)

## Monta-moneen-relaatio
Monta-moneen-relaatiot ovat mahdollisia ja jopa sallittuja monissa SQL-toteutuksissa. Hyvä tapa on kuitenkin hankkiutua niistä eroon purkamalla relaatio kahdeksi yksi-moneen -relaatioksi. Esimerkiksi työntekijällä voi olla monta puhelinta, mutta yhtä puhelinta ei voi käyttää useampi henkilö:

![image](https://github.com/ElinaSa/SQLServerAsennus/assets/156064412/432c2a56-fde2-4283-99cf-7e16d561ec57)

Kuvassa on määritelty monta-moneen liitos. Todellisuudessa samaa puhelinnumeroa ei voi kirjoittaa `Liittymätauluun` toistamiseen, koska se on oltava taulun perusavaintietona ainutkertainen. Yhtenä ratkaisuna voisi tehdä siten, että perusavain muodostuisi puhelinnumerosta ja työntekijäID:stä. Yleisin ratkaisu on kuitenkin tehdä uusi taulu `Liittymän käyttäjä`, joka käyttää viiteavaimina sekä `Puhelinnumeroa` että `TyöntekijäID`:tä.

![image](https://github.com/ElinaSa/SQLServerAsennus/assets/156064412/55d8f3cb-ccf0-4b24-8cde-b8ca633acf4a)

Taulussa tiedot ovat viiteavaimina, jolloin alkuperäisten taulujen perusavainrakennetta ei tarvinnut muuttaa. Jos tauluissa on jo syötettyjä tietoja, perusavainmuutokset eivät yleensä enää onnistu.

## Viite-eheys
Relaatioiden avulla on tarkoitus ylläpitää tietojen oikeellisuutta eli viite-eheyttä (referential integrity) tietokannassa. Perus-viiteavain-pari estää sellaisen tiedon käyttämisen viiteavaimena, jota ei löydy perusavaimen taulusta. Tämä on tärkeää tietoja syöttettäessä (INSERT). Päivitystä (UPDATE) ja poistoja varten voidaan tehdä lisäasetuksia, joiden avulla perusavaimen muutos tai poisto päivittyy automaattisesti viiteavaimeen.

![image](https://github.com/ElinaSa/SQLServerAsennus/assets/156064412/584389d9-04f0-48d8-9c5e-266ee28aebb4)

* `Cascade`(vyörytys): perusavaimen muutokset vaikuttavat viiteavaimeen
* `No Action`: viiteavain jää ennalleen
* `Restrict`: Jos tietoa on käytetty viiteavaimena, sitä ei voi muuttaa tai poistaa
* `Set Null`: Poistetaan viiteavaimen arvo asettamalla se tyhjäksi
* `Set Default`: Asetetaan viiteavaimen arvoksi sille määritelty oletusarvo

Taulun tietojen pakollisuus vaikuttaa oleellisesti siihen, mitä vaihtoehtoja voi valita.

# Liitosehdot
Relaatiot vaikuttavat tietojen syöttöön, päivittämiseen ja poistamiseen. Vastaavasti tietojen hakemiseen (SELECT) halutaan vaikuttaa määrittelemällä liitosehtoja (JOIN). SQL Server luo liitosehtoja automaattisesti relaatioiden perusteella helpottaen ohjelmoijan työtä. Muissa tietokannan hallintajärjestelmissä näin ei tehdä, vaan ohjelmoija joutuu määrittelemään liitosehdot käsin.

* Sisäliitos (INNER JOIN) -> tulee oletuksena perus-viiteavain-parista
* Ristiliitos (CROSS JOIN) -> ehdot puuttuvat kokonaan, kaikki mahdolliset kombinaatiot
* Vasen ulkoliitos (LIGHT OUTER JOIN)
* Oikea ulkoliitos (RIGHT OUTER JOIN)
* Täydellinen ulkoliitos (FULL OUTER JOIN)
* Luonnollinen liitos (NATURAL JOIN)

Liitokset voidaan korvata oikean tulosjoukon (Result set) saamiseksi korvata myös sopivilla WHERE-ehdoilla, mutta liitoksia käyttämällä saadaan parempi suorituskyky.

## Ristiliitos
Jos liitosehtoa tai WHERE-ehtoja ei määritellä saadaan ristiliitos, jossa on taulujen rivimäärien tulon verran tietoja.

```tsql
-- Liitosehto puuttuu -> CROSS JOIN
SELECT Sukunimi, Etunimi, Puhelinnumero
FROM Tyontekija, Liittyma;
```

## Sisäliitos
Yleisin tyyppi, haluamme tiedot kaikista työntekijöistä, joille on merkitty puhelinnumero `Liittymä`-tauluun

```tsql
-- Sisäliitos taulujen välillä
SELECT Sukunimi, Etunimi, Puhelinnumero
FROM Tyontekija INNER JOIN Liittyma ON 
Tyontekija.TyontekijaID = Liittyma.TyontekijaID;
```
Taulujen määrää voi halutessaan kasvattaa määrittelemällä lisää liitosehtoja:

```tsql

-- Sisäliitos kolmen taulun välillä
SELECT Sukunimi, Etunimi, Puhelinnumero, Liittymatyyppiteksti
FROM Tyontekija INNER JOIN Liittyma ON 
Tyontekija.TyontekijaID = Liittyma.TyontekijaID 
INNER JOIN Liittymatyyppi ON 
Liittyma.LiittymatyyppiID = Liittymatyyppi.LiittymatyyppiID;
```
## Vasen ja oikea ulkoliitos
Sisäliitos näyttää vain ne rivit, joissa vastinkenttien arvot ovat samat. Jos tarvitaan luettelo kaikista työntekijöistä ja heidän numeroistaan, myös puhelimettomista se tehtäisiin seuraavasti:

```tsql

-- Vasen ulkoliitos 
SELECT Sukunimi, Etunimi, Puhelinnumero
FROM Tyontekija LEFT JOIN Liittyma ON 
Tyontekija.TyontekijaID = Liittyma.Tyontekija.ID;
```
SQL server tukee muotoa `LEFT JOIN`, jolloin `OUTER`-sanan voi jättää pois. Koska koodissa `Työntekijä`-taulu on `Liittymä`-taulun vasemmalla puolella, käytetään `LEFT JOIN`-liitosta.

## Luonnollinen liitos
Microsoftin SQL Server ei tue luonnollista liitosta. Joissakin muissa SQL-murteissa (esim. PostgSQL) se on tuettu. Jos tauluissa on saman nimisiä sarakkeita, niistä tulee automaattisesti sisäliitosta vastaava ehto:

```sql
SELECT Sukunimi, Etunimi, Puhelinnumero
FROM Tyontekija NATURAL JOIN Liittyma
```
Luonnolisen liitoksen käyttämistä pidetään yleisesti huonona ohjelmointitapana.




