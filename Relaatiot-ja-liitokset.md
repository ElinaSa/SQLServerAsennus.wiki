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

Kuvassa on määritelty monta-moneen liitos. Todellisuudessa samaa puelinnumeroa ei voi kirjoittaa `Liittymätauluun` toistamiseen, koska se on oltava taulun perusavaintietona ainutkertainen. Yhtenä ratkaisuna voisi tehdä siten, että perusavain muodostuisi puhelinnumerosta ja työntekijäID:stä. Yleisin ratkaisu on kuitenkin tehdä uusi taulu `Puhelimen käyttäjä`, joka käyttää viiteavaimina sekä `Puhelinnumeroa` että `TyöntekijäID`:tä.

![image](https://github.com/ElinaSa/SQLServerAsennus/assets/156064412/55d8f3cb-ccf0-4b24-8cde-b8ca633acf4a)





