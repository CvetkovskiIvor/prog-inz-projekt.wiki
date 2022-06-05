# _Ideja projekta_
Inicijalna ideja za provedbu ovog projekta bila nam je izrada društvene mreže na kojoj će igrači računalnih igara moći razmijenjivati iskustva komunicirati s ostalim članovima i pratiocima određenih zajednica. Svaki će korisnik moći imati svoju personaliziranu stranicu profila na kojoj će moći istaknuti fotografiju profila, naslovnu fotografiju te prostor za detalje o sebi. Korisnici koji su međusobno na listi prijatelja će moći razmijenjivati poruke. Svaki će korisnik na početnoj stranici imati mogućnost prijave i registracije na ovu gaming stranicu. Početna stranica biti će feed na kojemu će se prikazivati relevantni sadržaji s obzirom na to koje stranice ili zajednice korisnik prati.
##  _Kompetencije i zahtjevi za izradu_
S obzirom na to da smo se u ovom projektu odlučili za izradu web-aplikacije bilo nam je potrebno predznanje iz određenih programskih jezika, kao što su JavaScript, CSS, HTML i drugi. Kako bi lakše pristupili izradi, odlučili smo se koristiti React-om, Node.js-om, Express-om i MongoDB-om.
# _Proces izrade_
## Update 16.4.2022.
Na samom početku izradili smo 5 issue-a na GitHub-u.
1. Izrada Navbar-a
2. Community header
3. Izrada login page-a
4. Content template
5. Profil za korisnike


Podijelili smo zadatke među članovima te smo krenuli s izradom. U pisanju koda i izradi sastavnica web stranice koristili smo se stranicom Material UI koja nam je znatno olakšala sa slaganjem komponenata unutar određenog view-a.
Prije početka samog rada na aplikaciji izradili smo WBS i PERT dijagrame koji prikazuju plan i ideju kreiranja naše stranice te težinu i međusobni utjecaj zadataka.
Na početku smo izradili prvu verziju navbara u kojemu smo ukomponirali login i sign up pop-up windows. Nastavili smo s razvijanjem stranice profila u kojoj smo dodali prostore za postavljanje i uploadanje fotografije profila i naslovnice te text box unutar kojega je moguće pisati i pohraniti promjene a ima svrhu About sekcije unutar profilne stranice.
Trenutno razvijamo te stranica još nije poprimila funkcionalnosti, ali uskoro ćemo se i time početi baviti. Sada smo u fazi usavršavanja izgleda stranica te dodavanja komponenti za koje mislimo da će nam kasnije korisiti te kojima ćemo kasnije dodijeliti i određenu funkcionalnost.
## Update 22.4.2022.
Prethodnih dana radili smo na završnim stavkama frontenda te smo u projekt uključili većinu sadržaja za kojeg nam sada slijedi pridodavanje funkcionalnosti tj. programiranje backenda. Konkretno za razvijanje backenda odlučili smo se za Express, Node.js i data platform MongoDB. Za inicijalizaciju bilo je potrebno preuzeti nužne dependency-e, zatim omogućiti spajanja aplikacije s bazom podataka te definirati funkcije za dohvaćanje i slanje podataka u bazu. Uslijedila je implementacija te funkcionalnosti komunikacije u frontendu.

U sljedećem dijelu koda prikazani su reduceri koji primaju trenutno stanje iz store-a i action koji dolazi iz frontend-a. Kada dođe do promjene, ovim funkcijama se promjene prosljeđuje u store gdje se postojeće stanje zamijenjuje novim stanjem koje je izmijenjeno u reducerima.
```
     export default (posts = [], action)=>{
        switch(action.type){
            case 'FETCH_ALL':
                return action.payload;
            case 'CREATE':
                return[...posts, action.payload];
            case 'LIKE':
                return posts.map((post) => (post.id === action.payload.id ? action.payload : post));
            case 'DISLIKE':
                return posts.map((post) => (post.id === action.payload.id ? action.payload : post));
            default:
                return posts;
                    
        }
    };
```
Članovima grupe dodijeljeni su sljedeći zadaci:
1. Redizajn navbar-a
2. Omogućiti povlačenje podataka iz backend-a(nastavak)
3. Dizajn community page-a
4. Dizajn profile page-a
5. Dizajn home page-a

## Update 26.4.2022.
Prethodnih nekoliko dana smo se bavili zadanim issue-ima. Navbar poprima novi dizajn, a baza podataka je spojena s aplikacijom stoga kada se u frontendu dodaje objava, ona se sa svim svojim svojstvima sprema u bazu podataka. Unutar nje je uvijek moguće vidjeti podatke o objavi(autor, tekstualni i slikovni sadržaj te oznake "sviđa mi se" i "ne sviđa mi se"). Intenzivno se radi na izgledu home page-a. Na home page-u, objave se nižu jedna ispod druge s obzirom na stanje u bazi podataka. Dizajn community i profile page-a su još uvijek u fazi razvoja te im se finalizira izgled i dodaje funkcionalnost.

## Update 22.5.2022.
U daljnjem razvijanju aplikacije posvećujemo se funkcionalnosti login-a i signup-a te se riješavaju bugovi.
Također su formirani novi zadaci:
1. Redizajn input forme
2. Implementacija delete post-a
3. Implementacija search bar-a u navbaru
4. Dodati back-to-top button
5. Dodati komentare na post
6. Dinamični navbar
7. Kreirati tablicu za komentare i povezati sa stranicom

## Update 5.6.2022.
U prethodna 2 tjedna input forma za dodavanje novih objava poprimila je potpuno novi dizajn i funkcionalnost, razvijen je prototip funkcionalnog search bar-a u Navbaru te je naslovnoj stranici dodan back to top button. Radi se na dovršavanju funkcionalnosti dodavanja komentara pojedinim objavama te njihovim adekvatnim prikazom ispod objava. Pored prethodno navedenih zadanih issue-a preostaju nam još sitne preinake izgleda stranica i usklađivanje rada kako bi aplikacija funkcionirala ispravno u svim slučajevima.