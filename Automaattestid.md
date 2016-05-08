Automaattestide loomiseks on kasutatud Firefoxi pluginat Selenium. Testid asuvad Automaattestid kaustas.

Testitud on järgmisi funktsionaalsusi:

* **Registreerimine** - registreeritakse korrektne kasutaja ja vastu saadakse teade, mis kinnitab, et toimus registreerimine.

* **Registreerimine puuduliku infoga** - kasutaja üritab registreerida kasutades kolme kohalist parooli. Vastu saab teate, et registreerimine ei õnnestunud.

* **Sisselogimine** - logitakse sisse kasutades eelnevalt loodud kasutajat, kontrollib kas sisse logimise järel tervitatakse("Tere, Testkasutaja").

* **Multikeelsus** - vahetatakse keeli ja kontrollitakse, kas keel vahetub.

* **Sõidu loomine** - Luuakse korrektne sõit, kontrollitakse kas lisamine oli edukas.

* **Sõidu loomine(ebaõnnestunud)** - Üritatakse luua sõitu, kus üks väli jääb tühjaks. Kontrollitakse, kas vastu tuleb veateade(Lisamine ebaõnnestus, täida kõik lahtrid).

* **Sõiduga liitumine** - Liitutakse sõiduga vajutades reale. Kontrollitakse, kas tuleb teade "Liitusid sõiduga".

* **Sõiduga liitumine(juba liitunud selle sõiduga)** - Üritatakse liituda sõiduga, millega on juba varem liitutud. Saab vastu teate "Olete juba selle sõiduga liitunud".

* **Sõidu tühistamine** - Tühistatakse sõit, vajutades reale. Kontrollitakse, kas vastu tuleb teade "Lahkusid sõidust".

* **Enda loodud sõidu kustutamine** - Kustutatakse sõit vajutades nupule "Kustuta".

* **Sisse logimine kasutades Facebookiga** - logib sisse kasutades Facebooki. Kontrollib, kas tekib võimalus välja logida(ehk on sisse loginud).

* **Sisselogimine valede andmetega** - Üritatakse sisse logida kasutades vale parooli, saab teate "Invalid username or password".

* **Välja logimine** - Logitakse välja ja kontrollitakse, kas saab uuesti sisse logida(ehk toimus välja logimine).

Peale igat testimist tuleb testkasutaja andmebaasist manuaalselt kustutada, kõik muu on täpselt samas olekus nagu enne testimist.

![](http://puu.sh/oKizn/3d997ee706.png)