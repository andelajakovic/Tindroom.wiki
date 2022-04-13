# Zadaci
## 1. Preslikati iz Casa Nostre

### Splash screen
[@ajan9](https://github.com/ajan9) ako hoćeš možeš dodati (ja ga nisam stavila u nav graph)

I onda isti splash screen fragment se može reuseati i za prelogin i za postlogin, ubiti svaki put kad korisnik po prvi put otvori app

### Welcome screen
Samo prekopirati iz Casa Nostre, po meni ne treba mijenjati, jedino ako će [@ajan9](https://github.com/ajan9) mijenjati dizajn

### Login 
Isto, jedino treba izbaciti link za prijavu kao administrator lol

(ID ulogiranog korisnika možemo spremiti u `SharedPreferences` za _session_)

### Registration 
Isto samo prekopirati

### About you 
E tu sam ja mislila spojiti cijeli onaj upitnik koji nam je u Casa Nostri bio na četiri različita activityja (AboutYou, FindApartmentRoomate, OnlyRoomate, ApartmentAndRoomate)

Jedino možda izdvojiti ime, datum rođenja, spol i fakultet u zasebni fragment između (+ možemo dodati upload profilne slike i opis), znači ovako nešto:
* RegistrationFragment: korisničko ime, email, zaporka, ponovni unos zaporke
* AboutYouFragment: ime, datum rođenja, spol, fakultet, profilna slika, opis
* neki novi fragment, npr. RoomateFormFragment: ostatak upitnika

Ili ako netko ima bolji prijedlog neka napiše tu

[@andelajakovic](https://github.com/andelajakovic) - dodati dan i mjesec rođenja, promijeniti izgled Range Slidera, Number Pickera i Switcha

### My Profile
Prekopirati iz Case Nostre + dodati mogućnost uređivanja preferenci (ako bismo dodale novi fragment RoomateFormFragment kod registracije, onda se taj isti fragment može reuseati kod uređivanja preferenci)

[@ivolarevic](https://github.com/ivolarevic) - Picasso/Glide za učitavanje slika 

### Swipe
Promijeniti izgled, dodati mogućnost pravog swipeanja i neku animaciju možda

[@andelajakovic](https://github.com/andelajakovic) - algoritam

### Chat i Message 
Po meni je čak ok ono iz Casa Nostre, jedino ako vi želite nešto mijenjati

Možda samo dodati neki placeholder kad nema nijedne poruke da na ekranu piše nešto tipa "Nema poruka" ili "Još se niste s nikim matchali"

### Dodatno
[@ajan9](https://github.com/ajan9) - logo

Material Components: https://material.io/components?platform=android

Material Color Tool: https://material.io/resources/color/#!/?view.left=0&view.right=0

## 2. Web API
[@andelajakovic](https://github.com/andelajakovic) 

PhpMyAdmin baza podataka + HttpURLConnection ili OkHttp kao Sandi
ILI

ASP.NET Core Web API + Retrofit2 (raspitati se za hostanje)

https://medium.com/geekculture/a-complete-tutorial-to-connect-android-with-asp-net-core-web-api-db5e439204d7

ILI

Prilikom otvaranja aplikacije, svi podaci iz remote baze (Firebase) se preslikaju u lokalnu bazu (SQLite)

### Web API host linkovi:
https://my-json-server.typicode.com/

https://www.heroku.com/

https://jsonplaceholder.typicode.com/

https://reqres.in/

### Retrofit tutoriali:
https://www.geeksforgeeks.org/how-to-post-data-to-api-using-retrofit-in-android/

https://www.section.io/engineering-education/making-api-requests-using-retrofit-android/

https://guides.codepath.com/android/consuming-apis-with-retrofit#form-data - detaljnije naredbe objasnjenje

https://www.journaldev.com/13639/retrofit-android-example-tutorial

## 3. Lokacija i notifikacije
[@ajan9](https://github.com/ajan9) [@ivolarevic](https://github.com/ivolarevic)

Mislim da Firebase ima dobru podršku za ovakve stvari ("live" podatke) pa možda nebi bilo loše dio backenda pustiti na Firebaseu

## 4. Konzultacije

## 5. Recenzije cimera ???
Ovisi što Sandi kaže na konzultacijama

## 6. Dodatno: Slikanje i slanje slika unutar chata
Ako želite možemo i to ako budemo imale vremena

(općenito obogatiti chat)