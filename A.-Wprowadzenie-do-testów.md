# Plan

# Rodzaje testów

- jednostkowe
- integracyjne
- end-to-end

# Testy jednostkowe

Testujemy małą jednostkę oprogramowania (np. klasę lub pojedynczą funkcję) w odosobnieniu od innych części programu

# Testy integracyjne

To testy które wykonujemy w celu wykrycia błędów w interfejsach i interakcjach pomiędzy modułami

# Przykład z życia

Weryfikują działanie oprogramowania z punktu widzenia końcowego użytkownika

# Piramida testów

# Na co poświęcamy uwagę

- 70% testy jednostkowe
- 20% testy integracyjne
- 10% testy end-to-end

# Dlaczego warto pisać testy ?

- upewniamy się że nasz program działa poprawnie
- gwarantujemy że program spełnia oczekiwania użytkownika
- chronimy się przed regresjami (błędami powstającymi podczas modyfikacji kodu)
- dobrze napisane testy dokumentują kod

# Dlaczego nie piszemy testów ?

- nie mamy czasu
- szef lub klient nie pozwala
- nie wiemy od czego zacząć

# Jakie powinny być testy jednostkowe ?

- proste w napisaniu
- czytelne
- niezawodne (wywalają się tylko jeśli jest bug w oprogramowaniu)
- szybkie (< 20 sek)

# Anatomia testu jednostkowego

- przygotuj otoczenie
- wywołaj akcję
- zweryfikuj wyniki

# W jaki sposób weryfikujemy wyniki ?

- sprawdzamy stan (np. czy wartości zmiennych są prawidłowe)
- sprawdzamy działanie (np. wywołanie innych metod)

# Co trzeba testować ?

- przede wszystkim logikę biznesową
- happy path
- przypadki brzegowe
- regresje

# Czego nie warto testować ?

- zbyt prostych metod (np. get/set)
- bibliotek zewnętrznych

# Pokrycie kodu - co to i po co to nam

- jest to % linijek kodu wykonywanych podczas testów
- żeby wiedzieć gdzie mamy napisać kolejny test :)

# Mocki, szpiegi - co to ?

- 
- 

# Jak pisać testowalny kod

- stosować zasadę jednej odpowiedzialności
- ograniczać ilość efektów ubocznych
- nie polegać na globalnych danych

# TDD

Jest to skrót od Test-Driven Development.

- skupia się na procesie napisania testów
- najpierw piszemy test, potem implementację (i tak w kółko)

# Krąg życia TDD

# BDD

Skrót od Behavior-driven development. 

- definiują strukturę formułowania wymagań
- dopełnia się z TDD

# BDD, Given-When-Then

- Given - ustawia kontekst (np. określa wartości początkowe)
- When - opisuje akcję lub zdarzenia
- Then - określa oczekiwane wyniki

# Framework Jest

- prosty w użyciu
- praktycznie nie wymaga konfiguracji
- ma w sobie praktycznie wszystko - runner, strukturę, asercje
- rozszerzalny

# Inne frameworki i biblioteki

- Mocha
- Jasmine
- Chai
- Sinon

