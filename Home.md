# Tere tulemast Kokteiliraamatu wikisse!

Siit leiad juhendid koodi muutmiseks ning olulisi täpsustusi.

##  Kuidas muuta brauserit, mida programm kasutab?

Funktsioonid `leia_hinnad` veebist hindade leidmise puhul tuleb ära muuta Chrome'iga seotud read. Asendada tuleb `options = webdriver.ChromeOptions()` ning `driver = webdriver.Chrome()`. Enamike brauserite puhul võib tegelikult kasutada ka lihtsalt `options = Options()`. Vaata allolevaid valikuid või leia Internetist oma brauserile vastavad Seleniumi parameetrid.  

`options = …`  
`driver = webdriver.Edge(options=options)`  
`driver = webdriver.Firefox(options=options)`  
`driver = webdirver.Safari(options=options)`  

## Kuidas muuta e-poodi, kust hindu kraabitakse?

## Kuidas muuta jooke ja pealekaid, mille hindu kraabitakse?