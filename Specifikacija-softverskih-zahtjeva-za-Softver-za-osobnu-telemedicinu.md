
 * Kolegij: Programsko inžinjerstvo 
 * Akademska godina: 2023/2024 
 * Autor: Marko Sokser                                                                                                                        
 * Datum:20.03.2024.                                                                                                                   
                                                                                                                        

# 1.Uvod 

## 1.1 Svrha
Ovaj dokument opisuje ideju za kreiranjem inovativne aplikacije za osobnu telemedicinu pod nazivom "MyDoc". Aplikacija je primarno namijenjena  studentima i ona im omogućuje pregled dostupnih liječnika opće prakse te mogućnost pregleda kroz nekoliko klikova miša eliminirajući redove čekanja i nepotrebni stres.  

Sama struktura dokumenta se temelji na predlošku definiranom u dokumentu IEEE 830-1998
Recommended Practice for Software Requirements Specifications
_______
### Ciljanja publika: 
* studenti 
* liječnici 
* osiguravajuće kuće 
______
### Korisnici dokumenta: 
* programeri koji će razviti aplikaciju 
* grafički dizajneri koji će dizajnirati izgled aplikacije 
* menadžeri proizvoda koji trebaju razumjeti kontekst i funkcionalnost aplikacije 
* investitori koji će na temelju dokumenta procijeniti hoće li uložiti u njen razvoj  
* studenti koji će koristiti aplikaciju 
* liječnici koji će biti dostupni na aplikaciji 
* vlasnici osiguravajućih tvrtki 
_____

## 1.2 Opseg 

### Problemska domena: 
Primarna briga je dostupnost zdravstvene skrbi za studente. Pomoću aplikacije "MyDoc" namjeravaju se riješiti problemi s kojima se studenti suočavanju u pristupu zdravstvenoj zaštiti. 
Neki od tih problema su dugo vrijeme čekanja gdje čekanja na termin kod liječnika može trajati tjednima što je jako problematično za studente pogotovo ako se suočavaju s naglim zdravstvenim problemima. 
Udaljenost od liječnika također predstavlja problem za studente, zbog udaljenosti od svog mjesta prebivališta studenti rijetko imaju mogućnost pristupa svom liječniku opće prakse, što im uvelike otežava praćenje njihovog zdravstvenog stanja. 
Česta pojava je oklijevanje da se traži pomoć, studenti zbog velike količine obaveza često zanemaruju svoje vlastito zdravlje i uz ostale probleme često dolaze točke gdje zanemaruju svoje zdravlje. 
_____
### Kontekst: 
Aplikacija je dizajnirana na način koji će studentima pružiti jednostavnu, praktičnu, brzu i pristupačnu zdravstvenu zaštitu. Dostupna je svim studentima, bez obzira na odabir fakulteta, godinu studiranja ili status studentske iskaznice.
Okruženje aplikacije je pretežito virtualno i eliminira potrebu za fizičkim posjetima ambulantama i klinikama, osim u specifičnim slučajevima koji to zahtijevaju. Dostupna je na mobilnim platformama (Android, iOS) i desktopu. 
______
### Naziv softverskog rješenja: 
Aplikacija "MyDoc", verzija 1.1 
______ 
### Vrsta rješenja: 
Aplikacija "MyDoc" je potpuno novo i inovativno softversko rješenje. 
______  
### Funkcionalnosti: Softver će raditi 
1. Korisničko sučelje: omogućuje korisnicima jednostavan pristup aplikaciji, dostupnim uslugama i paketima
2. Registracija : omogućena registracija putem korisničkog imena i lozinke i potvrdu prijave kako bi se provjerili uneseni podaci 
3. Prijava:  na temelju podataka za registraciju vrši se prijava u aplikaciju i ulazak u sustav 
4. Odabir paketa usluga: potreban pregled svih dostupnih usluga i paketa i njihov odabir prema želji
5. Zakazivanje konzultacija ili pregleda: potrebno omogućiti korisnicima zakazivanje konzultacija ili pregleda s liječnicima poput mobilnog vađenja krvi, uz sve potrebne informacije oko termina i dostupnih liječnika
6. Praćenje zdravstvenog stanja pacijenta: potrebno omogućiti korisnicima praćenje njihovog zdravstvenog stanja, uz prikaz napredovanja ili poboljšanja tog stanja
7. Praćenje usluga ili paketa: implementirati mogućnost praćenja odabranih paketa, njihovih beneficija kao i vremena trajanja paketa i obavještavanje o njihovom isteku
8. Integracija mogućnosti sastanaka preko video konferencija: omogućiti neku platformu poput Zooma za konzultacije preko video poziva
9. Administracija korisničkih računa: osigurati administratorima upravljanje i pristup korisničkih podataka, dostupnih paketa, popusta i usluga.
10. Generiranje izvještaja: osigurati staranje izvještaja na temelju kojih se prate performanse i trendovi usluga i paketa
11. Sigurnost podataka: Potrebno osigurati visoke standarde sigurnosti kako bi se zaštitili osobni podaci korisnika, transakcije i medicinske informacije
12. Testiranje: testirati funkcionalnost aplikacije koristeći razne testere, beta verziju aplikacije, kako bi se osiguralo da sve komponente aplikacije rade ispravno
13. Korisnička podrška: osmisliti sustav korisničke podrške koji će odgovarati na pitanja korisnika ili će se baviti rješavanjem problema nastalih unutar same aplikacije.
________
### Funkcionalnosti: Softver neće raditi 
1. Dijagnoza i liječenje složenih bolesti: aplikacija nije dizajnirana za dijagnosticiranje ili liječenje složenih bolesti, za to se korisniku preporučuje da se obrati svom liječniku opće prakse. 
2. Fizički pregled: aplikacija ne može nadomjestiti  fizičke preglede kod liječnika u svim mogućim scenarijima i slučajevima. 
3. Izdavanje recepata: prema zakonskim regulativama, recepte za lijekove može izdavati samo ovlašteni liječnik prilikom obavljenog fizičkog pregleda. 
4. Pružanje psihološke skrbi: usluge unutar aplikacije nisu orijentirane na pružanje psihološke skrbi, korisnicima koji se suočavaju s takvim problemima se preporučuje da se obrate psihologu ili psihijatru. 
5. Savršenstvo: cilj aplikacije je da bude što korisnija i funkcionalnija, ali ne postoji savršeno programsko rješenje, zbog toga postoji mogućnost da se u aplikaciji pojave greške ili smetnje kao i da ne odgovori na sve potrebe i zahtjeve korisnika. 
______
### Dobrobiti i unaprijeđenja : 
Za studente: poboljšani pristup zdravstvenoj skrbi, ušteda vremena i novca, rano otkrivanje i prevencija bolesti, poboljšanja edukacija o zdravlju. 

Za zdravstveni sustav: smanjenje opterećenja preusmjeravanjem pacijenata koji nemaju hitnih problema, poboljšana efikasnost optimizacijom vremena liječnika i resursa, poboljšanja dostupnost zdravstvene skrbi u ruralnim područjima. 

Za osiguravajuća društva: smanjenje troškova zbog ranijih dijagnoza i bržih prevencija bolesti, poboljšana kontrola troškovima zbog praćenja korištenja usluge putem aplikacije, poboljšano zadovoljstvo klijenata pružanjem brže i efikasnije usluge.
______

## 1.3 Definicije, akronimi i skraćenice 
### Definicije:
1. Aplikacija "MyDoc": Softversko rješenje koje studentima nudi telemedicinske preglede, upućivanje na specijalističke preglede, mobilno vađenje krvi, pregledavanje rezultata pregleda i nalaza te ispis pregleda.
2. Telemedicina: Pružanje zdravstvenih usluga na daljinu, koristeći telekomunikacijske tehnologije.
3. Student: Osoba koja je upisana na fakultet u Republici Hrvatskoj.
4. Liječnik opće prakse: Liječnik koji pruža primarnu zdravstvenu zaštitu.
5. Specijalist: Liječnik koji se specijalizirao za određenu oblast medicine.
6. Mobilno vađenje krvi: Usluga u kojoj medicinsko osoblje dolazi na kućnu adresu studenta i uzima mu uzorak krvi.
7. Rezultati pregleda i nalazi: Medicinski dokumenti koji sadrže informacije o dijagnozi i liječenju studenta.
8. Ispis pregleda: Dokument koji studentima služi kao dokaz o obavljenom pregledu.
Evo nekoliko dodatnih primjera pojmova, akronima i skraćenica koje bi se mogle pojaviti u SRS dokumentu za aplikaciju "MyDoc":
9. Video poziv: Komunikacija u realnom vremenu između dvije ili više osoba putem videa i zvuka preko interneta.
10. Elektronička uputnica: Dokument koji liječnik opće prakse izdaje studentima za specijalističke preglede. Može se poslati ili preko aplikacije "MyDoc" ili direktno odabranom specijalistu.
11. Sigurna razmjena poruka: Postupak slanja sigurnih, enkriptiranih poruka između pacijenata i liječnika unutar aplikacije.
12. Oblak (cloud): Mreža servera koju se koristi za pohranu podataka i izvršavanje aplikacija online. Ovo omogućava pristup podacima s bilo kojeg uređaja koji ima internetsku vezu.
13. Zdravstvena povijest: Povijest pacijentovih bolesti, simptoma, dijagnoza i liječenja.
14. Prijava (Login): Proces kojim se korisnik identificira i dobiva pristup aplikaciji.
15. Registracija (Signup): Proces stvaranja novog računa u aplikaciji.
16. Platforma: Računalni sustav (hardware i operativni sustav) na kojem softver radi.
17. Profil korisnika: Skup osobnih podataka i postavki koje je korisnik unio u aplikaciju
18. Pretplata: Model plaćanja gdje korisnik plaća određenu mjesečnu ili godišnju naknadu za pristup određenim skupom usluga ili mogućnosti.


______
### Akronimi i skraćenice: 
1. SRS: Software Requirements Specification (Specifikacija softverskih zahtjeva)
2. URL: Uniform Resource Locator (Univerzalni identifikator resursa)
3. API: Application Programming Interface (Sučelje za programiranje aplikacija)
4. UI: User Interface (Korisničko sučelje)
5. UX: User Experience (Korisničko iskustvo)
6. IT: Information Technology (Informacijska tehnologija)
7. GDPR: General Data Protection Regulation (Opća uredba o zaštiti podataka)
8. EHR Electronic Health Record (Elektronička zdravstvena dokumentacija)
9. HIPAA: Health Insurance Portability and Accountability Act (Zakon o prijenosnosti i odgovornosti zdravstvenog osiguranja) 
10. 2FA Two-Factor Authentication (Dvofaktorska autentikacija)
11. GUI: Graphical User Interface (Grafičko korisničko sučelje)
12. OS: Operating System (Operativni sustav)
13. PWA: Progressive Web App (Progresivna web aplikacija)
14. HTML: Hypertext Markup Language (Programski jezik za označavanje hiperteksta)
15. HTTP: Hypertext Transfer Protocol (Protokol za prijenos hiperteksta)


## 1.4 Reference 
1. “830-1998 - IEEE Recommended Practice for Software Requirements Specifications.” IEEE, 1998.
[Online]. Available: http://ieeexplore.ieee.org/servlet/opac?punumber=5841
2. Dokument opisa problemske domene
3. Dokument strukturiranje specifikacije zahtjeva
4. Dokument model praćenja APP
5. Dokument smjernice za pisanje zahjetva 
6. Dokument predložak za specifikaciju zahtjeva 
7. Dokument INCOSE karakteristike zahtjeva 


## 1.5 Struktura dokumenta 
* U poglavlju 2 MyDoc stavljamo u kontekst i opisujemo interakciju s korisnicima ali i drugim sustavima, softverskim rješenjima, hardverom i komunikacijskim tehnologijama. Zatim na sažet način opisujemo osnovne funkcije koje će MyDoc izvršavati, karakteristike korisnika koji će koristiti softver, te ograničenja koja mogu utjecati na sam razvoj softverskog rješenja.

* U poglavlju 3 definiramo funkcionalne zahtjeve za MyDoc na onoj razini detalja koja je dovoljna dizajnerima i programerima da započnu s osmišljavanjem i implementacijom rješenja, te testerima da osmisle testne slučajeve.

* U poglavlju 4 definiramo nefunkcionalne zahtjeve za MyDoc koje dizajneri i programeri trebaju uzeti u obzir prilikom osmišljavanja arhitekture, odabira implementacijskih tehnologija i pristupa.

* U poglavlju 5 vizualiziramo način interakcije korisnika s MyDoc-om tako da skiciramo grafičko korisničko sučelje.

# 2.Općeniti Opis
## 2.1 Perspektiva proizvoda 
### Kontekst i povezani sustavi
Aplikacija "MyDoc" je samostalno softversko rješenje koje ne zahtijeva integraciju s drugim sustavima za funkcioniranje, no može se integrirati s postojećim sustavima u budućnosti, kao što su: 
* Sustav elektronskih zdravstvenih kartoteka (EHR): studentima bi bilo omogućeno pregledavanje svog zdravstvenog kartona u aplikaciji, pregled dodavanja i ažuriranja podataka o njihovom zdravlju te primanje rezultata laboratorijskih  pregleda i nalaza. 

* Sustav za upravljanje fakultetima: omogućilo bi se korištenje studentskih iskaznica za autentifikaciju.

### Vanjski sustavi i softveri  
Aplikacija bi koristila sljedeće sustave i softver: 
* Baza podataka (DMBS): u koju će se pohranjivati svi podaci o studentima, liječnicima, pregledima i rezultatima. 

* Operativni sustav (OS): aplikacija će biti dostupna na Android, iOS platformama kao i na Windows računalima

* Web servisi i API-ji: prilikom slanja i primanja podataka i za integraciju s vanjskim sustavima.

### Sučelje s hardverom i komunikacijskim tehnologijama 
Aplikacija "MyDoc" koristit će: 

* Internet: aplikacija će se koristiti internetom za komunikaciji i za slanje i primanje podataka 

* Mobilne mreže: aplikacija može koristiti mobilne mreže za komunikaciju i za slanje i primanje podataka

_____
## 2.2 Funkcije proizvoda
Budući korisnici softverskog rješenja MyDoc očekuju od softvera sljedeće mogućnosti:
* Pregled i zakazivanje termina
* Telemedicinski pregledi
* Mobilno vađenje krvi
* Pregled rezultata i nalaza
* Upućivanje na specijalističke preglede
* Komunikacija s liječnicima
* Odabir pogodnih paketa s određenim popustima 
* Dostupnost svih informacija na hrvatskom i engleskom jeziku 
* Mogućnost odabira edukativnog sadržaja o zdravlju i prevenciji bolesti 
_____
## 2.3 Karakteristike korisnika
Aplikacija "MyDoc" ima sljedeće grupe/uloge korisnika: 

### Studenti: 
* Studenti koji su redoviti studenti na fakultetu, imaju osnovne računalne vještine i koji će koristiti aplikaciju za zakazivanje termina, pregled rezultata i nalaza, te komunikaciju s liječnicima. 
* Učestalost korištenja aplikacije bi bila prema potrebama, ali se očekuje da će ju student koristiti barem jednom mjesečno. 
* Studenti će imati dozvolu da pregledavaju sve svoje podatke. 

### Liječnici opće prakse 
* Ovlašteni zdravstveni djelatnici, imaju visoku razinu računalne pismenosti, koristit će aplikaciju za pregled studenata, zakazivanje termina, prepisivanje uputnica, te komunikaciju sa studentima. 
* Korištenje aplikacije bi trebalo biti dnevno. 
* Liječnicima će biti dozvoljeno pregledavati u ažurirati podatke o studentima, te korištenje funkcija aplikacije relevantnih za njihovu ulogu. 

### Specijalisti
* Ovlašteni zdravstveni djelatnici u specifičnoj oblasti medicine, imaju visoku razinu računalne pismenosti. 
* Koristit će aplikaciju za pregled studenata, provođenje telemedicinskih pregleda, te za komunikaciju sa studentima. 
* Specijalisti će aplikaciju koristit prema potrebi. 
* Imat će dozvolu pregledavati podatke o studentima, te za korištenje funkcija aplikacije relevantnih za njihovu ulogu. 

### Administratori 
* IT stručnjaci zaduženi za održavanje aplikacije, imaju jako visoku razinu računalne pismenosti i poznavanja sustava. 
* Koristit će aplikaciju za upravljanje korisničkim računima, održavanje sustava i dodavanje novih funkcija. 
* Administratori će aplikaciju koristiti po potrebi. 
* Administratori će imati potpunu kontrolu nad cijelom aplikacijom. 
_____ 
## 2.4 Ograničenja 
Razvoj aplikacije "MyDoc" ograničen je sljedećim aspektima: 
### Zakonski i korporativni propisi i regulative:
* aplikacija mora biti u skladu s GDPR propisima o zaštiti privatnosti podataka 
* aplikacija mora biti u skladu s internim propisima fakulteta 
* aplikacija mora sadržavati sigurnosne metode autentifikacije i autorizacije 

### Hardverska ograničenja:
* aplikacija mora biti optimizirana za rad na mobilnim uređajima s ograničenim resursima 
* aplikacija mora biti optimizirana za rad na deskop računalima 

### Potreba za prilagodbom drugim sustavima:
* aplikacija mora imati mogućnost integracije s postojećim sustavima fakulteta poput sustava za upravljanje studentima 
* aplikacija mora imati mogućnost integriranja s elektroničkim sustavom zdravstvenog kartona 

### Sigurnosna kritičnost aplikacije:
* aplikacija mora obrađivati osjetljive podatke o zdravlju studenata 
* aplikacija mora biti zaštićena od neovlaštenog pristupa i zlouporabe 

_____
## 2.5 Pretpostavke i ovisnosti 
Postoji nekoliko pretpostavki i ovisnosti koje mogu utjecati na zahtjeve: 

### Promjene u zakonskim i korporativnim propisima i regulativama: 
Postoji mogućnost promjene GDPR propisa o zaštiti privatnosti podataka koja bi utjecala na način na koji aplikacija obrađuje i pohranjuje podatke. 
Također postoji mogućnost promjene u internim propisima fakulteta koji bi također utjecali na funkcionalnost aplikacije. 

### Tehnološka ograničenja: 
Moguće je da hardverska ograničenja ne budu dovoljna za sve funkcionalnosti aplikacije, kao i da API-ji s kojima se aplikacija integrira bude nedostupan ili promijenjen. 

### Dostupnost resursa: 
Postoji mogućnost nedostatka resursa poput financija ili ljudi potrebnih za dovršetak i realizaciju aplikacije unutar zadanih okvira i rokova. 

### Potrebe korisnika: 
Uvijek postoji mogućnost da se potrebe i želje studenata promjene tijekom razvoja aplikacije ili da liječnici ne budu zadovoljni samom funkcionalnošću aplikacije. 
_____
## 2.6 Ostalo 
Nema potrebe za elaboracijom dodatnih aspekata.
_____
# 3. Funkcionalni zahtjevi 

Identifikator | FZ-1
-|-
Zahtjev | Sustav će omogućiti pristup samo autentificiranim korisnicima. 
Obrazloženje | MyDoc mora ograničiti pristup osjetljivim  podacima studenata (osobni medicinski podaci) tako da ih samo ovlaštene osobe ( ovlašteni liječnici i specijalisti) smiju čitati i unositi. 
Način provjere | Upis ispravnih korisničkih podataka treba rezultirati uspješnom  autentifikacijom i omogućiti korisniku daljnji rad u sustavu. U slučaju neispravnih korisničkih podataka autentifikacija treba biti neuspješna i neće biti moguć rad u sustavu. 
Prioritet [1-5] | 1
Izvor | Voditelj projekta izrade aplikacije MyDoc 

Identifikator | FZ-2
-|-
Zahtjev | Sustav će omogućiti pristup samo prijavljenim korisnicima. 
Obrazloženje | MyDoc mora ograničiti pristup osjetljivim  podacima studenata (osobni medicinski podaci) tako da ih samo ovlaštene osobe ( ovlašteni liječnici i specijalisti) smiju čitati i unositi. 
Način provjere | Upis ispravnih korisničkih podataka (korisničkog imena i lozinke)  treba rezultirati uspješnom  prijavom i omogućiti korisniku daljnji rad u sustavu. U slučaju neispravnih korisničkih podataka prijavatreba biti neuspješna i neće biti moguć rad u sustavu. 
Prioritet [1-5] | 1
Izvor | Voditelj projekta izrade aplikacije MyDoc 



Identifikator | FZ-3
-|-
Zahtjev | Sustav će omogućiti uvoz zdravstvenih podataka o registriranim studentima iz datoteke izvezene iz EHR sustava.  
Obrazloženje | Prilikom uspješno obavljene registracije i ulaska u sustav potrebno je unijeti veći broj zdravstvenih podataka o svakom registriranom korisniku. S obzirom na to da se ti podaci već postoje unutar EHR sustava, proceduru unosa podataka je moguće ubrzati uvozom podataka iz EHR sustava. 
Način provjere | Nakon prevedenog uvoza podataka, svi studenti koji su izvezeni iz EHR sustava trebaju biti trajno zapisani i vidljivi u MyDoc aplikaciji. 
Prioritet [1-5] | 1
Izvor | Voditelj projekta izrade aplikacije MyDoc 

Identifikator | FZ-4
-|-
Zahtjev | Sustav će omogućiti ručni unos podataka o studentima koji su autentificirani korisnici aplikacije. 
Obrazloženje | Prilikom uspješne autentifikacije u aplikaciju, zdravstveni podaci o studentu se uvoze iz EHR sustava. Međutim, iz različitih razloga može doći do pogrešnog ili nepotpunog uvoza podataka iz EHR sustava, pa je potrebno imati mogućnost ručnog unosa podataka u sustav.
Način provjere | Ručno uneseni studenti trebaju biti trajno zapisani i vidljivi u sustavu. 
Prioritet [1-5] | 2
Izvor | Voditelj projekta izrade aplikacije MyDoc 

Identifikator | FZ-5
-|-
Zahtjev | Sustav će omogućiti studentima pregled svojih podataka o zdravlju u aplikaciji. 
Obrazloženje | Studentima je potrebno omogućiti uvid u svoje podatke o zdravstvenom stanju kako bi mogli pratiti svoje zdravlje i donositi odluke o svojoj skrbi. 
Način provjere | Studenti koji su prijavljeni kao korisnici aplikacije imaju omogućen pregled svoji zdravstvenih podataka. Podaci moraju biti točni i po potrebi se ažuriraju od strane liječnika. 
Prioritet [1-5] | 1
Izvor | Voditelj projekta izrade aplikacije MyDoc 

Identifikator | FZ-6
-|-
Zahtjev | Sustav će omogućiti prikaz dostupnih liječnika ili specijalista koji su dostupni unutar aplikacije. 
Obrazloženje | Studenti moraju u svakom trenutku moći vidjeti liječnike ili specijaliste koji su dostupni unutar aplikacije kako bi mogli odabrati čiju uslugu mogu koristiti. 
Način provjere | Popis liječnika i specijalista upisanih u sustav treba biti vidljiv studentima. 
Prioritet [1-5] | 2
Izvor | Voditelj projekta izrade aplikacije MyDoc 

Identifikator | FZ-7
-|-
Zahtjev | Sustav će omogućiti prikaz dostupnih paketa pretplate koji su mogući unutar aplikacije.
Obrazloženje | Studenti moraju u svakom trenutku moći vidjeti koji paketi pretplate su dostupni, po kojim cijenama i s kojim mogućnostima, kako bi znali koje su im mogućnosti i pogodnosti dostupne za pojedine pakete usluga. 
Način provjere | Popis dostupnih paketa treba biti vidljiv studentima. 
Prioritet [1-5] | 1
Izvor | Voditelj projekta izrade aplikacije MyDoc 


Identifikator | FZ-8
-|-
Zahtjev | Sustav će izraditi izvještaj s popisom liječnika ili specijalista čije se usluge najčešće koriste ili najmanje koriste.
Obrazloženje | Prije odabira neke od usluga telemedicine, studenti će imati mogućnost prikaza izvještaja s popisom liječnika čije se usluge najmanje ili najviše koriste kako bi se mogli orijentirati čije usluge su im najpodobnije. Izvještaj može služiti i kao smjernica o tome koje usluge su potrebnije na aplikaciji i one koje nisu toliko potrebne. 
Način provjere | Na popisu moraju biti svi liječnici čije je usluge koristio barem jedna student. Također na popisu ne smije biti niti jedan liječnik kojeg nije posjetio niti jedan student. 
Prioritet [1-5] | 3
Izvor | Voditelj projekta izrade aplikacije MyDoc i osiguravajuća društva 

Identifikator | FZ-9
-|-
Zahtjev | Sustav aplikacije će omogućiti ispis rezultata mjesečnog korištenja aplikacije. Pri tome za svakog korisnika će biti vidljivo koliko je često koristio pojedine usluge, koje liječnike ili specijaliste je posjećivao i koje zdravstvene probleme je najčešće imao. 
Obrazloženje | Po završetku mjeseca jako je važno za investitore kao i za zdravstvene ustanove da imaju pregled statistike aplikacije. To im omogućava da procjene  je li  investiranje i daljnji razvoj aplikacije obećavajuć, kao i zdravstvenim ustanovama da imaju pregled podataka o tome s kojim se zdravstvenim problemima najčešće susreću studenti, koja specijalizacija liječnika je najpotrebnija i koliko je liječenje efikasno. 
Način provjere | Na popisu moraju biti studenti koji su autentificirani korisnici aplikacije i koji su upotrijebili neku od dostupnih usluga barem jednom unutar mjeseca. Na popisu ne smiju biti studenti koji nisu koristili aplikaciju. Svi prikazani podaci i statistike trebaju odgovarati stvarnom stanju. 
Prioritet [1-5] | 4
Izvor | Osiguravajuća društva i investitori sustava MyDoc


## 3.1.	Dinamika realizacije zahtjeva (engl. Apportioning of requirements)
### U inicijalnoj verziji softvera bit će realizirani samo zahtjevi s najvećim prioritetom. 
To uključuje:

* FZ-1: Sustav će omogućiti pristup samo autentificiranim korisnicima. 

* FZ-2: Sustav će omogućiti pristup samo prijavljenim korisnicima. 

* FZ-3: Sustav će omogućiti uvoz zdravstvenih podataka o registriranim studentima iz datoteke izvezene iz EHR sustava.  

* FZ-4: Sustav će omogućiti ručni unos podataka o studentima koji su autentificirani korisnici aplikacije. 

* FZ-5: Sustav će omogućiti studentima pregled svojih podataka o zdravlju u aplikaciji. 

* FZ-6: Sustav će omogućiti prikaz dostupnih liječnika ili specijalista koji su dostupni unutar aplikacije. 

* FZ-7: Sustav će omogućiti prikaz dostupnih paketa pretplate koji su mogući unutar aplikacije.


### U narednim verzijama planirana je realizacija ostalih zahtjeva:

* FZ-8:Sustav će izraditi izvještaj s popisom liječnika ili specijalista čije se usluge najčešće koriste ili najmanje koriste.

* FZ-9:Sustav aplikacije će omogućiti ispis rezultata mjesečnog korištenja aplikacije. Pri tome za svakog korisnika će biti vidljivo koliko je često koristio pojedine usluge, koje liječnike ili specijaliste je posjećivao i koje zdravstvene probleme je najčešće imao.

# 4. Nefunkcionalni zahtjevi 
## 4.1 Izgled softvera 

* NFZ-1 – Sustav će interakciju s korisnikom provoditi preko grafičkog sučelja.
* NFZ-2 – Sustav će pratiti formalan/korporativni stil grafičkog sučelja.

## 4.2 Izvođenje softvera i okruženje 

* NFZ-3 – Sustav treba raditi na računalima s instaliranim Windows 8, Windows 10 ili novijim operacijskim sustavom

## 4.3 Sigurnost i privatnost 

* NFZ-4 – Sustav će samo liječnicima omogućiti ažuriranje i promjenu podataka o zdravstvenom stanju studenata 

## 5. Skice zaslona 
### 5.1. Skica zaslona za registraciju u sustav
[![Registracija](https://github.com/foivz/pi2024-zadace-MarkoSokser/assets/162346998/a0ec3f75-09a8-4a1f-a669-91651a6eac13)](https://github.com/foivz/pi2024-zadace-MarkoSokser/assets/162346998/a0ec3f75-09a8-4a1f-a669-91651a6eac13)

### 5.2. Skica zalona za prijavu u sustav 
[![Prijava](https://github.com/foivz/pi2024-zadace-MarkoSokser/assets/162346998/fada2ea9-5d4e-45a8-8f42-c32f01b9665e)](https://github.com/foivz/pi2024-zadace-MarkoSokser/assets/162346998/fada2ea9-5d4e-45a8-8f42-c32f01b9665e)


### 5.3. Skica zaslona za odabir dostupnih paketa pretplate 
[![Paketi](https://github.com/foivz/pi2024-zadace-MarkoSokser/assets/162346998/ee003bd5-a6bd-4798-8013-3264fa37e381)](https://github.com/foivz/pi2024-zadace-MarkoSokser/assets/162346998/ee003bd5-a6bd-4798-8013-3264fa37e381)


### 5.4. Skica zaslona za pregled osobnih zdravstvenih podataka 
[![Osobni_podaci](https://github.com/foivz/pi2024-zadace-MarkoSokser/assets/162346998/2db5d522-6622-4749-8ad6-4345a3dd240b)](https://github.com/foivz/pi2024-zadace-MarkoSokser/assets/162346998/2db5d522-6622-4749-8ad6-4345a3dd240b)


### 5.5. Skica zaslona za pregled dostupnih liječnika 
[![Liječnici](https://github.com/foivz/pi2024-zadace-MarkoSokser/assets/162346998/483fff07-5bb8-445a-8a6e-5abc1b012541)](https://github.com/foivz/pi2024-zadace-MarkoSokser/assets/162346998/483fff07-5bb8-445a-8a6e-5abc1b012541)


### 5.6. Skica zaslona za uvoz zdravstvenih podataka o studentima 
[![Uvoz_podataka](https://github.com/foivz/pi2024-zadace-MarkoSokser/assets/162346998/7a73556c-b6ac-41dd-b374-b79e5f28d0c9)](https://github.com/foivz/pi2024-zadace-MarkoSokser/assets/162346998/7a73556c-b6ac-41dd-b374-b79e5f28d0c9)
