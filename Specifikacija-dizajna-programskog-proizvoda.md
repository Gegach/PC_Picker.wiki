# 2. Specifikacija dizajna programskog proizvoda "PC Picker"

U ovom dokumentu ćemo prikazati sve identificirane slučajeve korištenja sustava PC Picker, koji obuhvaćaju sve funkcionalnosti definirane u dokumentu "Specifikacija softverskih zahtjeva". Također ćemo odabrati dva slučaja korištenja koje ćemo detaljnije obraditi te prikazati pripadajuće dijagrame slijeda, aktivnosti i klasa. Na poslijetku prikazati ćemo kompletan dijagram klasa i kompletan model podataka u kontekstu dva odabrana slučaja korištenja.

## 2.1. Opis slučajeva korištenja

![Slika 1. Dijagram slučajeva korištenja](https://github.com/Gegach/PC_Picker/blob/main/PC%20Picker/Documentation/Dijagram%20slu%C4%8Dajeva%20kori%C5%A1tenja.JPG) *Slika 1. Dijagram slučajeva korištenja*

Dijagram slučajeva korištenja (Slika 1.) prikazuje kako su povezani sudionici PC Picker-a s njegovim funkcionalnostima te kako su međusobno povezane određene funkcionalnosti. Funkcionalnosti i sudionike smo odredili u dokumentu [[Specifikacija softverskih zahtjeva|Specifikacija softverskih zahtjeva]]. Dakle kupac može pretraživati dostupne računalne komponente (FZ-1), pretraživati unaprijed definirane konfiguracije (FZ-2), pregledavati konfiguracije (FZ-3) i sastavljati vlastite konfiguracije (FZ-9). Kupac također nakon sastavljanja konfiguracije dobiva opciju slanja konfiguracije na e-mail (FZ-11) i spremanja konfiguracije u sustav (FZ-10) te dvije funkcionalnosti su opcionalne te ih iz tog razloga povezujemo s FZ-9 vezom <<Extend>>. Također tijekom sastavljanja konfiguracije kupac indirektno koristi automatsku provjeru kompatibilnosti (FZ-7) PC Picker-a što je obavezan dio FZ-9 te iz tog razloga FZ-9 povezujemo s FZ-7 vezom <<include>>. Na dalje FZ-10 povezujemo s potvrđivanjem konfiguracije (FZ-8) vezom <<include>> zato što je nakon spremanja konfiguracije obavezno da zaposlenik potvrdi tu konfiguraciju. Zaposlenik upravlja komponentama (FZ-4) i upravlja konfiguracijama (FZ-12). Vlasnik generira izvještaje (FZ-6) i pregledava statističke podatke (FZ-5). FZ-1, FZ-2, FZ-3, FZ-4, FZ-5 i FZ-6 su samostalni slučajevi korištenja odnosno oni su povezani samo sa svojim akterima.

## 2.2 Specifikacija slučaja korištenja "Upravljanje komponentama"

U ovom poglavlju ćemo detaljno opisati prvi odabrani slučaj korištenja. Detaljno ćemo specificirati UC1 kako bismo definirali koji su sudionici te što sve podrazumijeva UC1. Biti će priložene skice ekrana, dijagram slijeda, dijagram aktivnosti te naposljetku dijagram klasa za UC1.

### 2.2.1 Detaljna specifikacija "Upravljanje komponentama"

Naziv | Opis
-|-
Naziv | Upravljanje komponentama
Kratki opis | Zaposlenik putem sučelja sustava PC Picker upravlja računalnim komponentama. Omogućene su CRUD operacije (dodavanje, pregled, izmjena i brisanje) nad komponentama pohranjenima u bazi podataka. Svaka komponenta može pripadati jednoj od kategorija: procesor, matična ploča, grafička kartica, memorija ili pohrana.
Sudionici | Zaposlenik
Okidači | Zaposlenik pokreće radnju odabirom opcije: „Dodaj”, „Uredi”, „Obriši”, „Detalji” ili odabirom filtera ili pretraživanjem.
Preduvjet | Zaposlenik je prošao autentikaciju
Stanje sustava nakon uspješnog izvršenja | Baza podataka je ažurirana u skladu s izvršenom operacijom; lista prikazanih komponenti reflektira aktualno stanje.
Iznimke | - Neispravan unos kod dodavanja ili uređivanja (npr. prazna obavezna polja, krivi tip podatka) - Pokušaj brisanja nepostojeće ili već izbrisane komponente - Neodabran redak u tablici prilikom zahtjeva za uređivanjem, brisanjem ili prikazom detalja
Stanje sustava nakon pojave iznimke | - Forma ostaje otvorena - Prikazuje se jasna poruka o grešci - Ističu se neispravna polja (ako je primjenjivo) - Ne dolazi do promjena u bazi podataka
Standardni proces | 1. Zaposlenik otvara formu za upravljanje komponentama. <br> 2. Sustav učitava sve komponente i prikazuje ih. <br> 3. Zaposlenik može: koristiti filtriranje po kategoriji, koristiti "Search bar" za pretragu po nazivu, odabrati jednu od opcija: „Dodaj“, „Uredi“, „Obriši“, „Detalji“, „Statistika“ <br> 4. Ako odabere Dodaj: otvara se forma za dodavanje bez predodabranog objekta, Uredi: otvara se forma za uređivanje s prethodno odabranim objektom i mogućnošću izmjene, Obriši: briše se odabrana komponenta iz sustava, Detalji: otvara se forma za čitanje u read-only načinu rada, Statistika: otvara se forma za prikaz statistike za odabranu komponentu. <br> 5. Sustav validira unos. <br> 6. Ako je unos ispravan, poziva se odgovarajuća metoda repozitorija (AddComponent, UpdateComponent, DeleteComponent). <br> 7. Sustav prikazuje poruku o uspjehu i ažurira prikaz komponenata.
Alternativni proces | **A** <br> 1. Koraci 1-4 kao u standardnom tijeku <br> 2. Zaposlenik unosi neispravne ili nepotpune podatke <br> 3. Sustav otkriva grešku i prikazuje se poruka greške <br> 4. Forma ostaje otvorena dok zaposlenik ne ispravi podatke. <br> **B** <br> 1. Zaposlenik klikne na "Obriši" bez da je označena komponenta. <br> 2. Sustav prikazuje poruku pogreške. <br> 3. Sustav ne izvršava brisanje te ostaje na istoj formi. <br> **C** <br> 1. Zaposlenik nije odabrao niti jednu komponentu <br> 2. Prilikom pokušaja dohvaćanja detalja ili brisanja, sustav ne pronalazi komponentu u bazi. <br> 3. Prikazuje se poruka greške <br> 4. Sustav ostaje na formi.

### 2.2.2 Skice ekrana za "Upravljanje komponentama"

U ovom poglavlju su priložene skice ekrana za slučaj korištenja "Upravljanje komponentama".

![Slika 2.](https://github.com/Gegach/PC_Picker/blob/main/PC%20Picker/Documentation/Pregled%20komponenti.JPG) *Slika 2. Skica ekrana za pregled liste komponenti*

![Slika 3.](https://github.com/Gegach/PC_Picker/blob/main/PC%20Picker/Documentation/Dodavanje%20nove%20komponente.JPG) *Slika 3. Skica ekrana dodavanja nove komponente*

![Slika 4.](https://github.com/Gegach/PC_Picker/blob/main/PC%20Picker/Documentation/Uredivanje%20komponente.JPG) *Slika 4. Skica ekrana uredivanja komponente*

![Slika 5.](https://github.com/Gegach/PC_Picker/blob/main/PC%20PickerDocumentation/Brisanje%20komponente.JPG) *Slika 5. Skica ekrana brisanja komponente*

### 2.2.3 Dijagram slijeda "Upravljanje komponentama"

U ovom poglavlju ćemo prikazati dinamički tijek aktivnosti i interakcije između sudionika i objekata u slučaju korištenja "Upravljanje komponentama" odnosno detaljno ćemo opisati kroz dijagram slijeda kako zaposlenik upravlja komponentama u sustavu PC Picker.

![image](https://github.com/Gegach/PC_Picker/blob/main/PC%20Picker/Documentation/Dijagram%20slijeda%20UC1.jpg) *Slika 6. Dijagram slijeda "Pregled komponenti"*

![image](https://github.com/Gegach/PC_Picker/blob/main/PC%20Picker/Documentation/Dijagram%20slijeda%20UC1%20-%20dodavanje.jpg) *Slika 7. Dijagram slijeda "Dodavanje komponente"*

![image](https://github.com/Gegach/PC_Picker/blob/main/PC%20Picker/Documentation/Dijagram%20slijeda%20UC1%20-%20a%C5%BEuriranje.jpg) *Slika 8. Dijagram slijeda "Ažuriranje komponente"*

![image](https://github.com/Gegach/PC_Picker/blob/main/PC%20Picker/Documentation/Dijagram%20slijeda%20UC1%20-%20brisanje.jpg) *Slika 9. Dijagram slijeda "Brisanje komponente"*

Dijagrami slijeda za upravljanje komponentama prikazuju interakciju između zaposlenika i sustava prilikom upravljanja računalnim komponentama u sustavu PC Picker. Proces započinje time što zaposlenik otvara formu za upravljanje komponentama, nakon čega sustav dohvaća podatke iz baze i prikazuje trenutni katalog komponenti. Zaposlenik tada bira željenu akciju — može dodavati novu komponentu, uređivati postojeću, brisati je ili pregledavati detalje.

U slučaju dodavanja, sustav otvara formu za unos nove komponente, a zaposlenik unosi potrebne informacije. Nakon unosa, sustav provodi validaciju podataka te, ako su podaci ispravni, sprema novu komponentu u bazu podataka. Za uređivanje, zaposlenik bira komponentu, sustav učitava postojeće podatke i prikazuje ih u formi za izmjenu. Nakon što zaposlenik izvrši promjene i potvrdi ih, sustav ponovno validira i ažurira podatke u bazi.

Kod brisanja, sustav traži potvrdu zaposlenika prije nego što ukloni komponentu iz baze. Ako komponenta ne postoji, sustav odmah obavještava zaposlenika o grešci. Pregled detalja omogućava zaposleniku da vidi sve specifične informacije o odabranoj komponenti bez mogućnosti izmjene.

U slučaju bilo kakvih pogrešaka, kao što su neispravni unosi ili pokušaj brisanja nepostojeće komponente, sustav prikazuje odgovarajuću poruku o grešci i omogućava zaposleniku da ispravi podatke bez gubitka unesene informacije. Nakon svake uspješne akcije, sustav ažurira prikaz komponenti kako bi zaposlenik imao uvijek točan i ažuran pregled.

### 2.2.4 Dijagram aktivnosti "Upravljanje komponentama"

Dijagramom aktivnosti ćemo prikazati tijek aktivnosti i odluka kroz koje PC Picker i zaposlenik prolaze tijekom izvođenja slučaja korištenja "Upravljanje komponentama". 

![image](https://github.com/Gegach/PC_Picker/blob/main/PC%20Picker/Documentation/Dijagram%20aktivnosti%20UC1.jpg) *Slika 7. Dijagram aktivnosti "Upravljanje komponentama"*

"Swimlaneovima" (Zaposlenik i PC Picker) su prikazane zone odgovornosti odnosno razdvojene su akcije koje izvodi zaposlenik i akcije koje izvodi PC Picker. U ovom slučaju korištenja dolazi do jedne odluke odnosno grananja koje je prikazano dijamantom; PC Picker odlučuje jesu li podaci ispravni te postupa prikladno s odgovorom. Akcije (kućice) se odvijaju jedna po jedna u smjeru strelica.

### 2.2.5 Dijagram klasa "Unos nove komponente"

Pomoću dijagrama klasa ćemo prikazati statičku strukturu sustava kroz klase (Osoba, Zaposlenik, Komponenta, RepozitorijKomponenta, SlojZaPristupBazi i FormaZaUnosKomponente), atribute tih klasa, npr. za klasu Vlasnik: +KorisnickoIme : string (+ -> vidljivost, KorisnickoIme -> naziv, string -> tip podataka), operacije klasa (metode odnosno funkcionalnosti koje klase izvršavaju), npr. za klasu FormZaPrikazKomponente -Load() : void (- -> vidljivost, Load -> naziv, () -> parametri, void tip podataka koje metoda daje kao rezultat) i odnose između klasa.

![image](https://github.com/Gegach/PC_Picker/blob/main/PC%20Picker/Documentation/Dijagram%20klasa%20UC1.jpg) *Slika 8. Dijagram klasa "Unos nove komponente"*

Zaposlenik nasljeđuje sve atribute i metode klase Osoba (prikazano praznom strelicom). FormZaUnosKomponente agregira RepozitorijKomponenta (prikazano praznim dijamantom) što znači da forma koristi repozitorij, ali njihovi životni ciklusi nisu povezani. Isto tako vrijedi RepozitorijKomponenta agregira SlojZaPristupBazi. RepozitorijKomponenta kompozira Komponentu (prikazano punim dijamantom) odnosno repozitorij stvara i upravlja objektima komponenti što znači da ako se repozitorij obriše, obrisat će se sve komponente koje je taj repozitorij stvorio.

## 2.3 Specifikacija slučaja korištenja "Prikaz statističkih podataka"

U ovom poglavlju ćemo detaljno opisati drugi odabrani slučaj korištenja. Detaljno ćemo specificirati UC2 kako bismo definirali koji su sudionici te što sve podrazumijeva UC2. Biti će priložene skice ekrana, dijagram slijeda, dijagram aktivnosti te naposljetku dijagram klasa za UC2.

### 2.3.1 Detaljna specifikacija "Prikaz statističkih podataka"
Naziv | Opis
-|-
Naziv | Prikaz statističkih podataka
Kratki opis | Sustav će prikazati statističke podatke o najčešće odabranim računalnim komponentama. Statistički podaci se prikazuju za jednu odabranu komponentu. Statističke podatke vlasnik koristi za analiziranje trendova i popularnosti komponenti.
Sudionici | Zaposlenik
Okidači | Zaposlenik odabire opciju za prikaz statističkih podataka
Preduvjet | Zaposlenik je prošao autentikaciju <br> Komponente i konfiguracije su evidentirane u sustav <br> Komponentama je dodijeljen broj biranja
Stanje sustava nakon uspješnog izvršenja | Prikazani su statistički podaci
Iznimke | Nije primjenjivo
Stanje sustava nakon pojave iznimke | Nije primjenjivo
Standardni proces | (1) Zaposlenik odabire opciju "Statistički podaci" unutar forme za prikaz komponenti <br> (2) Sustav dohvaća podatke o komponentama <br> (3) Sustav sortira komponente prema učestalosti biranja <br> (4) Sustav prikazuje najbiranije komponente uz broj biranja pojedine komponente <br> (5) Zaposlenik pregledava prikazanu statistiku <br> (6) Zaposlenik odabire opciju "Zatvori prikaz" <br> (7) Sustav zatvara prikaz 
Alternativni procesi | Nije primjenjivo

### 2.3.2 Skice ekrana za "Prikaz statističkih podataka"

U ovom poglavlju su priložene skice ekrana za slučaj korištenja "Prikaz statističkih podataka". Prikazana je opcija gdje vlasnik odabire pregledati statističke podatke i sam izgled ekrana tijekom prikaza statističkih podataka.

![image](https://github.com/Gegach/PC_Picker/blob/main/PC%20Picker/Documentation/Skica%20zaslona%20za%20prikaz%20ra%C4%8Dunalnih%20komponenti.JPG) *Slika 9. Skica ekrana za prikaz opcije "Statistički podaci"*

![image](https://github.com/Gegach/PC_Picker/blob/main/PC%20Picker/Documentation/Skica_statistika%20prikaz.JPG) *Slika 10. Skica ekrana prikaza statističkih podataka*

### 2.3.3 Dijagram slijeda "Prikaz statističkih podataka"

U ovom poglavlju ćemo prikazati dinamički tijek aktivnosti i interakcije između sudionika i objekata u slučaju korištenja "Prikaz statističkih podatka" odnosno detaljno ćemo opisati kroz dijagram slijeda kakav je tijek slučaja korištenja "Prikaz statističkih podataka".

![image](https://github.com/Gegach/PC_Picker/blob/main/PC%20Picker/Documentation/Dijagram%20slijeda%20UC2.jpg) *Slika 11. Dijagram slijeda "Prikaz statističkih podataka"*

Prema dijagramu možemo vidjeti da na početku vlasnik odabire opciju "Statistički podaci" te forma nakon toga pokreće prikazivanje statistike što uključuje komuniciranje s repozitorijem statistike koji uspostavlja vezu s bazom podataka preko sloja za pristup bazi; nakon uspostavljanja veze dohvaća komponente te ih sortira prema učestalosti odabira; repozitorij rezultate vraća formi koja zatim prikazuje te rezultate. Naposljetku vlasnik odabire opciju "Zatvori prikaz" te forma zatvara prikaz statistike.

### 2.3.4 Dijagram aktivnosti "Prikaz statističkih podataka"

Dijagramom aktivnosti ćemo prikazati tijek aktivnosti i odluka kroz koje PC Picker i vlasnik prolaze tijekom izvođenja slučaja korištenja "Prikaz statističkih podataka".

![image](https://github.com/Gegach/PC_Picker/blob/main/PC%20Picker/Documentation/Dijagram%20aktivnosti%20UC2.jpg) *Slika 12. Dijagram aktivnosti "Prikaz statističkih podataka"*

Redundantno je opisivati ovaj dijagram aktivnosti. Pogledajte poglavlje [2.2.4](#224-dijagram-aktivnosti-unos-nove-komponente).

### 2.3.5 Dijagram klasa "Prikaz statističkih podataka"

Pomoću dijagrama klasa za slučaj korištenja "Prikaz statističkih podataka" ćemo prikazati statičku strukturu sustava kroz klase, atribute tih klasa, operacije klasa i odnose između klasa.

![image](https://github.com/Gegach/PC_Picker/blob/main/PC%20Picker/Documentation/Dijagram%20klasa%20UC2.jpg) *Slika 13. Dijagram klasa "Prikaz statističkih podataka"*

Vlasnik nasljeđuje Osoba. FormazaPrikazKomponente agregira/koristi RepozitorijStatistikaKomponenta. RepozitorijStatistikaKomponenta agregira odnosno čita podatke iz Komponenta te koristi/agregira SlojZaPristupBazi 

## 2.4 Kompletan dijagram klasa

U ovom poglavlju ćemo prikazati klase, njihove metode i atribute te međusobne odnose slučajeva korištenja "Unos nove komponente" i "Prikaz statističkih podataka" na jednom dijagramu.

![image](https://github.com/Gegach/PC_Picker/blob/main/PC%20Picker/Documentation/Kompletan%20dijagram%20klasa.jpg) *Slika 14. Kompletan dijagram klasa*

Možemo primijetiti da su klasa Osoba, Komponenta i SlojZaPristupBazi zajedničke klase dvaju dijagrama klasa. Prikazana su dva aktera (Zaposlenik, Vlasnik) te njihova nadklasa Osoba. Prikazani su repozitoriji odnosno servisi koji kontroliraju komunikaciju formi i baze podataka. Također su prikazane forme preko kojih vlasnik i zaposlenik komuniciraju s PC Picker-om te je prikazan SlojZaPristupBazi koji predstavlja servis koji ograđuje samu bazu od sustava. 

## 2.5 Kompletan model podataka

Naposljetku prikazati ćemo kompletan model podataka koji nam služi kao konceptualni prikaz baze podataka preko entiteta (tablice), atributa (stupci tablice) i relacije (veze između tablica).

![image](https://github.com/Gegach/PC_Picker/blob/main/PC%20Picker/Documentation/Kompletan%20model%20podataka.jpg) *Slika 15. Kompletan model podataka* 

Ovdje je potrebno napomenuti da je entitet VrstaKomponente zamjena za klase "Processor", "Motherboard", itd. radi jednostavnosti i preglednosti; naime oni svi imaju istu vezu s "Component" samo što se razlikuju po atributima (tehničkim specifikacijama).