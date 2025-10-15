# 1. Specifikacija softverskih zahtjeva za softver za odabir računalnih komponenata i sastavljanje računala u trgovini informatičke opreme

**Kolegij:** Programsko inženjerstvo  
**Akademska godina:** 2024./2025.  
**Autor:** Dorijan Gegač  
**Datum:** 23.03.2025  

## 1. Uvod
### 1.1. Svrha
Svrha ovog dokumenta je definiranje funkcionalnih i nefunkcionalnih zahtjeva za softversko rješenje koje pomaže kupcima pri odabiru i sastavljanju računalnih konfiguracija. Namijenjen je razvojnom timu samog softverskog rješenja te klijentu koji je vlasnik IT trgovine. Dakle razvojni tim i vlasnik moraju pročitati te razumjeti ovaj dokument.

### 1.2. Opseg
Naime vlasnik IT trgovine se trenutno suočava s čestim izazovima kod pružanja pomoći kupcima s odabirom računalnih komponenata i njihovom sastavljanju; trenutno kupci dolaze s slabim tehničkim znanjem i nesigurnošću u kompatibilnost dijelova što često dovodi do odustajanja od kupnje ili reklamacija nakon kupnje. Uz to značajno se opterećuju resursi zaposlenika zbog dugotrajnog i ručnog savjetovanja korisnika. Dakle zaključak je da proces odabira računalnih komponenti i njihovo sastavljanje trenutno smanjuje operativnu učinkovitost i povećava troškove poslovanja te se iz tog razloga izrađuje softversko rješenje "PC Picker" koji će automatizirati pojednostaviti spomenuti proces. Softver pod nazivom "PC Picker" će se koristiti unutar poslovnica IT trgovine putem kiosk računala. Cilj PC Picker-a je pojednostaviti i ubrzati savjetovanje kupaca pri odabiru računalnih komponenti uz pružanje pouzdanosti i maksimalne podrške kroz cijeli proces, a s druge strane će PC Picker uštediti resurse zaposlenika i povećati efikasnost poslovanja IT trgovine. PC Picker će uključivati opcije za pregled unaprijed definiranih računalnih konfiguracija koje će biti moguće filtrirati prema različitim namjenama ili pregled svih dostupnih komponenti za personalizirano slaganje računala.

### 1.3. Definicije, akronimi i skraćenice
_IT trgovina_ - trgovina informatičkom opremom  
_Računalna komponenta_ - pojedini fizički dio računala   
_Kompatibilnost računalnih komponenti_ - pravila koja definiraju kako računalni dijelovi moraju biti međusobno usklađeni  
_Kiosk računala_ - računalna stanica koja je dostupna kupcima u trgovini  
_Računalna konfiguracija_ - skup računalnih komponenti koje čine jednu cjelinu odnosno jedno računalo za specifične svrhe  
_HTTP_ - sigurnosni internetski protokol  
_API_ - sučelje koje omogućava komunikaciju između različitih programa ili sustava

### 1.4. Reference
1. "830-1998 - IEEE Recommended Practice for Software Requirements Specifications." IEEE, 1998. [Online]. Dostupno: http://ieeexplore.ieee.org/servlet/opac?punumber=5841
2. Dokument s korisničkim zahtjevima vlasnika IT trgovine

### 1.5. Struktura dokumenta 
Slijedi _poglavlje 2_ u kojem PC Picker-u dajemo kontekst odnosno definiramo kako će PC Picker međudjelovati s drugim sustavima, hardverom, komunikacijskim tehnologijama te samim korisnicima. Na dalje opisat ćemo osnovne funkcije PC Picker-a, karakteristike korisnika i ograničenja na koja ćemo možda naići tijekom razvoja PC Picker-a.  
U _poglavlju 3_ ćemo definirati funkcionalne zahtjeve PC Picker-a koje će dizajneri i programeri koristiti kako bi mogli započeti sa dizajniranjem i implementiranjem softverskog rješenja te testerima kako bi osmislili testne slučajeve.  
U _Poglavlju 4_ ćemo definirati nefunkcionalne zahtjeve PC Picker-a koji se moraju uzeti u razmatranje kod dizajniranja, implementacije i testiranja softverskog rješenja.  
U _poglavlju 5_ ćemo skicirati grafičko korisničko sučelje s svrhom vizualiziranja korisnikove interakcije s PC Picker-om.

## 2. Općeniti opis
### 2.1. Perspektiva proizvoda
PC Picker je zamišljen kao samostalan sustav implementiran na kiosk računalima u trgovinama, s mogućnošću komunikacije s bazom podataka za koju je predviđeno pohranjivanje dostupnih komponenti i računalnih konfiguracija pojedinih trgovina što znači da se predviđa decentralizirana baza zbog različite dostupnosti komponenti i konfiguracija u pojedinim poslovnicama. Predviđeno je korištenje od strane kupaca i djelatnika trgovine uz uvjet da djelatnici trgovine imaju posebne mogućnosti interakcije koje se kupcima ne nude. PC Picker nije zamjena za već postojeće softversko rješenja nego se razvija kao poboljšanje trenutnom poslovanju. Predviđeno je povezivanje PC Picker-a s API-evima i vanjskim uslugama koji pružaju informacije o kompatibilnosti računalnih komponenti radi smanjene složenosti same implementacije kroz korištenje HTTP klijenata i REST API poziva za dohvaćanje podataka iz vanjskih usluga. Predviđena je mogućnost slanja spremljene konfiguracije korisnika na korisnikov e-mail ili slanje konfiguracije zaposlenicima trgovine u PDF formatu, te smo za to predvidjeli upotrebu lokalne komunikacije unutar kioska putem internih funkcionalnosti operacijskog sustava (PDF generiranje i PowerShell naredbe).

### 2.2. Funkcije proizvoda
Budući korisnici PC Picker-a očekuju sljedeće mogućnosti:
* Pretraživanje i pregled računalnih komponenti i konfiguracija
* Kreiranje personaliziranih konfiguracija pod uvjetom da se osigura kompatibilnost
* Odabir unaprijed definiranih računalnih konfiguracija pod uvjetom kategoriziranje prema specifičnim potrebama (npr. "Gaming PC", "Uredski PC")
* Upravljanje katalogom dostupnih komponenti od strane zaposlenika
* Spremanje personalizirane računalne konfiguracije uz mogućnost slanja računalne konfiguracije na e-mail korisnika

### 2.3. Karakteristike korisnika
Korisnici koji će koristiti PC Picker su sljedeći:  
1. Kupci - širok spektar obrazovanja i pismenosti ali je fokus na kupce s osnovnom ili ograničenom tehničkom pismenošću. Kupci će često koristiti PC Picker, a potrebno je za njih postaviti ograničen pristup korisničkom sučelju, bez administrativnih ovlasti. U taj ograničen pristup korisničkom sučelju ulaze pregled i odabir računalnih konfiguracija, samostalno kreiranje konfiguracije uz provjeru kompatibilnosti, pregled cijena i tehničkih specifikacija pojedinih komponenti, ispis konfiguracije, slanje konfiguracije  
2. Zaposlenici IT trgovine - obrazovani u tehničkim znanostima s srednjom do visokom stručnom spremom uz posjedovanje visoke računalne pismenosti. Zaposlenici će često koristiti PC Picker za održavanje kataloga komponenti i konfiguracija te podršku u radu. Iz tog razloga za njih je potrebno dodijeliti višu razinu pristupa s dodatnom funkcionalnošću uređivanja podataka u sustavu i pregled korisničkih konfiguracija uz opciju potvrde kompatibilnosti.  
3. Vlasnik IT trgovine - visoko obrazovan i računalno pismen s tehničkim i poslovnim iskustvom. Vlasnik će povremeno koristiti sustav radi nadgledanja i upravljanja poslovanjem te mu je za to potreba administratorska razina s pristupom svim funkcionalnostima PC Picker-a. Dakle vlasnik ima mogućnosti uvida u izvještaje koje je predviđeno da će PC Picker generirati, uvida u statistike prodaje i konfiguracije i upravljanje korisničkim računima zaposlenika.

### 2.4. Ograničenja
Razvoj i implementacija PC Picker-a ima ograničenja koja je potrebno razmotriti. Pošto se predviđa da će PC Picker imati mogućnost slanja konfiguracija na e-mail povlači se potreba za usklađivanjem s zakonodavstvom o zaštiti privatnosi i GDPR-om. Nadalje PC Picker mora biti prilagođen za rad na kiosk računalima koja mogu imati ograničene performanse (slabiji procesor, manjak memorije, ekrani na dodir). Kupci su ciljana skupina korisnika PC Picker-a koji često imaju ograničeno tehničko znanje te iz tog razloga grafičko sučelje mora biti izrazito intuitivno. U _poglavlju 2.1._ spominjemo predviđenu upotrebu vanjskih usluga preko API-eva te iz tog razloga ovisimo o dostupnosti vanjske usluge, internetske veze i potencijalnom ažuriranju strukture odgovora API-ja, te je također potrebno proučiti uvjete korištenja API-ja i njegove GDPR aspekte. 

### 2.5. Pretpostavke i ovisnosti
Pretpostavlja se da će sve poslovnice imati dostupne kiosk računala s pristupom na internet uz dovoljne hardverske resurse za izvođenje aplikacije. Očekuje se od zaposlenika da redovito unose točne i potpune podatke. Dostupnost internetske veze je vrlo bitna ovisnost PC Picker-a te se očekuje da zaposlenici održavaju internetsku vezu na najbolji mogući način. Tijekom izrade PC Picker-a se očekuje da neće doći do drastičnih promjena u odabranim tehnologijama koje bi uzrokovale izmjenu specifikacije zahtjeva.

### 2.6. Ostalo
Za kupce je predviđeno da će imati omogućen pristup PC Picker-u na kiosk računalima bez potrebne autentifikacije zbog dinamične i često jednokratne upotrebe od strane kupaca. Za zaposlenike te vlasnika IT trgovine je predviđena autentifikacija za pristup administrativnim funkcionalnostima PC Picker-a.

## 3. Funkcionalni zahtjevi
Identifikator | FZ-1
-|-  
**Zahtjev** | Sustav će omogućiti pretraživanje određene vrste računalnih komponenti prema različitim kriterijima koje kupac odabere poput cijene, namjene i proizvođača.
**Obrazloženje** | Ovaj zahtjev kupcima omogućuje jednostavan i intuitivan način pronalaska željenih računalnih komponenti. Bitno je napomenuti da će sustav prikazivati samo jednu vrstu komponenti (procesore, grafičke kartice, tvrde diskove, mrežne kartice, ... , matične ploče).
**Način provjere** | Ova funkcionalnost će se provjeriti na način da se nakon implementacije pretraže računalne komponente prema kategorijama uz provjeru komponenti koje PC Picker ponudi nakon pretraživanja.
**Prioritet [1-5]** | 1
**Izvor** | Vlasnik IT trgovine  

Identifikator | FZ-2
-|-  
**Zahtjev** | Sustav će omogućiti pretraživanje unaprijed definiranih računalnih konfiguracija pod uvjetom da računalne konfiguracije budu kategorizirane prema specifičnim potrebama poput "Gaming PC", "Uredski PC" ili "Radna stanica za obradu videa".
**Obrazloženje** | Ovaj zahtjev kupcima dodatno olakšava proces kupnje kroz provjerene računalne konfiguracije uz specificiranje namjene tih računalnih konfiguracija.
**Način provjere** | Provjera ove funkcionalnosti će biti prikaz unaprijed definiranih računalnih konfiguracija uz provjeru točnosti računalnih konfiguracija od strane zaposlenika IT trgovine.
**Prioritet [1-5]** | 1
**Izvor** | Vlasnik IT trgovine  

Identifikator | FZ-3
-|-  
**Zahtjev** | Sustav će omogućiti prikaz svih komponenti unutar odabrane računalne konfiguracije pod uvjetom da se za komponente prikažu detalji poput naziva, proizvođača, tehničkih specifikacija, cijene i ukupne cijene računalne konfiguracije.
**Obrazloženje** | Ovaj zahtjev kupcima omogućuje jasan predgled računalne konfiguracije i njezinih komponenti kako bi im se omogućile informacije koje mogu koristiti da bi donijeli odluku o finalnoj kupnji.  
**Način provjere** | Ova funkcionalnost će se provjeriti tako da se odabere jedna od računalnih konfiguracija, te se pokrene ova funkcionalnost uz provjeru točnosti podataka koji se ponude kao rezultat.
**Prioritet [1-5]** | 1
**Izvor** | Vlasnik IT trgovine  

Identifikator | FZ-4
-|-  
**Zahtjev** | Sustav će zaposlenicima omogućiti upravljanje računalnim komponentama odnosno sustav će omogućiti unos, ažuriranje, brisanje i čitanje računalnih komponenti
**Obrazloženje** | Ovaj zahtjev omogućuje ažuriranje kataloga računalnih komponenti koje je ključno za pružanje točnih informacija kupcima.
**Način provjere** | Ova funkcionalnost će se provjeriti unutar testnog okruženja kroz obavljanje navedenih mogućnosti i provjeru ažuriranja baze podataka.
**Prioritet [1-5]** | 1
**Izvor** | Vlasnik IT trgovine  

Identifikator | FZ-5
-|-  
**Zahtjev** | Sustav će omogućiti prikaz statističkih podataka o najčešće odabranim računalnim komponentama.
**Obrazloženje** | Ovaj zahtjev omogućuje uvid u informacije koje su potrebne za razumijevanje trendova prodaje i za optimizaciju ponuda. 
**Način provjere** | Ova funkcionalnost će se provjeriti tako da se prikažu statistički podaci kroz funkcionalnost uz provjeru ispravnosti prikaza najčešće odabranih komponenti.
**Prioritet [1-5]** | 3
**Izvor** | Vlasnik IT trgovine  

Identifikator | FZ-6
-|-  
**Zahtjev** | Sustav će omogućiti generiranje izvještaja o računalnim konfiguracijama koje su kreirali kupci uključujući prikaz odabranih komponenti unutar tih konfiguracija i ukupne cijene konfiguracije.
**Obrazloženje** | Ovaj zahtjev omogućuje analiziranje preferencija kupaca i trendova prodaje.
**Način provjere** | Ova funkcionalnost će se provjeriti generiranjem izvještaja kroz ovu funkcionalnost uz provjeru točnosti prikazanih rezultata.
**Prioritet [1-5]** | 3
**Izvor** | Vlasnik IT trgovine

Identifikator | FZ-7
-|-  
**Zahtjev** | Sustav će tijekom procesa sastavljanja računalne konfiguracije automatski provjeravati kompatibilnost odabranih računalnih komponenti.
**Obrazloženje** | Ovaj zahtjev kupcima nudi osiguranje da su komponente koje su odabrali međusobno kompatibilne. Također ovaj zahtjev osigurava uvjet da PC Picker mora voditi kupca kroz sam proces odabira. 
**Način provjere** | Ova funkcionalnost će se provjeriti testiranjem različitih kombinacija odabranih komponenti uz provjeru ispravnosti upozoravajućih obavijesti PC Picker-a u slučaju nekompatibilnosti odabranih računalnih komponenti.
**Prioritet [1-5]** | 2
**Izvor** | Vlasnik IT trgovine

Identifikator | FZ-8
-|-  
**Zahtjev** | Sustav će zaposlenicima, prije završetka kupnje omogućiti finalnu potvrdu računalnih konfiguracija koje su sastavili kupci kroz pregled računalnih konfiguracija koje su kupci sastavili i spremili u sustav.
**Obrazloženje** | Ovaj zahtjev osigurava dodatnu provjeru kompatibilnosti računalnih konfiguracija koje su kreirali kupci prije samog završetka kupnje kako bi se maksimalno moguće osigurala ispravna kupnja. 
**Način provjere** | Ova funkcionalnost će se provjeriti kroz provjeru ispravnosti pregleda kreiranih računalnih konfiguracija s testiranjem krajnje potvrde od strane zaposlenika.
**Prioritet [1-5]** | 2
**Izvor** | Vlasnik IT trgovine

Identifikator | FZ-9
-|-  
**Zahtjev** | Sustav će kupcima omogućiti sastavljanje vlastitih računalnih konfiguracija
**Obrazloženje** | Ovaj zahtjev osigurava maksimalnu mogućnost personalizacije za kupca, a također i fleksibilnost ponuda IT trgovine. Ovaj zahtjev će kupcu kreirati neku dodanu vrijednost. 
**Način provjere** | Ova funkcionalnost će se provjeriti kroz sastavljanje testnih računalnih konfiguracija kroz sučelje te će se na finalnom koraku prikazati pregled sastavljene računalne konfiguracije uz ručnu provjeru ispravnosti.
**Prioritet [1-5]** | 1
**Izvor** | Vlasnik IT trgovine

Identifikator | FZ-10
-|-  
**Zahtjev** | Sustav će kupcima za računalnu konfiguraciju koju su oni sastavili omogućiti spremanje u sustav
**Obrazloženje** | Ovaj zahtjev omogućuje kupcu da spremi konfiguraciju te dok se vrati može nastaviti s sastavljanjem tokom bilo kojeg drugog dolaska. Ovim zahtjevom smanjujemo pritisak na kupca kroz proces sastavljanja računalne konfiguracije tako što može razmisliti dodatno o kupnji ili upitati zaposlenika za provjeru računalne konfiguracije koju je on sastavio.
**Način provjere** | Ova funkcionalnost će se provjeriti tako što će se testna sastavljena računalna konfiguracija spremiti u sustav te će se provjeriti pregled računalnih konfiguracija koje su sastavili kupci.
**Prioritet [1-5]** | 2
**Izvor** | Vlasnik IT trgovine

Identifikator | FZ-11
-|-  
**Zahtjev** | Sustav će kupcima omogućiti slanje njihove sastavljene konfiguracije na e-mail
**Obrazloženje** | Ovaj zahtjev daje kupcu mogućnost da računalnu konfiguraciju dodatno pregleda u bilo koje vrijeme te razmisli o finalnoj odluci. Time stvaramo dodanu vrijednost kupcu kroz smanjivanje pritiska. 
**Način provjere** | Ova funkcionalnost će se provjeriti tako što će se testna sastavljena računalna konfiguracija poslati na testerov e-mail te će tester provjeriti ispravnost poslane računalne konfiguracije.
**Prioritet [1-5]** | 4
**Izvor** | Vlasnik IT trgovine

Identifikator | FZ-12
-|-  
**Zahtjev** | Sustav će zaposlenicima omogućiti upravljanje unaprijed definiranim računalnim konfiguracijama
**Obrazloženje** | Ovaj zahtjev daje zaposlenicima kontrolu nad katalogom unaprijed definiranih računalnih konfiguracija.
**Način provjere** | Ova funkcionalnost će se provjeriti tako što će se obavljati operacije nad katalogom računalnih konfiguracija kroz sustav te će se provjeriti ažuriranje kataloga računalnih konfiguracija
**Prioritet [1-5]** | 1
**Izvor** | Vlasnik IT trgovine

### 3.1. Dinamika realizacije zahtjeva
U početnoj verziji PC Picker-a biti će realizirani samo zahtjevi s najvećim prioritetom. Ti zahtjevi su:  
* **FZ-1** - Sustav će omogućiti pretraživanje dostupnih računalnih komponenti prema različitim kriterijima koje kupac odabere poput cijene, namjene i proizvođača.  
* **FZ-2** - Sustav će omogućiti prikaz unaprijed definiranih računalnih konfiguracija pod uvjetom da računalne konfiguracije budu kategorizirane prema specifičnim potrebama poput "Gaming PC", "Uredski PC" ili "Radna stanica za obradu videa".  
* **FZ-3** - Sustav će omogućiti prikaz svih komponenti unutar odabrane računalne konfiguracije pod uvjetom da se za komponente prikažu detalji poput naziva, proizvođača, tehničkih specifikacija, cijene i ukupne cijene računalne konfiguracije.  
* **FZ-4** - Sustav će zaposlenicima omogućiti unos novih računalnih komponenti uz obavezno popunjavanje atributa poput naziva, tehničkih specifikacija, cijene i kategorije.  
* **FZ-7** - Sustav će tijekom procesa sastavljanja računalne konfiguracije automatski provjeravati kompatibilnost odabranih računalnih komponenti.
* **FZ-9** - Sustav će kupcima omogućiti sastavljanje vlastitih računalnih konfiguracija  
* **FZ-12** - Sustav će zaposlenicima omogućiti upravljanje unaprijed definiranim računalnim konfiguracijama

Kroz razvoj narednih verzija PC Picker-a realizirati će se ostali zahtjevi, koji su:    
* **FZ-5** - Sustav će omogućiti prikaz statističkih podataka o najčešće odabranim računalnim komponentama i konfiguracijama.  
* **FZ-6** - Sustav će omogućiti generiranje izvještaja o računalnim konfiguracijama koje su kreirali kupci uključujući prikaz odabranih komponenti unutar tih konfiguracija i ukupne cijene konfiguracije.  
* **FZ-8** - Sustav će zaposlenicima, prije završetka kupnje omogućiti finalnu potvrdu računalnih konfiguracija koje su kreirali kupci kroz pregled računalnih konfiguracija koje su kreirali kupci. 
* **FZ-10** - Sustav će kupcima za računalnu konfiguraciju koju su oni sastavili omogućiti spremanje u sustav
* **FZ-11** - Sustav će kupcima omogućiti slanje njihove sastavljene konfiguracije na e-mail

## 4. Nefunkcionalni zahtjevi
### 4.1. Izgled softvera
**NFZ-1** - Sustav će imati jednostavno i izrazito intuitivno korisničko sučelje koje omogućava jasno i navodljivo upravljanje procesom sastavljanja računalnih konfiguracija i procesom odabira računalnih komponenti.  
**NFZ-2** - Sustav će koristiti različite boje i vizualne elemente u svrhu razlikovanja kategorija računalnih komponenti i konfiguracija  
### 4.2. Performanse softvera
**NFZ-3** - Sustav će omogućiti prikaz rezultata pretraživanja računalnih komponenti i računalnih konfiguracija uz vrijeme odziva 2-3 sekunde
### 4.3. Sigurnost i privatnost
**NFZ-5** - Sustav će koristiti autentifikaciju korisnika za administrativne funkcionalnosti kako bi se spriječio neovlašteni pristup i izmjena podataka.
### 4.4. Ostalo
Prema korisničkim zahtjevima vlasnika IT trgovine nisu identificirani dodatni nefunkcionalni zahtjevi.

## 5. Skice zaslona
### 5.1. Skica zaslona za pretraživanje računalnih komponenti
![image](https://github.com/foivz/pi2025-zadace-DorijanGegac/blob/master/Documentation/Skica%20zaslona%20za%20prikaz%20ra%C4%8Dunalnih%20komponenti.JPG)
### 5.2. Skica zaslona za prikaz računalne konfiguracije
![image](https://github.com/foivz/pi2025-zadace-DorijanGegac/blob/master/Documentation/Skica%20zaslona%20za%20prikaz%20ra%C4%8Dunalnih%20konfiguracija.JPG)
### 5.3. Skica zaslona za unos novih komponenti od strane zaposlenika
![image](https://github.com/foivz/pi2025-zadace-DorijanGegac/blob/master/Documentation/Skica%20zaslona%20za%20unos%20nove%20komponente.JPG)
### 5.4. Skica zaslona za pregled računalnih konfiguracija kreiranih od strane korisnika
![image](https://github.com/foivz/pi2025-zadace-DorijanGegac/blob/master/Documentation/Prikaz%20zaslona%20za%20pregled%20ra%C4%8Dunalnih%20konfiguracija%20kupaca.JPG)





