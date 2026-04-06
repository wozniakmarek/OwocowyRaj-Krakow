# OwocowyRaj-Krakow

Statyczna strona wizytowka sklepu **Owocowy Raj** przygotowana w czystym HTML i CSS. Projekt jest lekki, prosty w utrzymaniu i gotowy do publikacji na GitHub Pages.

## Struktura plikow

```text
.
|-- index.html
|-- README.md
|-- .gitignore
|-- robots.txt
`-- assets
    |-- css
    |   `-- styles.css
    `-- img
        |-- favicon.svg
        |-- hero-market-scene.svg
        |-- kozlowek-owoce.png
        `-- produce-display.svg
```

## Co najczesciej edytowac

Najwazniejsze tresci do podmiany znajduja sie w pliku `index.html`:

- nazwa i opis sklepu w sekcji hero
- historia sklepu w sekcji `O sklepie`
- dane kontaktowe w sekcji `Kontakt`
- godziny otwarcia w sekcji `Godziny otwarcia`

Wyszukaj w pliku `index.html` fragmenty oznaczone nawiasami kwadratowymi, np.:

- `[tu wpisz adres sklepu w Krakowie]`
- `[tu wpisz numer telefonu]`
- `[tu wpisz adres e-mail]`
- `[07:00 - 18:00]`

## Jak uruchomic lokalnie

1. Otworz plik `index.html` w przegladarce.
2. Strona nie wymaga builda ani instalacji zaleznosci.

## Publikacja na GitHub Pages

1. Utworz publiczne repozytorium `OwocowyRaj-Krakow`.
2. Wypchnij pliki na branch `main`.
3. W GitHub przejdz do `Settings` -> `Pages`.
4. W sekcji `Build and deployment` wybierz:
   - `Source`: `Deploy from a branch`
   - `Branch`: `main`
   - `Folder`: `/(root)`
5. Zapisz ustawienia.
6. Po chwili strona bedzie dostepna pod adresem:
   `https://<twoj-login>.github.io/OwocowyRaj-Krakow/`

## Wskazowki dla wlasciciela

- Przed publikacja uzupelnij prawdziwy adres, telefon, e-mail i godziny otwarcia.
- Jesli chcesz dodac mapke Google, najlepiej wstaw link do mapy lub osadzony iframe pod sekcja kontaktu.
- Jesli pojawia sie oferta sezonowa, wystarczy podmienic opisy w sekcji `Oferta` bez przebudowy calej strony.
