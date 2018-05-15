# Welcome to the EASYCOOK-For-Tarkvarathenika wiki!
## [Project Plan](files/Projektiplaan.pdf "Project Presentation PDF")

# Esimene vahearuanne 
## 1. Iteratsioon


### User story 1: Uue kasutajana saab retseptid vaadata, et neid pärast tellida.

* Task 1: Koguda retseptid. 
(4. märtsiks, vastutaja Jekaterina Podpovedkina, 3)
* Task 2: Looma veebileht, mis näitab kõik retseptid. 
(5. märtsiks, Jekaterina Podpovedkina, 5)
* Task 3: Teha nuppu, mille vajutamisel saame lehele tellimuse registreerimiseks. 
(5. märtsiks, Jekaterina Dudina, 3)
* Task 4: Teha veebileht roa tellimiseks. 
(6. märtsiks, Jekaterina Dudina, 5)
* Task 5: Teha eraldi veebileht iga retsepti jaoks 
(6. märtsiks, Arseni Krutikov, 8)


### Esimese iteratsiooni jooksul me tegime:

* lõime repositoorium GitHub’is (Arseni Krutikov)
* kirjutasime projekti plan (Jekaterina Podpovedkina)
* tegime veebilehe prototüüp html (Jekaterina Dudina)
* kirjutasime User Story (kogu meeskond)
* tutvusime programmidega ja otsustasime mida kasutada (kogu meeskond)
* kogusime retseptid (Jekaterina Podpovedkina)  
* tegime kodu veebileht, kus on näha kõik road (Jekaterina Podpovedkina)  
* tegime eraldi leht iga retsepti jaoks (Arseni Krutikov)
* tegime veebileht roa tellimiseks (Jekaterina Dudina)


### Ülevaade projekti seisust:

Meil on kodu lehekülg, kus on võimalus vaadata kõik road ja vajutades ühele neist võib vaadata iga roa ingredientid ja retsept eraldi lehel. Iga retsepti lehel on nupp, mille vajutamisel sattud uuele lehele roa tellimiseks, aga praegu see info ei salvesta kuhugi, see on teise iteratsiooni osa. 

# Viis lean põhimõtet
* **Amplify learning**

We believe that practice makes perfect and that the best products are built when their creators iterate and learn from what customers love.
* **Deliver as fast as possible**

Our approach is informed by data (but not driven by it), and we strive to get better and better products in the hands of customers quickly, regularly, and at high quality.
* **Empower the team**

We use “pull” techniques to coordinate work from the team, rather than employing managers to “push” orders from above.
* **Decide as late as possible**

We build the capacity for change into our systems and processes, and try to keep as many options open as possible.
* **Build integrity in**

We try to maintain integrity, both perceived and conceptual, by focusing on customer needs, keeping things simple and eliminating waste wherever we find it.



## 2. Iteratsioon


### User story 1: Uue kasutajana saab tellimust täita, et ingredientid saada.

* Task 1: Kujuneda tellimuse leht. 
(14. märtsiks, vastutaja Jekaterina Podpovedkina, 3)
* Task 2: Looma andmebaas. 
(21. märtsiks, kogu meeskond, 3)
* Task 3: Seadistada andmebaas ja server. 
(8. aprilliks, kogu meeskond, 20)
* Task 4: Seadistada veebileht ja andmebaas. 
(11. aprilliks, kogu meeskond, 20)


# Retrospective
## Keep
* Kohtumised
* Meeskonna head suhted
* Meeskonna töö
## More
* Uusi teadmisi saada
* Individuaalne töö
## Less
* Frontend
## Start
* Backend
* Töö andmebaasiga
* Töö serveriga
## Stop
* Design
## Burndown chart
![](https://scontent-arn2-1.xx.fbcdn.net/v/t34.0-12/30118662_1062889290515774_532090667_n.png?_nc_cat=0&oh=3d7d9e3689eefc26db3005d03513c850&oe=5AD0970B)

	
## 3. Iteratsioon


### User story 1: Firma töötajana saab tellimuse andmed näha, et ingredientid saata klientidele.

* Task 1: Teha veebileht, kus on näha kõike tellimuste andmed. 
(1. maiks, vastutaja Jekaterina Podpovedkina, 3)
* Task 2: Siduda veebileht serveriga. 
(8. maiks, vastutaja kogu meeskond, 20)
* Task 3: Luua kaitse, et ainult töötajad võiksid seda vaadata (parool). 
(14. maiks, vastutaja kogu meeskond, 20)
* Task 4: Luua DELETE ja UPDATE methods. 
(16. maiks, vastutaja kogu meeskond, 9)

## Turvatesti kokkuvõte
Me otsustasime, et meie veebilehe kasutamiseks ei ole vaja registreerida ja see tähendab, et meil ei ole userit, sellepärast ei ole midagi praegu, mida me võiksime kontrollida.

## A/B testing
### A grupp
![](https://scontent-frt3-2.xx.fbcdn.net/v/t1.15752-9/31818393_1941485945923624_2300446528835158016_n.png?_nc_cat=0&oh=b7c9e72edec8c6c0d9bbae2b9b54d0ed&oe=5B8DC73D)
### B grupp
![](https://scontent-frt3-2.xx.fbcdn.net/v/t1.15752-9/31901853_1627860613994473_8698380141107085312_n.png?_nc_cat=0&oh=929edadf180341344bbbf536c9440d2c&oe=5B91EA57)
### Järeldus
Esimene rühm oli veebilehega rahul. Pildid on suured ja ilusad, värvid on mõnusad, kogu vajalik informatsioon on olemas.
Teine rühm oli nõus sellega, et pildid ja värvid on hästi valitud, aga nad ütlesid, et oleks parem, kui oleksid hinnad ka kirjutatud, kuna ilma selleta on raske midagi valida.

Kokkuvõtte: esimene variant on parem, kuna inimestele on tähtis saada kogu informatsioon valiku tegemiseks.

## Diagrammid
![](https://github.com/danars997/EASYCOOK-For-Tarkvarathenika/blob/master/diagramm1.png?raw=true)
![](https://github.com/danars997/EASYCOOK-For-Tarkvarathenika/blob/master/diagramm2.png?raw=true)

## Ülevaade tootest 
See toote on suunatud nendele inimestele, kes armastavad toitu valmistada kodus või tahavad oma sugulasi või sõpru maitsva roaga rõõmustada, aga neil ei ole piisavalt aega, et poodi minna, või nad tahavad proovida mingid ebatavalised road, aga ingredientid nende jaoks on raske poest leida.

Tegu on veebilehega, mis annab kliendile võimalust vaadata erinevaid rogasid, ingrediendid mis on vaja nende rogade valmistamiseks ja kogu valmistamise protsess. Kui klient valib retsept mis talle meeldib, siis ta võib tellida koju täpne ingredientide hulk selle roa valmistamiseks vastavalt sellele kui palju portsu ta valib.

Administrator, kui ettevõtte esindaja, võib vaadata kõikide tellimuste andmed, selleks et ingredientid kohale toimetada. 

## Burndown chart
![](https://github.com/danars997/EASYCOOK-For-Tarkvarathenika/blob/master/burndown%20chart.png?raw=true)

## Tootetest (küsitlus)
![](https://github.com/danars997/EASYCOOK-For-Tarkvarathenika/blob/master/K%C3%BCsitlus.png?raw=true)
![](https://github.com/danars997/EASYCOOK-For-Tarkvarathenika/blob/master/K%C3%BCsitlus1.png?raw=true)
![](https://github.com/danars997/EASYCOOK-For-Tarkvarathenika/blob/master/K%C3%BCsitlus2.png?raw=true)
**Soovitused või ettepanekud**
* mul on üks pakkumis kodulehe kohta, selleks et sinna sattuda on vaja nupputada logo pildile
* mulle ei meeldinud roheline kast veebilehe alguses, sest see liiga torkab silma. Ei meeldinud ka pilt, mis on pepperone pizza peal, sest teised piltid on ühes stiilis tehtud aga see näeb välja teistmoodi. on vajalik lisada leht about, kus on kirjas milleks see rakendus vajalik on ja kuidas toimub kohaletoomine ja maksmine
* Oleks tore, kui e-mail okeks clickable, et oleks võimalik kohe kirja saata
* tahaks, et mõned pildid oleksid ilusam
* puudub informatsioon selle kohta, kuidas see ettevõtte üldse töötab
* lisada lehekülg "about us"
* lisada hindade kategooriad
* mulle tahaks, et esimesel lehel oleks informatsioon selle kohta, kuidas kohaletoimetamine ja maksmine toimub

## Järeldus
Küsitluse käigus oli saadud 22 vastust. Ülekuulatavatele näidati rakendust seletati selle idee ja anti võimalust iseseisvalt selle funtsionaalsust uurida. Pärast seda oli viidud küsitlus, kus küsitati kuidas neile meeldib üldine veebilehe disain, kas roogade kategoriatesse jagamine on vajalik, ja kas ingredientide ja rogade valmistamise protsessi detailne kirjeldus on selles veebilehes vajalik. Samuti küsiti mõned soovitused või ettepanekud veebilehe arendamiseks.

Saadud tulemused näitasid, et üldine veebilehe disain kasutajatele meeldib, aga mõned neist märkasid, et mõned piltid võiksid olla ilusam. Mis puutub kategoriatesse jagamist ja ingredientide ja valmistamise protsessi kirjeldust, kõik ülekuulavad otsustasid, et see on kasulik ja nad kasutaksid seda. Samuti pakuti, lisada leht informatsiooniga selle kohta kuidas toimub maksmine ja kohaletoimetamine, ja lisada mõned lisafunktsioonid nagu sorteerimine hindade järgi või teha e-mail clickable, et  kohe kirja saata.  

Võib teha järeldust, et need toote võimalused, mis on juba olemas on vajalikud, aga toote võib veel arendada ja parandada. 
