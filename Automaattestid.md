Automaattestide loomiseks on kasutatud Firefoxi pluginat Selenium.

Testitud on järgmisi funktsionaalsusi:

*1. **Registreerimine** - registreeritakse korrektne kasutaja ja vastu saadakse teade, mis kinnitab, et toimus registreerimine.

2. Registreerimine puuduliku infoga - kasutaja üritab registreerida kasutades kolme kohalist parooli. Vastu saab teate, et registreerimine ei õnnestunud.

3. Sisselogimine - logitakse sisse kasutades eelnevalt loodud kasutajat, kontrollib kas sisse logimise järel tervitatakse("Tere, Testkasutaja").

4. Multikeelsus - vahetatakse keeli ja kontrollitakse, kas keel vahetub.

5. Sõidu loomine - Luuakse korrektne sõit, kontrollitakse kas lisamine oli edukas.

6. Sõidu loomine(ebaõnnestunud) - Üritatakse luua sõitu, kus üks väli jääb tühjaks. Kontrollitakse, kas vastu tuleb veateade(Lisamine ebaõnnestus, täida kõik lahtrid).

7. Sõiduga liitumine - Liitutakse sõiduga vajutades reale. Kontrollitakse, kas tuleb teade "Liitusid sõiduga".

8. Sõiduga liitumine(juba liitunud selle sõiduga) - Üritatakse liituda sõiduga, millega on juba varem liitutud. Saab vastu teate "Olete juba selle sõiduga liitunud".

9. Sõidu tühistamine - Tühistatakse sõit, vajutades reale. Kontrollitakse, kas vastu tuleb teade "Lahkusid sõidust".

10. Enda loodud sõidu kustutamine - Kustutatakse sõit vajutades nupule "Kustuta".

11. Sisse logimine kasutades Facebookiga - logib sisse kasutades Facebooki. Kontrollib, kas kasutajat tervitatakse.

12. Sisselogimine valede andmetega - Üritatakse sisse logida kasutades vale parooli, saab teate "Invalid username or password".

13. Välja logimine - Logitakse välja ja kontrollitakse, kas saab uuesti sisse logida(ehk toimus välja logimine).
