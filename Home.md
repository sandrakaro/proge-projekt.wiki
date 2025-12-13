# Tere tulemast Kokteiliraamatu wikisse!

Siit leiad juhendid koodi muutmiseks ning olulisi täpsustusi.

##  Kuidas muuta brauserit, mida programm kasutab?

Funktsioonid `leia_hinnad` veebist hindade leidmise puhul tuleb ära muuta Chrome'iga seotud read. Asendada tuleb `options = webdriver.ChromeOptions()` ning `driver = webdriver.Chrome()`. Enamike brauserite puhul võib tegelikult kasutada ka lihtsalt `options = Options()`. Vaata allolevaid valikuid või leia Internetist oma brauserile vastavad Seleniumi parameetrid.  

`options = …`  
`driver = webdriver.Edge(options=options)`  
`driver = webdriver.Firefox(options=options)`  
`driver = webdriver.Safari(options=options)`  

## Kuidas muuta e-poodi, kust hindu kraabitakse?

_NB! Tehke seda omal vastutusel ning kontrollige enne veebilehe robots.txt sisu._
Esiteks tuleb jookide-lingid.txt failis asendada jookide Prisma lingid mõne muu e-poe linkidega. Seejärel avage veebilehe lähtekood ja otsige muutuja, millena hind laetakse.  

---Hinna laadimine Prisma näitel.  
<span aria-hidden="false" data-test-id="display-price">6,89 €</span>  

---Hinna laadimine Selveri näitel.  
<div data-v-6f524057="" class="ProductPrice">  
        7,15 €  
       <span data-v-6f524057="" class="ProductPrice__unit-price">14,30 €/l</span></div>  

## Kuidas muuta jooke ja pealekaid, mille hindu kraabitakse?