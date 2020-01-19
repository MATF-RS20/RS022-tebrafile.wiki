Welcome to the RS022-tebrafile wiki!


# Sadržaj

1.[Izveštaj](#1izveštaj)  
2.[Izveštaj](#2izveštaj)  
3.[Izveštaj](#3izveštaj)   
4.[Izveštaj](#4izveštaj)   
5.[Izveštaj](#5izveštaj) 



## 1.izveštaj
Izgrađen je osnovni deo korisničkog interfejsa.
Iako je prvobitno bilo planirano da se koristi isključivo QT5 videli smo da u QT5 modulu ne postoji klasa
koja bi nam omogućila listanje sadržaja dirketorijuma na serveru, pa smo izgubili vreme rešavajući taj problem,
na kraju smo našli source verziju dela QT4 koji ima potreban api i ručno ga kompilirali pa dodali u projekat.

Uspeli smo da uspostavimo vezu samo na server koji ne zahteva 'credentials', trebalo bi ubrzo da popravimo to.

![](https://github.com/MATF-RS20/RS022-tebrafile/blob/master/screenshots/window_01.png)


## 2.izveštaj
>- Izmenjen malo GUI
>- Dodata opcija za konekciju na server i logovanje.
>- Listanje sadzraja pocetnog direktorijuma u konzolu.
>- Implementiran custom InputDialog klasa, jer QT klasa omogućava isključivo jedan QLineEdit

*TODO*
>- Prebaciti izlistavanje direktorijuma iz konzole u listview u GUI-u
>- Nadamo se dodavanju upload opcije

**Notes** Kod će se deliti na brancheve, da bi clanovi tima mogli da rade delove nezavisno. Bice mergovano nakon sto bude implementiran feature bez bagova(ili sa neprimetnim bagovima :confused:)

##### Bad credentials example
![](https://github.com/MATF-RS20/RS022-tebrafile/blob/master/screenshots/report_IIa)

##### Successfully connected  
![](https://github.com/MATF-RS20/RS022-tebrafile/blob/master/screenshots/report_IIb)



## 3.izveštaj
Have done:
>- Ono što je najavljeno u prethodnom reportu, tj. upload i izlistavanje kroz listview (to je bilo gotovo i
za prošli samo nije stavljeno jer nismo smeli da stavimo na master granu) 
>- Pored samog listview, moguće je i kretati se kroz server u istom listviewu
>- Otklonjeni neki bagovi primećeni na prethodnim delovima.

**Problem** Ako se pokuša upload i dobije se permission denied, dolazi do nepravilnog ponašanja listview-a.

*TODO*
>- Otkloniti problem opisan gore
>- Dodati download
>- Dodati listu koja će biti kao stdout za korisnika.
>- I doterati još par sitnica zbog boljeg korisničkog iskustva

**Notes** Poslednji sadržaj ovog reporta se u momentu pisanja nalazi na nikola_features grani.

#### Trenutno stanje  

![](https://github.com/MATF-RS20/RS022-tebrafile/blob/nikola_patches/screenshots/upload_ftp.gif)
![](https://github.com/MATF-RS20/RS022-tebrafile/blob/nikola_patches/screenshots/upload_with_list.gif)



## 4.izveštaj
Have done:
>- Velika refaktoracija koda (ako ste gledali do sad kod sve je prebačeno u oop, što je trebalo uraditi dosta ranije)
>- Popravljen bag sa permission denied iz prošlog reporta
>- Dodat download
>- Paralelni upload i download
>- Napravljen loger(stdout) za ispis značajnijih poruka
>- Popravljeni sitni bagovi

**Notes** Postojao je problem kod upload opcije jer nismo uspeli da uhvatimo signal da je upload gotov iako je
fajl na server otpremljen, pa nismo mogli da ispišemo u logeru tu poruku. Nakon par dana [Ana](https://github.com/erlierine) je rešila problem :nerd_face: 

*TODO*
>- Doterati loger (problem sa fontovima i bojom)
>- Dodati mkdir
>- Hvatati još neke bitne događaje i izveštavati korisnike o tome u logeru
>- I doterati još gui
>- Cancel operacije



#### Trenutno stanje  


##### Upload example
![](https://github.com/MATF-RS20/RS022-tebrafile/blob/master/screenshots/upload4.gif)
##### Download example
![](https://github.com/MATF-RS20/RS022-tebrafile/blob/master/screenshots/download4.gif)

## 5.izveštaj
Have done:
>- Odrađene male izmene gui-a (reorganizacija i dodavanje novog prozora)
>- Dopunjene poruke za ispis u loger i doteran ispis
>- Dodata operacija search
>- Povezane operacije search i download tako da nađeni fajlovi mogu i da se preuzmu
>- Dodat cancel za download

**Notes** generisana je i dokumentacija korišćenjem Doxygen-a

#### Trenutno stanje  
![](https://user-images.githubusercontent.com/26300620/72689095-0b192680-3b0e-11ea-9f5e-474234f9a8ff.gif)

