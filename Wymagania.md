# Funkcjonalne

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
* kursy walut zaciągamy ze strony [NBP](http://api.nbp.pl/).

# Technologiczne

* aplikacja składa się z części serwerowej oraz klienckiej
* część serwerowa powinna być oparta o framework [Express.js](https://expressjs.com/)
* część kliencka powinna być oparta o framework [React.js](https://reactjs.org/)
* aplikacja powinna posiadać testy jednostkowe, napisane w oparciu o framework [Jest](https://jestjs.io/)
* pokrycie kodu testami jednostkowymi nie powinno być mniejsze niż 80%
