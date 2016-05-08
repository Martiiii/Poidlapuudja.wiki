### Enne optimeerimist
![](http://puu.sh/oKJLK/321e816dd4.png)
![](http://puu.sh/oKJQu/71b7ecf976.png)
### Pärast optimeerimist
![](http://puu.sh/oKJTY/b0dfbcad3c.png)
![](http://puu.sh/oKJV3/a874d75a53.png)

Optimeerimiseks sai tehtud javascript asünkroonseks, caching htaccess failis (leverage browser caching), failide kokku surumine. HTML faile minifyma ei hakanud, sest võibolla on vaja veel koodi muuta ning see muutuks väga tüütuks. Ka CSSi ei hakanud inline tegema, sest see oleks kohutav välja näinud ning ei oleks enam HTML koodist eraldatud. HTML failidele ei pannud ka cache aegumisajaks ühte aastat, vaid kuskil 8h, sest võibolla tuleb veel muudatusi. 
