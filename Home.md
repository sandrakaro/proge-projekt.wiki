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
Esiteks tuleb jookide-lingid.txt failis asendada jookide Prisma lingid mõne muu e-poe linkidega. Seejärel avage veebilehe lähtekood ja otsige muutuja, millega hind laetakse.  

---Hinna laadimine Prisma näitel.  
`<span aria-hidden="false" data-test-id="display-price">6,89 €</span>`  

---Hinna laadimine Selveri näitel.  
`<div data-v-6f524057="" class="ProductPrice">  
        7,15 €  
       <span data-v-6f524057="" class="ProductPrice__unit-price">14,30 €/l</span></div>`  

Hindade laadimine nende kahe näitel on üsna erinev. Ära tuleb muuta kaks rida: elemendi nimi, mille laadimist oodatakse, ning see, mida parser hakkab koodist otsima. Nagu näha, võib kood palju muutuda.  

**Prismast hinna kraapimine:**  

`WebDriverWait(driver, 10).until(EC.presence_of_element_located((By.CSS_SELECTOR, "span[data-test-id='display-price']")))`  
`…`  
`hinna_element = supp.find('span', attrs={'data-test-id': 'display-price'})`

**Selverist hinna kraapimine:**  

`WebDriverWait(driver, 10).until(EC.presence_of_element_located((By.CLASS_NAME, 'ProductPrice')))`  
`…`  
`hinna_element = supp.find('div', class_='ProductPrice')`

## Kuidas muuta jooke ja pealekaid, mille hindu kraabitakse?