IZVJEŠTAJ O APLIKACIJI

port za aplikaciju : 4200
port za fake api(json server) : 3000

Napomena: Prilikom izrade aplikacije nisam uspio napraviti pravo logiranje korisnika, pokušavao sam na razne načine da pošaljem podatke sa login stranice na profile,ali nisam uspio.
Pregledao sam na desetine videa, pregledao većinu stranica vezanih za angular logiranje, pokušao preko auth.service, parent-child komponenata i eventEmittera, nažalost nisam uspio.
Zato sam postavio defaultnog usera koji ima email:test@test.com i password:test, čije je ime prikazano na profilu i čiji se podaci mogu mijenjati.
Filtracija na login formi radi dobro,neće vas pustiti ako niste registrovani korisnik.
Također,funkcionalnosti notifikacije na odgovoreno pitanje i editovanja pitanja kada korisnik postavi novo pitanje, nisam uspio uraditi iz razloga što je angular nešto sasvim novo za mene i nisam imao vremena da to istražim. 

Homepage sa sljedećim elementima:
•	lista sa zadnjih 20 pitanja sa load more funkcionalnosti (urađeno)
listu uzimam iz fake API-a(json-server)
•	listu ljudi sa najviše odgovora(urađeno)
listu uzimam iz fake API-a(json-server)
•	listu pitanja sa najviše lajkova (hot questions)( urađeno)
listu uzimam iz fake API-a(json-server)

Question page:
•	prikaz pitanja i svih detalja (kao i odgovora)( urađeno)
prikazana su pitanja sa load more funkcionalnosti i ispod svakog pitanja se nalazi odgovori na ta pitanja

•	ukoliko je korisnik logiran prikazati formu za dodavanje novog odgovora(urađeno)
kada je korisnik logovna ima text area i send button kojim može da postavi novo pitanje

•	ukoliko je korisnik logiran i prethodno dao odgovor, potrebno je prikazati edit i delete dugmad i implementirati njihovu funkcionalnost(nije urađeno)

My questions:
•	lista sa zadnjih 20 pitanja koje je korisnik postavio sa load more funkcionalnosti(urađeno)
listu uzimam iz fake API-a(json-server),filtracija pitanja je po ID-u korisnika koji je prijavljen

Login page:
•	forma za login sa email i password poljima(urađeno,frontend)
•	client side validacija za email(ura urađeno đeno)
•	client side validacija za password (dozing passworda minimal 5 karaktera) (urađeno)


Register page:
•	forma za registraciju sa sljedećim poljima: ime, prezime, email, password(urađeno)

•	client side validacija za email i password (ime i presume su opcionalni)( urađeno)




Profile page:
•	prikazati korisničke informacije(urađeno)

•	forma za izmjenu korisničkih informacija(urađeno)

•	forma za promjenu passworda(urađeno)

Logovani korisnik treba da dobije notifikaciju kada neko odgovori na njegovo pitanje. (nije urađeno)
