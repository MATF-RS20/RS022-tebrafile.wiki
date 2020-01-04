Welcome to the RS022-tebrafile wiki!


# Sadržaj

1.[Izveštaj](#1izveštaj)  
2.[Izveštaj](#2izveštaj)  
3.[Izveštaj](#3izveštaj)   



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
>- Otkloniti problem opisan gore,
>- Dodati download
>- Dodati listu koja će biti kao stdout za korisnika.
>- I doterati još par sitnica zbog boljeg korisničkog iskustva

**Notes** Poslednji sadržaj ovog reporta se u momentu pisanja nalazi na nikola_features grani.

#### Trenutno stanje  

![](https://github.com/MATF-RS20/RS022-tebrafile/blob/nikola_patches/screenshots/upload_ftp.gif)
![](https://github.com/MATF-RS20/RS022-tebrafile/blob/nikola_patches/screenshots/upload_with_list.gif)