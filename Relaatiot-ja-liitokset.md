# Relaatiot
Termillä relaatio tarkoitetaan kaikkea tietokannan sisäistä rakennetta. Useimmin relaatiotermiä kuitenkin käytetään silloin kuin puhutaan, miten kaksi taulua kytketään toisiinsa perus-viite-avainparin avuolla. Pyrkimyksenä on estää virheellisen tiedon tallentaminen tietokantaan. Perus-viite-avainparin avulla voidaan myös rajoittaa tietojen päivittämistä ja poistamista tietokannasta.

Taulujen välisiä relaatioita on esim. seuraavat:

* Yksi-yhteen -> turha, taulut voidaan yhdistää yhdeksi tauluksi
* Yksi-moneen -> tavoite
* Monta-moneen -> puretaan välittävän käsitteen (taulun) avulla kahdeksi yksi-moneen-relaatioksi

![image](https://github.com/ElinaSa/SQLServerAsennus/assets/156064412/9f4deef0-b253-4679-a8e8-3b2bc1f29bcc)

Ylläolevassa kuvassa on yksi-moneen-relaatio `Työntekijä`-taulun ja `Liittymä`-taulun välillä. Pallo tarkoittaa nollaa, pystyviiva yhtä ja haarukka montaa. Relaation tyyppi luetaan "yhdellä työntekijällä on nolla, yksi tai monta liittymää". Kuvassa on standardisoitu esitystapa. Useimmat tietokannan hallintajärjestelmät esittävät tämän eri tavalla, esim. SQL Server näyttää relaation muodossa:

![image](https://github.com/ElinaSa/SQLServerAsennus/assets/156064412/c621ccd2-ba96-4986-96d3-d909bb18b902)

## Yksi-yhteen relaatio
Seuraavassa esimerkissä yhdellä työntekijällä on yksi työnimike. Relaatio on sallittu mutta turha, sillä taulut voidaan yhdistää. 

![image](https://github.com/ElinaSa/SQLServerAsennus/assets/156064412/a35a5802-9699-462c-9cb5-e39fc2205fe7)

Yhdistämisen jälkeen tilanne on tämä:



Avain kuvaa yhtä ja äärettömänmerkki monta.


