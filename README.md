# LICW OverLearn BootCamp – linki MCW

Statyczna strona z ćwiczeniami CW (Morse Code World) w kolejności z przewodnika: lekcje, wyszukiwarka i odhaczanie postępów (zapis lokalnie w przeglądarce).

## Publikacja na GitHub Pages
1. Utwórz repozytorium i wgraj wszystkie pliki z folderu.
2. Settings → Pages → Deploy from a branch → `main`, folder `/ (root)`.
3. Strona będzie pod `https://<login>.github.io/<repozytorium>/`.

## Źródła
Materiały OverLearn: Long Island CW Club (LICW). Trener: https://morsecode.world. To repozytorium zawiera linki i opisy ustawień, nie same teksty ćwiczeń.

## Instalacja na telefonie
- Android (Chrome): menu ⋮ → Zainstaluj aplikację / Dodaj do ekranu głównego.
- iPhone (Safari): Udostępnij → Do ekranu początkowego.

## Format polskich list słów (`*_PL.txt`)
Plik tekstowy w UTF-8, o składni JSON. Cała zawartość to lista grup, po jednej grupie w linii. Grupa to litera (A–Z, bez polskich znaków) i lista wpisów `{BEZ PL | Z PL}`: przed `|` słowo bez znaków diakrytycznych, po `|` poprawna polska pisownia. Słowa zaczynające się od litery ze znakiem trafiają do grupy litery podstawowej (ŁOŚ → L, ŻAR → Z).

## Polish word list format (`*_PL.txt`)
A UTF-8 text file using JSON syntax. The content is a list of groups, one group per line. Each group is a letter (A–Z, without Polish diacritics) and a list of `{PLAIN | POLISH}` entries: the word without diacritics before `|`, the correct Polish spelling after it. Words starting with an accented letter go in the base letter's group (ŁOŚ → L, ŻAR → Z).

```json
[
  ["L", ["{LOS | LOS}", "{LOS | ŁOŚ}"]],
  ["Z", ["{ZAR | ŻAR}"]]
]
```
