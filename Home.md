# Tere tulemast Kokteiliraamatu wikisse!

Siit leiad juhendid koodi muutmiseks ning olulisi täpsustusi.

##  Kuidas muuta brauserit, mida programm kasutab?

Funktsioonid `leia_hinnad` veebist hindade leidmise puhul tuleb ära muuta Chrome'iga seotud read. Asendada tuleb `options = webdriver.ChromeOptions()` ning `driver = webdriver.Chrome()`. Enamike brauserite puhul võib tegelikult kasutada ka lihtsalt `options = Options()`. Vaata allolevaid valikuid või leia Internetist oma brauserile vastavad Seleniumi parameetrid.  

`options = …`  
`driver = webdriver.Edge(options=options)`  
`driver = webdriver.Firefox(options=options)`  
`driver = webdriver.Safari(options=options)`  

## Kuidas muuta e-poodi, kust hindu kraabitakse?

_NB! Tehke seda omal vastutusel ning kontrollige enne veebilehe `robots.txt` sisu. Näidetes toodud Selver ei luba hindu kraapida._  
Esiteks tuleb `jookide-lingid.txt` failis asendada jookide Prisma lingid mõne muu e-poe linkidega. Seejärel ava veebilehe lähtekood ja otsi muutujat, millega hind laetakse.  

**---Hinna laadimine Prisma näitel.**  
`<span aria-hidden="false" data-test-id="display-price">6,89 €</span>`  

**---Hinna laadimine Selveri näitel.**  
`<div data-v-6f524057="" class="ProductPrice">  
        7,15 €  
       <span data-v-6f524057="" class="ProductPrice__unit-price">14,30 €/l</span></div>`  

Hindade laadimine nende kahe näitel on veidi erinev. Ära tuleb muuta kaks rida: element, mille laadimist oodatakse, ning see, mida parser hakkab koodist otsima. Nagu näha, võib kood palju muutuda.  

**---Prismast hinna kraapimine-**  

`WebDriverWait(driver, 10).until(EC.presence_of_element_located((By.CSS_SELECTOR, "span[data-test-id='display-price']")))`  
`…`  
`hinna_element = supp.find('span', attrs={'data-test-id': 'display-price'})`

**---Selverist hinna kraapimine.**  

`WebDriverWait(driver, 10).until(EC.presence_of_element_located((By.CLASS_NAME, 'ProductPrice')))`  
`…`  
`hinna_element = supp.find('div', class_='ProductPrice')`

Mitmelt lehelt kraapimiseks peab seega koostama mitu sellist plokki.

## Kuidas muuta jooke ja pealekaid, mille hindu kraabitakse?

Esiteks pead muutma `jookide-lingid.txt` faili. Eemalda soovimatud programmiga kaasa tulnud jookide nimed ja lingid ning lisa endale meeldivad. Jälgi, et joogi nimi oleks esimene ning nime ja lingi vahel oleks semikoolon ilma ümbritsevate tühikuteta. Joogi nimi ise võib sisaldada tühikuid. Kui sa ei muutnud eelmise ploki põhjal e-poodi, kust hindu kraabitakse, siis jälgi ka, et kõik lingid pärineksid Prisma e-poest. Võid muuta, lisada ja kustutada ka kategoorite alampealkirju, kuid need peavad olema kujul `---kategooria` ehk kolme kriipsu ei tohi eemaldada. Lisaks ei tohi eemaldada kategooriat `---pealekad` ning see peab olema viimane, st pärast seda enam alampealkirju tulla ei tohi.  

Teiseks mine faili `peafail.py` ning lisa alko ja sellega kokkusobivad pealekad sõnastikku `sobivused`. Jälgi, et alko ja selle pealekad on vormistatud täpselt samal kujul, nagu linkide failis, sh tühikud, kriipsud ja suured _vs_. väikesed tähed.

Kolmandaks salvesta enda lisatud jookide pildid kujul `joogi-nimi.png`. Joogi nimi peab olema sama, mis linkide failis, aga ilma täpitähtedeta ning tühikute asemel kriipsud. Piltide lisamine pole hädavajalik, aga kui neid mitte lisada, ilmub iga sellise pildi asemel kiri, et pilti ei leitud.

## Miks MacOS-is pole nuppudel teksti?

MacOS ei jälgi millegipärast bg ja fg atribuute õigesti. Kui muudate nuppudel fg='black', siis peaksite nuppude teksti nägema, kuid kujundust ei kuvata siiski nii nagu muudes opsüsteemides.