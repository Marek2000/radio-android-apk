# Radio Android — zdalna biblioteka logotypów

Biblioteka utrzymywana niezależnie od pliku APK. Obrazy w `logos/`, a indeks nazw i aliasów w `stations.json`.

Aby dodać stację: przygotuj grafikę WebP, umieść ją w `logos/`, następnie dopisz obiekt `{id,name,aliases,logo}` w `stations.json`. Pole `logo` musi być wyłącznie nazwą pliku, bez adresu URL i katalogów. Dopasowanie nazw jest ścisłe po normalizacji (polskie znaki, wielkość liter, interpunkcja).

Aplikacja pobiera indeks najwyżej raz na 7 dni; obrazy na żądanie. Ręcznie ustawione logotypy użytkownika nie są zastępowane.

## Pochodzenie

Pierwsze 3 logotypy pochodzą z przekazanej przez użytkownika paczki `logotypy_2018`. Radio Na Stoku pochodzi z przekazanego przez użytkownika obrazu. Historyczne logotypy mogą nie odpowiadać aktualnemu brandingowi. Prawa do logotypów i znaków towarowych pozostają przy ich właścicielach; przed rozszerzoną dystrybucją należy zweryfikować status licencyjny.