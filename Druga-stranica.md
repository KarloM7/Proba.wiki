## 1. Opis projektnog zadatka

### Opis sustava
Projekt predstavlja ugradbeni sustav za pomoć pri parkiranju, razvijen na temelju Arduino Uno platforme. Sustav koristi tri ultrazvučna senzora (HC-SR04) koji su postavljeni tako da pokrivaju lijevu, središnju i desnu stražnju zonu vozila. Na temelju izmjerenih udaljenosti, informacije se prikazuju na LCD ekranu s I2C sučeljem. Uz to, korisniku se pružaju jasni signali u obliku LED indikatora (žutih, narančastih i crvenih), zvučnih upozorenja pomoću buzzera i mehaničke animacije putem servo motora.

Kada je vozilo u položaju za vožnju unatrag, što se detektira pomoću mehaničkog prekidača, sustav se automatski aktivira. U tom trenutku svi senzori počinju neprekidno pratiti udaljenost do prepreka. Sustav reagira ovisno o izmjerenoj udaljenosti – kako se objekt približava, LED diode mijenjaju boju, buzzer emitira signal različite frekvencije, a servo motor se zakreće kao simulacija reakcije sustava. LCD prikazuje precizne vrijednosti udaljenosti u centimetrima. Sustav je dizajniran tako da se deaktivira kada vozilo više nije u rikverc modu, čime se izbjegava nepotrebna potrošnja energije.

### Cilj projekta
Cilj ovog projekta je razviti funkcionalan i edukativan sustav koji olakšava vožnju unatrag simulirajući ponašanje stvarnog parkirnog senzora. Sustav je dizajniran tako da bude jednostavan za korištenje, ali ujedno i dovoljno sofisticiran da precizno detektira prepreke i upozori vozača na potencijalnu opasnost. Pored toga, projekt je modularan i otvoren za nadogradnje, čime se potiče daljnji razvoj i istraživanje, osobito u obrazovnim okruženjima.

Korisnik kroz ovaj sustav dobiva sve ključne informacije: točnu udaljenost na LCD ekranu, vizualno upozorenje preko LED dioda, zvučno upozorenje pomoću buzzera i dodatnu animaciju preko servo motora. Sustav se aktivira samo kada je to potrebno, čime se povećava efikasnost i korisničko iskustvo.

### Potencijalna korist projekta
Projekt ima više razina korisnosti. Praktičan je alat za edukaciju i razumijevanje osnova automatike, programiranja mikrokontrolera i rada senzora. Može se koristiti u obrazovnim ustanovama za nastavu iz STEM područja, ali i kao temelj za izradu stvarnog sustava pomoći pri parkiranju u vozilima koja nemaju tvornički ugrađene senzore. Osim toga, projekt omogućava korisniku da bolje razumije kako elektronički sustavi interpretiraju i procesuiraju informacije iz okoline te na njih reagiraju.

### Postojeća slična rješenja
Većina modernih vozila koristi tvornički ugrađene senzore koji rade na principu ultrazvuka, radara ili kamere. Takvi sustavi često nisu dostupni za nadogradnju ili su zatvorenog tipa, što onemogućuje eksperimentiranje ili edukaciju. U usporedbi s time, ovaj projekt je otvoren, prilagodljiv i prilagođen korisnicima koji žele razumjeti i modificirati sam sustav.

### Skup korisnika
Sustav je prvenstveno namijenjen studentima i srednjoškolcima koji se bave elektronikom, automatikom ili programiranjem. Osim toga, projekt mogu koristiti hobisti i edukatori koji žele demonstrirati principe senzorske tehnologije u praksi. Također, može biti koristan i vozačima koji žele implementirati vlastiti DIY parking senzor u starije modele vozila.

### Mogućnost prilagodbe rješenja
Zahvaljujući jednostavnoj strukturi i korištenju Arduino platforme, sustav se lako može proširiti dodatnim funkcionalnostima. Moguće je, primjerice, dodati još senzora kako bi se pokrile bočne strane vozila, integrirati Bluetooth ili Wi-Fi module za slanje podataka na mobilne uređaje, povezati sustav s kamerom za vizualni nadzor, pa čak i primijeniti elemente umjetne inteligencije za klasifikaciju prepreka. Također, postoji mogućnost ugradnje mehanizma za automatsko kočenje u slučaju neposredne opasnosti.

### Opseg projektnog zadatka
Ovaj projekt obuhvaća više faza. U početku je potrebno razviti softverski dio koji upravlja očitavanjem senzora, obradom podataka i upravljanjem prikaznim te izlaznim komponentama. Zatim slijedi fizička integracija svih komponenti – senzora, LED dioda, buzzera, servo motora, prekidača i LCD zaslona – na elektroničku ploču prema shemi. Nakon spajanja, sustav se testira u simuliranim parkirnim uvjetima. Na kraju, izrađuje se korisnička dokumentacija te se priprema prezentacija sustava.

### Moguće nadogradnje
Projekt se može dodatno obogatiti primjenom RGB LED dioda koje će mijenjati boju ovisno o razini opasnosti, uvođenjem glasovnih upozorenja pomoću zvučnika, dodavanjem funkcije automatske detekcije aktivacije na temelju položaja mjenjača te povezivanjem s mobilnim aplikacijama za praćenje rada sustava. Sustav se može uklopiti i u IoT okruženje za udaljeni nadzor ili statističku analizu detekcija.

### Dijagram aktivnosti (UML)
1. Vozač uključuje rikverc → sustav se automatski aktivira  
2. Ultrazvučni senzori počinju mjeriti udaljenost  
3. Mikroprocesor analizira podatke i šalje informacije na LCD  
4. LED diode signaliziraju udaljenost:  
   - >50 cm – LED isključene  
   - 30–50 cm – žute LED  
   - 10–30 cm – narančaste LED  
   - <10 cm – crvene LED i buzzer  
5. Servo motor se pomiče kao reakcija sustava  
6. Kada se isključi rikverc – sustav se deaktivira

### Plan ispitivanja
Testiranje uključuje provjeru rada svakog HC-SR04 senzora na različitim udaljenostima te očitanje vrijednosti na LCD ekranu. Ispituje se ispravnost svjetlosne signalizacije svih LED dioda, pravilnost rada buzzera i reakcija servo motora. Također se provodi test aktivacije i deaktivacije sustava pomoću mehaničkog prekidača koji oponaša rikverc položaj mjenjača.

### Shema sustava
Prema elektroničkoj shemi, sustav uključuje tri ultrazvučna senzora HC-SR04 spojena na Arduino Uno, LCD ekran s I2C modulom, šest LED dioda (dvije žute, dvije narančaste, dvije crvene), servo motor, buzzer i prekidač koji detektira stanje vožnje unatrag. Svi elementi napajaju se preko Arduina, uz pravilno povezivanje naponskih i signalnih linija.

### Dokumentirani kôd
Programsko rješenje organizirano je u više funkcija radi bolje preglednosti i modularnosti. Funkcija `measureDistance()` vrši mjerenje udaljenosti svakog senzora, `displayDistance()` prikazuje vrijednosti na LCD ekranu, `signalWarning()` upravlja LED signalizacijom i buzzerom, dok `activateServo()` pokreće simulaciju preko servo motora. Kod je u cijelosti komentiran, čime je omogućeno lako razumijevanje i nadogradnja.
