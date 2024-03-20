# Specifikacija softverskih zahtjeva za Softver za osobnu telemedicinu

                                                                                                                         Kolegij: Programsko inžinjerstvo 
                                                                                                                         Akademska godina: 2023/2024 
                                                                                                                         Autor: Marko Sokser 
                                                                                                                         Datum:20.03.2024.

# 1.Uvod 

## 1.1 Svrha
Ovaj dokument opisuje ideju za kreiranjem inovativne aplikacije za osobnu telemedicinu pod nazivom "MyDoc". Aplikacija je primarno namjenjena studentima i ona im omogućuje pregled dostupnih liječnika opće prakse te mogućnost pregleda kroz nekoliko klikova miša eliminirajući redove čekanja i nepotrebni stres.  

Sama struktura dokumenta se temelji na predlošku definiranom u dokumentu IEEE 830-1998
Recommended Practice for Software Requirements Specifications
_______
Ciljanja publika: 
* studneti 
* liječnici 
* osiguravajuće kuće 
______
Korisnici dokumenta: 
* programeri koji će razviti aplikaciju 
* grafički dizajneri koji će dizajnirati izgled aplikacije 
* menađeri proizvoda koji trebaju razumijeti kontekst i funkcionalnost aplikacije 
* invenstitori koji će temeljem dokumenta procijeniti hoće li uložiti u njen razvoj 
* studenti koji će koristiti aplikaciju 
* liječnici koji će biti dostupni na aplikaciji 
* vlasnici osiguravajućih tvrtki 
_____

## 1.2 Opseg 

### Problemska domena: 
Primarna briga je dostupnost zdravstvene skrbi za studente. Pomoću aplikacije "MyDoc" namjeravaju se riješiti problemi s kojima se studenti suoćavanju u pristupu zdravstvenoj zaštiti. 
Neki od tih problema su dugo vrijeme čekanja gdje čekanja na termin kod lječnika može trajati tjednima što je jako problematično za studente pogotovo ako se suočavaju sa naglim zdravstvenim problemima. 
Udaljenost od liječnika također predstavlja problem za studente, zbog udaljenosti od svog mjesta prebivališta studenti rijetko imaju mogućnost pristupa svom liječniku opće prakse, što im uvelike otežava praćenje njihovog zdravstvenog stanja. 
Česta pojava je oklijevanje da se traži pomoć, studenti zbog velike količine obaveza često zanemaruju svoje vlastito zdravlje i uz ostale probleme često dolaze točke gdje zanemaruju svoje zdravlje. 
_____
### Kontekst: 
Aplikacija je dizajnirana na način koji će studentima pružiti jednostavnu, praktičnu, brzu i pristupačnu zdravstvenu zaštitu. Dostupna je svim studentima, bez obzira na odabir fakulteta, godinu studiranja ili status studenske iskaznice.
Okruženje aplikacije je pretežito virtualno i eliminira potrebu za fizičim posjetima ambulantama i klinikama, osim u specifičnim slučajevima koji to zahtjevaju. Dostupna je na mobilnim platformama (Andorid, iOS) i desktopu. 
______
### Naziv softverskog riješenja: 
Aplikacija "MyDoc", verzija 1.1 
______ 
### Vrsta riješenja: 
Aplikacija "MyDoc" je potpunovo novo i inovativno softversko riješenje. 
______ 
### Funkcionalnosti: 
#### Softver će raditi: 
1. Korisničko sučelje: omogućuje korisnicima jednostavan pristup aplikaciji, dostupnim uslugama i paketima
2. Registracija : omogućena registracija putem korisničkog imena i lozinke i potvrdu prijave kako bi se provjerili uneseni podaci 
3. Prijava: temeljem podataka za registraciju vrši se prijava u aplikaciju i ulazak u sustav 
4. Odabir paketa usluga: potreban pregled svih dostupnih usluga i paketa i njihov odabir prema želji
5. Zakazivanje konzultacija ili pregleda: potrebno omogućiti korisnicima zakazivanje konzultacija ili pregleda s lječnicima, uz sve potrebne informacije oko termina i dostupnih lječnika
6. Praćenje zdravstvenog stanja pacijenta: potrebno omogućiti korisnicima praćenje njihovog zdravstvenog stanja, uz prikaz napredovanja ili poboljšanja tog stanja
7. Praćenje usluga ili paketa: implementirati mogućnost praćenja odabranih paketa, njihovih beneficija kao i vremena trajanja paketa i obavještavanje o njihovom isteku
8. Integracija mogućnosti sastanaka preko video konferencija: omogućiti neku platformu poput Zoom-a za konzultacije preko video poziva
9. Administracija korisničkih računa: osigurati administratorima upravljanje i pristup korisničkih podataka, dostupnih paketa, popusta i usluga.
10. Generiranje izvještaja: osigurati staranje izvještaja na temelju kojih se prate preformanse i trenodvi usluga i paketa
11. Sigurnost podataka: Potrebno osigurati visoke standarde sigurnosti kako bi se zaštitili osobni podaci korisnika, transakcije i medicinske informacije
12. Testiranje: testirati funkcionalnost aplikacije koristeći razne testere, beta verziju aplikacije, kako bi se osiguralo da sve komponente aplikacije rade ispravno
13. Korisnička podrška: osmisliti sustav korisničke podrške koji će odgovarati na pitanja korisnika ili će se baviti riješavanjem problema nastalih unutar same aplikacije.
________
#### Softver neće raditi: 
1. Dijagnoza i liječenje složenih bolesti: aplikacija nije dizajnirana za dijagnosticiranje ili liječenje složenih bolesti, za to se korisniku preporuča da se obrati svom liječniku opće prakse. 
2. Fizički pregled: aplikacija ne može nadomijestiti fizičke preglede kod liječnika u svim mogućim scenarijima i slučajevima. 
3. Izdavanje recepata: prema zakonskim regulativama, recepte za lijekove može izdavati samo ovlašteni liječnik prilikom obavljenog fizičkog pregleda. 
4. Pružanje psihološke skrbi: usluge unutar aplikacije nisu orijentirane na pružanje psihološke skrbi, korisicima koji se suoćavaju sa takvim problemima se preporuča da se obrate psihologu ili psihijatru. 
5. Savršenstvo: cilj aplikacije je da bude što korisnija i funkcionalnija, ali ne postoji savršeno programsko rješenje, zbog toga postoji mogućnost da se u aplikaciji pojave greške ili smetnje kao i da ne odgovori na sve potrebe i zahtjeve korisnika. 
______
#### Dobrobiti i unaprijeđenja : 
Za studente: poboljšani pristup zdravstvenoj skrbi, ušteda vremena i novca, rano otkrivanje i prevencija bolesti, poboljšanja edukacija o zdravlju. 

Za zdravstveni sustav: smanjenje opterećenja preusmjeravanjem pacijenata koji nemaju hitnih problema, poboljšana efikasnost optimizacijom vremena liječnika i resursa, poboljšanja dostupnost zdravstvene skrbi u ruralnim područjima. 

Za osiguravajuća društva: smanjenje troškova zbog ranijih dijagnoza i bržih prevencija bolesti, poboljšana kontrola troškovima zbog praćenja korištenja usluge putem aplikacije, poboljšano zadovoljstvo klijenata pružanjem brže i efikasnije usluge.
______





## 1.3 Definicije,akrinomi i skraćenice 
## 1.4 Reference 
## 1.5 Struktura dokumenta 

# 2.Općeniti Opis
## 2.1 Perspektiva proizvoda 
## 2.2 Funkcije proizvoda
## 2.3 Karakteristike korisnika 
## 2.4 Ograničenja 
## 2.5 Pretpostavke i ovisnosti 
## 2.6 Ostalo 

# 3. Funkcionalni zahtjevi 
## 3.1.	Dinamika realizacije zahtjeva (engl. Apportioning of requirements)

# 4. Nefunkcionalni zahtjevi 
## 4.1 Izgled softvera 
## 4.2 Sigurnost i privatnost 