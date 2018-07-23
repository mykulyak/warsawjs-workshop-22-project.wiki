# Funkcjonalne

## ogólne

* klient może sprawdzić listę dostępnych walut
* klient może sprawdzić aktualne kursy walut (w danym dniu)
* klient może sprawdzić historyczne kursy danej waluty (dla zadanego przedziału)
* klient może "kupować" walutę obcą
* klient może "sprzedawać" walutę obcą
* klient może "wymieniać" jedną walutę na inną
* za operacje kantor pobiera prowizję
* prowizja za sprzedaż i kupno mogą się różnić
* kantor zapisuje w trwałym schowku informacje o transakcjach
* ilość kupionej oraz sprzedanej waluty
* kantor posiada interfejs terminałowy oraz Webowy
* kursy walut zaciągamy ze strony [NBP](http://api.nbp.pl/)
* aplikacja powinna posiadać interfejs administracyjny

## interfejs Webowy powinien umożliwiać

* szybki podgląd aktualnych kursów sprzedaży walut w danym dniu
* wybór operacji - kupno, sprzedaż czy wymiana
* wybór walut
    * jeśli sprzedajemy lub kupujemy, klient może wybrać tylko jedną walutę (wybór innej jest blokowany)
    * jeśli klient wymienia walutę, aplikacja wymaga zaznaczenie obu waluty
    * interfejs nie pozwala wybrać taką samą walutę kupna i sprzedaży
* wpisanie kwoty waluty
    * przy polu z kwotą powinien być napis wskazujący której waluty dotyczy 

## interfejs administracyjny powinien umożliwiać

* ustawienie osobnych kwot prowizji pobieranych przez kantor podczas kupno i sprzedaży
* podgląd statystyk sprzedaży
    * kwoty sprzedanych i zakupionych walut zgrupowane po dniu

# Technologiczne

* aplikacja składa się z części serwerowej oraz klienckiej
* aplikacja powinna być napisana w języku JavaScript, preferowana jest wersja standardu ES6 lub późniejszym
* część serwerowa powinna być oparta o framework [Express.js](https://expressjs.com/)
* część kliencka powinna być oparta o framework [React.js](https://reactjs.org/)
* aplikacja powinna posiadać testy jednostkowe, napisane w oparciu o framework [Jest](https://jestjs.io/)
* pokrycie kodu testami jednostkowymi nie powinno być mniejsze niż 80%
* aplikacja powinna być testowana automatycznie po każdym komicie do repozytorium na GitHub
* po udanych testach aplikacja powinna być budowana i udostępniana na serwisie [Heroku](http://heroku.com)
