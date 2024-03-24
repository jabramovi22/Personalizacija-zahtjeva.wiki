# Uvod
## Svrha
Ovaj dokument predstavlja detaljan pregled specifikacije softverskih zahtjeva (SRS) s ciljem pružanja svih potrebnih informacija i zahtjeva za razvoj aplikacije. Aplikacija je osmišljena kako bi omogućila korisnicima pristup liječnicima opće prakse te olakšala upućivanje na specijalističke pretrage putem osobne telemedicinske usluge. Svrha ovog dokumenta nije samo definirati ciljeve, funkcionalnosti i zahtjeve aplikacije, već i osigurati jasno razumijevanje i uspješno izvršenje procesa razvoja softvera. Ovaj dokument od velike je važnosti za sve relevantne strane uključene u proces razvoja, implementacije, testiranja i korištenja aplikacije. To uključuje razvojni tim koji će realizirati aplikaciju, menadžment tvrtke koji vodi projekt, klijente koji su naručitelji usluge, testere softvera koji osiguravaju kvalitetu proizvoda te, naravno, krajnje korisnike aplikacije. Kroz čitanje ovog dokumenta, svaka od navedenih strana trebala bi dobiti jasno razumijevanje funkcionalnih i nefunkcionalnih zahtjeva te dublje uvide u ciljeve projekta.
Sama struktura dokumenta se temelji na predlošku definiranom u dokumentu IEEE 830-1998 Recommended Practice for Software Requirements Specifications
## Opseg
Kada obični građani napuste svoje domove i stignu u novi grad zbog posla ili preseljenja, suočavaju se s nizom izazova u vezi s pristupom zdravstvenoj skrbi. Provedena istraživanja duboko su ukazala na to da su studenti, kao jedna od tih skupina građana, posebno podložni ovim izazovima. Njihov užurbani raspored, obaveze i ostale aktivnosti često dovode do toga da zanemare brigu o vlastitom zdravlju. Stoga postaje jasno da studenti često stavljaju svoje zdravstvene potrebe na posljednje mjesto prioriteta dok se suočavaju s izazovima studiranja, radnih obaveza i prilagodbe na novu okolinu. Ovaj trend pokazuje koliko je važno pružiti im jednostavan i pristupačan pristup kvalitetnoj zdravstvenoj skrbi u njihovom novom okruženju.
U tom kontekstu, razvoj softverskog rješenja poput "MyDoc" postaje ključan kako bi se omogućilo studentima i ostalim građanima da lakše pristupe potrebnim medicinskim uslugama i brinu o svom zdravlju čak i u uvjetima udaljenosti od kuće. Softversko rješenje nazvano „My Doc“ omogućava korisnicima jednostavan i brz pristup zdravstvenoj skrbi putem osobne telemedicinske usluge. Ova aplikacija razvijena je s ciljem olakšanja pacijentima, posebno studentima, pristup liječnicima opće prakse i specijalističkim pretragama, sve to iz udobnosti njihovog doma.
Prednosti korištenja "MyDoc" aplikacije su mnogobrojne. Prije svega, omogućava korisnicima da izbjegnu dugotrajno čekanje u redovima kod liječnika i putovanje do medicinskih ustanova, što štedi vrijeme i energiju. Također, aplikacija pruža mogućnost virtualnih konzultacija s licenciranim liječnicima, što olakšava pacijentima da dobiju potrebne savjete i upute bez potrebe za fizičkim posjetom ordinaciji. Osim toga, "MyDoc" omogućava korisnicima jednostavno zakazivanje termina i dobivanje uputnica za daljnje pretrage, čime se osigurava kontinuirana briga o zdravlju. Dodatna pogodnost je mogućnost odabira različitih paketa usluga prema individualnim potrebama korisnika, pružajući im fleksibilnost u odabiru usluga koje najbolje odgovaraju njihovim potrebama i proračunu. Sve ovo zajedno čini "MyDoc" nezamjenjivim alatom za sve koji žele brz, jednostavan i pristupačan pristup kvalitetnoj zdravstvenoj skrbi. Osim što pruža korisnicima mogućnost jednostavnog pristupa zdravstvenoj skrbi, aplikacija "MyDoc" također nudi dodatne pogodnosti kako bi potaknula studente i druge korisnike na redovitu brigu o svom zdravlju. Na primjer, studenti koji skeniraju svoju studentsku iskaznicu putem aplikacije ostvaruju 10% popusta na sve pakete usluga koje nudi "MyDoc". Ova pogodnost dodatno potiče korisnike, posebno studente, da redovito koriste aplikaciju i brinu o svom zdravlju, nudeći im financijsku olakšicu prilikom pristupa kvalitetnoj zdravstvenoj skrbi. Korisnici „My Doc“ aplikacije mogu koristiti različite pakete usluga prema svojim potrebama, omogućujući im prilagodljivost i fleksibilnost u odabiru medicinskih usluga
### Tablica 1. Cijena usluga aplikacije MyDoc:
Naziv usluge | Opis | Cijena
-| -| -
Health basic* | Uključuje dvije mjesečne besplatne konzultacije s liječnikom obiteljske medicine | 20 €
Health advanced* | Uključuje četiri mjesečne besplatne konzultacije s liječnikom obiteljske medicine | 35 €
Health premium | Uključuje sedam mjesečnih besplatnih konzultacija s liječnikom obiteljske medicine te jednom mjesečno besplatno vađenje krvi | 70 €
Konzultacije sa liječnikom opće prakse | Jednokratne konzultacije s liječnikom opće prakse u predviđenom trajanju od 20 minuta | 25 €
Usluga mobilnog vađenja krvi* | Naš stručan tim dolazi do pacijenta, obavlja vađenje krvi te dostavlja uzorak na potrebnu lokaciju| 30 €
Izlazak na lokaciju korisnika** | Jedan od naših dostupnih ugovorenih liječnika izlazi na lokaciju korisnika te obavlja pregled uživo | 50 €
## Definicije, akronimi i skraćenice
* SRS - Specifikacija softverskih zahtjeva: Osnovni dokument koji opisuje zahtjeve i funkcionalnosti softverskog rješenja.
* MyDoc - Naziv softverskog rješenja za pristup zdravstvenoj skrbi putem osobne telemedicinske usluge.
* Pretplata- Ugovor o redovitom plaćanju za pristup određenim uslugama ili sadržajima unutar aplikacije MyDoc.
* Korisnički paketi - Različite opcije ili skupovi usluga koje korisnici mogu odabrati prema svojim potrebama i proračunu.
* Osiguravajuća kuća - Institucija koja pruža osiguranje zdravstvene skrbi ili drugih usluga zdravstvenog osiguranja
* Telemedicina -  Pružanje zdravstvenih usluga koristeći tehnologiju komunikacije na daljinu, poput interneta, mobilnih uređaja ili video konferencija.
## Reference
1.	“830-1998 - IEEE Recommended Practice for Software Requirements Specifications.” IEEE, 1998. [Online]. Available: http://ieeexplore.ieee.org/servlet/opac?punumber=5841 
2.	Dokument opisa problemske domene
3.	. Zdravstveni propisi i zakoni
4.	Preporuke i smjernice za razvoj telemedicinskih aplikacija
## Struktura dokumenta
* U drugom poglavlju, detaljno ćemo istražiti kontekst i dinamiku interakcije naše aplikacije MyDoc s korisnicima, drugim relevantnim sustavima te tehnološkim platformama. Nadalje, opisat ćemo ključne funkcionalnosti koje MyDoc nudi, profil korisnika koji će je koristiti te moguća ograničenja koja bismo mogli susresti tijekom razvoja i implementacije.
* Treće poglavlje bit će posvećeno definiranju detaljnih funkcionalnih zahtjeva za MyDoc aplikaciju, pružajući potrebne informacije dizajnerima, programerima i testerima kako bi započeli s izradom i testiranjem aplikacije.
* U četvrtom poglavlju, istaknut ćemo nefunkcionalne zahtjeve za MyDoc, kao što su aspekti sigurnosti, performanse i arhitekture, koje treba uzeti u obzir tijekom razvoja kako bismo osigurali optimalno iskustvo korisnika.
* Konačno, u petom poglavlju, kroz vizualizaciju, prikazat ćemo sučelje MyDoc aplikacije, omogućavajući nam da jasno vidimo kako će korisnici interakcionirati s aplikacijom i koji će biti ključni elementi njihovog korisničkog iskustva.
# Općeniti opis
## Perspektiva proizvoda
MyDoc aplikacija predstavlja integrirani dio šireg zdravstvenog sustava, omogućujući korisnicima jednostavan pristup medicinskoj skrbi putem tehnološke platforme. Umjesto da se oslanjaju isključivo na fizičke posjete medicinskim ustanovama, korisnici MyDoc aplikacije mogu komunicirati s liječnicima i pružateljima zdravstvene skrbi putem virtualnih konzultacija, poruka i drugih telemedicinskih kanala.
Ovo softversko rješenje je dizajnirano kao sučelje između pacijenata i medicinskih stručnjaka, olakšavajući korisnicima pristup liječnicima opće prakse i specijalistima te pružajući im mogućnost zakazivanja termina i dobivanja uputa za daljnje pretrage. MyDoc aplikacija koristi informacije iz baze podataka o dostupnim liječnicima, njihovoj specijalizaciji i radnom vremenu kako bi korisnicima pružila relevantne informacije i usluge.
U kontekstu cjelokupnog zdravstvenog sustava, MyDoc aplikacija djeluje kao dodatni alat koji pomaže u povezivanju pacijenata s medicinskim resursima na brz i učinkovit način. Ovo softversko rješenje ima sučelja s drugim sustavima kao što su baze podataka medicinskih ustanova, informacijski sustavi o pacijentima i sustavi za rezervaciju termina, kako bi osiguralo koordinaciju i integraciju različitih dijelova zdravstvenog procesa. Kroz ovaj integrirani pristup, MyDoc aplikacija pruža korisnicima mogućnost da brzo i jednostavno pristupe potrebnoj medicinskoj skrbi, minimizirajući vrijeme čekanja i nepotrebne komplikacije.
## Funkcija proizvoda 
Korisnici koji planiraju koristiti softversko rješenje MyDoc imaju određena očekivanja u pogledu funkcionalnosti aplikacije. To uključuje:
* Registracija i Prijava - Mogućnost jednostavne registracije i prijave putem osobnih podataka.
* Pregled Profila - Mogućnost pregleda osobnog profila s relevantnim zdravstvenim podacima i poviješću bolesti.
* Pretraživanje Liječnika - Alat za pretraživanje i pregled dostupnih liječnika temeljem različitih kriterija kao što su lokacija i specijalizacija.
* Zakazivanje Termina - Mogućnost rezervacije termina za konzultacije s liječnicima putem online kalendara.
* Virtualne Konzultacije - Opcija za virtualne konzultacije s liječnicima putem video poziva ili telefonskog razgovora radi lakšeg pristupa medicinskoj pomoći.
* Slanje Uputnica - Mogućnost primanja i slanja elektroničkih uputnica za dodatne pretrage ili specijalističke konzultacije.
* Pregled Nalaza - Funkcionalnost za pregledanje rezultata pretraga i dijagnostičkih nalaza iz udobnosti vlastitog doma.
* Obavijesti i Podsjetnici - Pravovremene obavijesti i podsjetnici o zakazanim terminima i rezultatima pretraga putem mobilne aplikacije ili e-pošte.
* Paketi Usluga - Mogućnost odabira i upravljanja različitim paketima medicinskih usluga prema individualnim potrebama i proračunu.
* Ocjene i Povratne Informacije - Mehanizam za ocjenjivanje usluga i davanje povratnih informacija kako bi se osiguralo kontinuirano poboljšanje kvalitete pružene zdravstvene skrbi.
## Karakteristike korisnika
Različite uloge u sustavu MyDoc odražavaju raznolike potrebe i zadatke korisnika unutar platforme. Studenti, kao glavna ciljana skupina, koriste MyDoc aplikaciju kako bi lakše pristupili zdravstvenoj skrbi usred svog dinamičnog životnog ritma. Njihova gustoća obaveza često ih sprječava da redovito posjećuju liječnike, što rezultira zanemarivanjem njihovog zdravlja. Njihova tehnička pismenost može varirati, no većina ih posjeduje osnovno znanje o korištenju računala i mobilnih uređaja. Očekuje se da će koristiti aplikaciju srednje do često, prilagođavajući je svojim zdravstvenim potrebama.
Liječnici koriste MyDoc platformu kako bi pružili online medicinske usluge i komunicirali s pacijentima. Kao medicinski stručnjaci, posjeduju visoku razinu obrazovanja i iskustva. Njihova uloga je pružiti stručne medicinske savjete, dijagnoze i terapije putem virtualnih konzultacija, kao i uputiti pacijente na dodatne pretrage i terapije.
Administratori MyDoc sustava zaduženi su za tehničke i administrativne aspekte platforme. Njihove dužnosti uključuju održavanje sustava, upravljanje korisničkim računima, postavljanje sigurnosnih postavki i pružanje podrške korisnicima. Ovi stručnjaci posjeduju napredno računalno znanje i sposobnosti za rješavanje tehničkih problema i optimizaciju performansi sustava.
Osiguravajuće kuće koriste MyDoc aplikaciju za nadzor zdravstvenih usluga svojih osiguranika, obračunavanje troškova i upravljanje paketima usluga. Njihova uloga je osigurati da osiguranici imaju pristup potrebnim medicinskim uslugama te da se troškovi usluga pokrivaju u skladu s uvjetima osiguranja. Unatoč različitim ulogama i zadacima, svaka od ovih korisničkih skupina dijeli zajednički cilj: omogućiti ili primiti pristup kvalitetnoj zdravstvenoj skrbi putem MyDoc aplikacije na jednostavan i efikasan način.
## Ograničenja
Usklađenost s zakonskim propisima je od ključne važnosti. MyDoc mora poštovati zakonske regulative kao što su Opća uredba o zaštiti podataka (GDPR) i medicinski standardi kako bi osigurao zaštitu privatnosti i sigurnost podataka pacijenata. Sigurnost aplikacije predstavlja važan aspekt. Budući da MyDoc obrađuje osjetljive medicinske podatke, potrebno je osigurati visoke standarde sigurnosti kako bi se spriječio neovlašteni pristup ili curenje podataka. Integracija s postojećim sustavima može biti izazovna zbog različitih formata podataka i arhitektonskih razlika. Potrebno je osigurati kompatibilnost i interoperabilnost s drugim medicinskim informacijskim sustavima. Važno je osigurati visoku pouzdanost i stabilnost MyDoc aplikacije kako bi se izbjegli kvarovi i neočekivani problemi tijekom korištenja. Kontrola pristupa je ključna radi osiguravanja da samo ovlaštene osobe imaju pristup osjetljivim zdravstvenim podacima. Te je potrebno je osigurati sigurno skladištenje i obradu medicinskih podataka kako bi se spriječilo curenje ili zloupotreba informacija. Ovo uključuje primjenu sigurnih baza podataka, enkripciju podataka i redovito ažuriranje sigurnosnih mjera.
## Pretpostavke i ovisnosti 
 Ako dođe do izmjena u zakonskim propisima koji reguliraju zaštitu podataka ili pružanje medicinskih usluga putem telemedicine, to bi moglo rezultirati promjenama u zahtjevima za privatnost, sigurnost i interoperabilnost aplikacije MyDoc. Pojava novih tehnologija ili softverskih alata u području telemedicine može zahtijevati prilagodbu funkcionalnosti ili poboljšanja u MyDoc aplikaciji kako bi se iskoristile nove mogućnosti ili poboljšalo korisničko iskustvo. Iako su ove pretpostavke za daljnju budućnost, prilagodba na njih ne bi trebala biti teška.
## Ostalo 
Uz već navedene aspekte problemske domene i softverskog rješenja, postoje i drugi bitni elementi koje treba uzeti u obzir. Osiguravanje podrške korisnicima: Važno je osigurati sustav podrške korisnicima putem različitih komunikacijskih kanala kako bi se pružila pomoć i rješenje eventualnih problema ili nedoumica. Redovita nadogradnja i održavanje softvera: Planiranje redovitih nadogradnji i održavanja softvera ključno je za osiguranje sigurnosti, funkcionalnosti i usklađenosti s novim zahtjevima i tehnologijama. Suradnja s medicinskim ustanovama: Potrebno je uspostaviti suradnju s medicinskim ustanovama radi razmjene medicinskih informacija i osiguranja interoperabilnosti s njihovim sustavima, što je ključno za kvalitetno pružanje zdravstvene skrbi. Analiza korisničkog iskustva: Kontinuirano praćenje i analiza korisničkog iskustva važno je za poboljšanje aplikacije i osiguranje optimalnog korisničkog iskustva. Upravljanje rizicima: Potrebno je provesti procjenu rizika radi identifikacije potencijalnih problema koji mogu utjecati na uspješnost projekta ili sigurnost pacijenata, uključujući sigurnosne propuste, privatne probleme i tehničke izazove.
# Funkcionalni zahtjevi 
### 1. Tablica
Identifikator | FZ-1
-| -
Zahtjev | Registracija i prijava korisnika u sustav MyDoc.
Obrazloženje | Ako je korisnik novi u aplikaciji MyDoc, potrebna je registracija korisnika. Tom prilikom korisnik unosi sve potrebne podatke kao što su ime i prezime, korisničko ime, lozinka, datum rođenja, e-mail, broj telefona i OIB. U slučaju da je korisnik već registriran, samo se prijavljuje koristeći svoje korisničko ime i lozinku.
Način provjere | Ispravan unos korisničkih podataka omogućuje uspješnu autentifikaciju i omogućuje korisniku pristup sustavu. U slučaju neispravnih korisničkih podataka, autentifikacija će biti neuspješna te korisnik neće moći pristupiti sustavu.
Prioriteti [1-5] | 1
Izvor | Specifikacija zahtjeva korisnika
### 2. Tablica
Identifikator | FZ-2
-| -
Zahtjev | Omogućiti korisniku unos osobnih zdravstvenih podatka
Obrazloženje | Korisnik putem prilagođenog sučelja unosi svoje zdravstvene podatke, uključujući simptome, lijekove koje koristi, kako bi olakšao liječnicima pružanje pomoći.
Način provjere | Podatke bi provjeravali sami liječnici te bi bili omogućeni razni filteri koji bi korisniku pomogli u davanju što točnijih informacija
Prioriteti [1-5] | 2
Izvor | Baza podataka zdravstva  i sam korisnik
### 3. Tablica 
Identifikator | FZ-3
-| -
Zahtjev | Zakazivanja termina kod ovlaštenog liječnika 
Obrazloženje | Korisniku se omogućuje zakazivanje termina za konzultacije s liječnicima ili specijalistima putem aplikacije.
Način provjere | Potrebno je provjeriti dali su dostupni termini koje korisnik želi zakazati. To bi moglo uključivati provjeru dostupnosti liječnika ili specijalista u odabranom vremenskom razdoblju, potvrdu slobodnih termina i mogućnosti rezervacije istih.
Prioriteti [1-5] | 1
Izvor | Liječnici  i specijalisti u zdravstvenim ustanovama
### 4. Tablica
Identifikator | FZ-4
-| -
Zahtjev | Omogućiti korisniku prikaz izvještaja o zdravstvenom stanju 
Obrazloženje | Ovaj zahtjev omogućava korisnicima da dobiju detaljan pregled svog zdravstvenog stanja putem generiranih izvještaja. Ti izvještaji mogu sadržavati informacije o medicinskim pregledima, dijagnozama, terapijama, laboratorijskim nalazima i drugim relevantnim zdravstvenim podacima. Pružanje korisnicima pristupa takvim izvještajima omogućuje im bolje razumijevanje vlastitog zdravstvenog stanja, praćenje promjena tijekom vremena te lakše sudjelovanje u procesu liječenja i brige o zdravlju
Način provjere | Nakon što korisnik zatraži izvještaj o svom zdravstvenom stanju putem aplikacije, softver bi trebao provjeriti korisničke podatke kako bi se osiguralo da zahtjev dolazi od ovlaštene osobe. Ovo bi se moglo postići putem autentifikacije korisnika putem korisničkog imena i lozinke ili drugih metoda provjere identiteta, poput dvostrukog provjere autentičnosti putem SMS koda ili biometrijske autentifikacije. Osim toga, sustav bi trebao provjeriti je li korisnikov račun aktivan i ima li pravo pristupa izvještajima o zdravstvenom stanju.
Prioriteti [1-5] | 3
Izvor | Liječnici  i specijalisti u zdravstvenim ustanovama
### 5. Tablica
Identifikator | FZ-5
-| -
Zahtjev | Mogućnost unosa preslike isksice
Obrazloženje | Omogućuje korisnicima da fotografiraju ili skeniraju svoju zdravstvenu iskaznicu i učitaju je u aplikaciju radi identifikacije i potvrde osobnih podataka. Kada korisnici unesu presliku svoje zdravstvene iskaznice u aplikaciju, sustav bi trebao omogućiti automatsko prepoznavanje ključnih informacija s iskaznice kako bi se olakšalo popunjavanje korisničkog profila ili pružanje dodatnih podataka relevantnih za zdravstvenu skrb.
Način provjere | Softver bi analizirao sliku iskaznice i pokušao izvući tekstualne informacije iz nje, uključujući ime, prezime, datum rođenja, broj police osiguranja itd. Nakon toga, sustav bi provjerio ovu ekstrahiranu informaciju s drugim korisničkim podacima ili zapisima u bazi podataka kako bi se osigurala točnost podataka.
Prioriteti [1-5] | 2
Izvor | Sveučilišni računski centar 
### 6. Tablica
Identifikator | FZ-6
-| -
Zahtjev | Dijeljenje medicinskih podataka 
Obrazloženje | Ova funkcionalnost omogućuje korisnicima da transparentno komuniciraju svoje zdravstveno stanje s liječnicima, specijalistima ili drugim zdravstvenim profesionalcima kako bi dobili odgovarajuću medicinsku skrb i savjete. Primarni cilj ovog zahtjeva je olakšati komunikaciju između korisnika i zdravstvenih stručnjaka te omogućiti brži pristup potrebnim medicinskim informacijama. Na taj način, korisnici mogu osigurati da njihovi liječnici imaju sve relevantne podatke kako bi pružili najbolju moguću skrb i donijeli informirane medicinske odluke.
Način provjere | Provjera korisničkog sučelja kako bi se osiguralo da korisnici mogu lako odabrati medicinske podatke koje žele dijeliti, odabrati primatelja i postaviti različite razine pristupa. Ovo uključuje simulaciju korisničkih interakcija s sučeljem kako bi se provjerilo intuitivno korištenje i jasnoća procesa dijeljenja podataka. Provjera sigurnosti sustava za upravljanje podacima kako bi se osiguralo da su medicinski podaci adekvatno zaštićeni od neovlaštenog pristupa ili zlouporabe. To uključuje testiranje enkripcije podataka, autentifikacije korisnika i mehanizama kontrole pristupa kako bi se osiguralo da samo ovlašteni korisnici mogu pristupiti dijeljenim podacima
Prioriteti [1-5] | 1
Izvor | Liječnici  i specijalisti u zdravstvenim ustanovama 
### 7. Tablica
Identifikator | FZ-7
-| -
Zahtjev | Recepti i terapije
Obrazloženje | Korisnici mogu pregledati sve lijekove koji su im propisani od strane njihovih liječnika, zajedno s detaljnim informacijama o svakom lijeku. Također mogu vidjeti koje su preporučene doze i raspored uzimanja lijekova kako bi ih pravilno primijenili prema uputama.
Način provjere | Pri unosu recepta ili terapije u sustav, korisnik bi trebao pružiti točne informacije o lijekovima, dozama, rasporedu uzimanja i ostalim relevantnim detaljima. Sustav bi trebao provjeriti ispravnost i autentičnost ovih podataka kako bi osigurao da korisnik prima točne informacije. Sustav bi trebao provjeriti je li recept ili terapija propisana od strane ovlaštenog liječnika ili specijaliste. To može uključivati provjeru identiteta liječnika, provjeru medicinske licence ili autentikaciju putem digitalnog potpisa.
Prioriteti [1-5] | 2
Izvor | Farmaceutske tvrtke i medicinske baze podataka 
### 8. Tablica
Identifikator | FZ-8
-| -
Zahtjev | Edukativni sadržaji 
Obrazloženje | pružanje korisnicima relevantnih i poučnih informacija o zdravlju, bolestima, medicinskim postupcima, preventivnim mjerama i drugim temama vezanim uz medicinu. Ova značajka omogućuje korisnicima pristup edukativnom materijalu koji im može pomoći u razumijevanju njihovog zdravstvenog stanja, liječničkih preporuka, te općenito promovirati zdravstvenu svijest
Način provjere | Ocjenjivanje točnosti, jasnoće i korisnosti pruženih informacija u edukativnim materijalima kako bi se osiguralo da korisnici dobiju pouzdane i relevantne informacije. Ocjenjivanje točnosti, jasnoće i korisnosti pruženih informacija u edukativnim materijalima kako bi se osiguralo da korisnici dobiju pouzdane i relevantne informacije. Praćenje povratnih informacija korisnika o kvaliteti, korisnosti i zadovoljstvu edukativnim sadržajima te provođenje potrebnih poboljšanja na temelju tih povratnih informacija.
Prioriteti [1-5] | 5
Izvor | Istraživački radovi i studije
### 9. Tablica
Identifikator | FZ-9
-| -
Zahtjev | Dodatni prikaz statističkih podataka o zdravstvenim trendovima, učestalosti bolesti, efikasnosti terapije.
Obrazloženje | Korisnici žele imati uvid u dugoročne zdravstvene trendove kako bi bolje razumjeli promjene i evoluciju u različitim zdravstvenim područjima, poput učestalosti određenih bolesti ili trendova u korištenju određenih terapija. Prikaz podataka o učestalosti različitih bolesti može pomoći korisnicima da bolje razumiju koje bolesti su najzastupljenije u njihovoj zajednici ili regiji te kako se te bolesti mijenjaju tijekom vremena. Aplikacija MyDoc može pružiti personalizirane prikaze statističkih podataka koji su relevantni za svakog pojedinog korisnika, uzimajući u obzir njihove zdravstvene profile, prethodne bolesti i terapije te druge faktore.
Način provjere | Provjera da li prikazani statistički podaci odgovaraju stvarnim trendovima i statistikama iz zdravstvenih izvora i istraživanja. Potvrda da su prikazani podaci relevantni za korisnike i da odgovaraju njihovim potrebama i interesima. Ako aplikacija pruža personalizirane prikaze statističkih podataka, potrebno je testirati da li se podaci pravilno prilagođavaju korisničkim profilima i preferencijama. Provjera da li je sučelje za prikaz statističkih podataka intuitivno i jednostavno za korištenje te da li korisnici lako mogu pronaći tražene informacije
Prioriteti [1-5] | 3
Izvor | Liječnici i specijalisti u zdravstvenim ustanovama
## Dinamika realizacije zahtjeva (engl. Apportioning of requirements)
U inicijalnoj verziji softvera biti će realizirani samo zahtjevi sa najvećim prioritetom. To uključuje:
* FZ-1 – Registracija i prijava korisnika u sustav MyDoc.
* FZ-2 –Omogućiti korisniku unos osobnih zdravstvenih podatka.
* FZ-3 –Zakazivanja termina kod ovlaštenog liječnika.
* FZ-5 – Mogućnost unosa preslike isksice.
* FZ-6 – Dijeljenje medicinskih podataka.
* FZ-7 - Recepti i terapije.
U narednim verzijama planirana je realizacija ostalih zahtjeva:
* FZ-4 – Omogućiti korisniku prikaz izvještaja o zdravstvenom stanju.
* FZ-8 – Edukativni sadržaji.
* FZ-9 – Dodatni prikaz statističkih podataka o zdravstvenim trendovima, učestalosti bolesti, efikasnosti terapije.
# NEFUNKCIONALNI ZAHTJEVI
## Izgled Softvera
* NFZ-1 – Sustav će interakciju s korisnikom provoditi preko grafičkog sučelja. 
* NFZ-2 – Sustav će pratiti formalan/korporativni stil grafičkog sučelja.
## Upotrebljivost softvera
* NZF-3- Uz pomoć raznih padajućih izbornika te raznih filtera koji će omogućiti korisniku što precizniji unos podataka i informacija o svojem trenutnom stanju.
## Performanse softvera
* NZF-4-Softver treba obraditi zahtjeve korisnika brzo i učinkovito, osiguravajući minimalno vrijeme čekanja prilikom pristupa informacijama ili izvršavanja funkcionalnosti poput zakazivanja termina ili pregleda izvještaja.
* NZF-5-Softver treba imati dovoljan kapacitet pohrane za sve zdravstvene podatke korisnika, omogućavajući sigurno i pouzdano čuvanje informacija bez gubitka ili ometanja performansi
* NZF-6-Sustav treba biti skalabilan kako bi mogao rasti s porastom broja korisnika ili volumena podataka. To uključuje mogućnost dodavanja novih funkcionalnosti i povećanje resursa kako bi se održala optimalna razina performansi
## Izvođenje softvera i okruženje 
* NZF-7- Softver treba biti kompatibilan s različitim operativnim sustavima poput Windows-a, macOS-a i Linux-a kako bi bio pristupačan širem krugu korisnika.
* NZF-8- Kako bi aplikacija pravilno funkcionirala, korisnicima je potreban pristup stabilnoj internetskoj vezi.
* NZF-9- Softver treba biti sposoban interaktirati s bazom podataka koja sadrži zdravstvene podatke korisnika i drugih relevantnih informacija
## Sigurnost i privatnost
* NZF-10- Softver treba koristiti pouzdane metode autentikacije korisnika, poput lozinki, biometrijskih identifikatora ili dvostrukih autentikacija, kako bi se spriječilo neovlašteno pristupanje računima korisnika.
* NZF-11- Softver treba imati mogućnost upravljanja pravima pristupa korisnika različitim dijelovima aplikacije i podacima, osiguravajući da svaki korisnik ima pristup samo onim informacijama koje su mu nužne za obavljanje njegovih funkcija
* NZF-12- Svi osjetljivi podaci koji se prenose između korisnika i aplikacije, kao i unutar aplikacije, trebaju biti enkriptirani kako bi se osigurala zaštita podataka od neovlaštenog pristupa.
## Ostalo 
Nema identificiranih dodatnih nefunkcionalnih zahtjeva.
# Skice Zaslona
### Skica zaslona za prijavu
![prijava](https://github.com/jabramovi22/Personalizacija-zahtjeva/assets/162358299/24da70bc-05d5-431c-98b4-b460b073b4ce)
### Skica Zaslona za registraciju
![registracija](https://github.com/jabramovi22/Personalizacija-zahtjeva/assets/162358299/67400855-8a53-4400-8fc6-ed6719280daa)
### Skica Izvještaja
![izvješće](https://github.com/jabramovi22/Personalizacija-zahtjeva/assets/162358299/44f8738c-57f1-4d36-a10e-0f836576d03c)

