# Słownik STANDARD

**Cel:** współczesna polszczyzna zgodna z zasadami pisowni obowiązującymi od 2026 r. Bez form, które SGJP opisuje jako dawne, chyba że są dziś w użyciu. Zawsze jest podzbiorem [[BROAD|Slownik-BROAD]].

**Stan:** 3 092 240 słów (wydanie [LL-PL v30](https://github.com/robmar-net/literaki-slownik/releases/tag/llpl-v30), 2026-10-14) · **pobieranie:** [LL-PL-STANDARD.txt.gz](https://github.com/robmar-net/literaki-slownik/releases/download/llpl-v30/LL-PL-STANDARD.txt.gz), sha256 rozpakowanego pliku `dab4f3bc…39fa7d`

## Filtry ponad BROAD

| filtr | przykłady (są w BROAD, nie ma w STANDARD) | podstawa |
|---|---|---|
| formy oznaczone jako dawne lub przestarzałe (`daw.`, `przest.`) | `ninie`, `trzykroć`, `azaliż` | kwalifikatory SGJP |
| zapisy niezgodne z pisownią 2026 | `jeśliby` (dziś: „jeśli by”) | RJP 2026 |

**Wyjątek od dawności:** forma wraca do STANDARD, jeśli ma co najmniej 30 wystąpień zapisanych małymi literami w tekstach nieliterackich KWJP, czyli w prasie i literaturze faktu. Wystąpień z wielkiej litery nie liczymy: „Nowak” nie dowodzi dawnego `nowak` (przybysz). Beletrystykę pomijamy, bo stylizuje. Dzięki temu zostają `wraz`, `ponoć`, `ilekroć`, `niewiasta`, `hospicjum`, choć SGJP oznacza je jako dawne.

**Lista wyjątków (od v30):** 2 382 współczesne formy, które SGJP oznacza jako dawne, a próg 30 wystąpień ich nie ratował, np. `desperacja`, `niezbędnik`, `familia`, `surdut`. Każdy wpis wskazuje jedną analizę SGJP i ma dowód użycia. Lista to edytowalny plik JSON: [`standard-age-exceptions.json`](https://github.com/robmar-net/literaki-slownik/blob/pop-v3/config/generator/standard-age-exceptions.json), [jak go zmienić](https://github.com/robmar-net/literaki-slownik/blob/pop-v3/docs/generator/wyjatki-dawnosci-standard.md), [#4](https://github.com/robmar-net/literaki-slownik/issues/4).

Formy rzadkie, gwarowe, potoczne i środowiskowe zostają, bo nie są błędne ani przestarzałe.

Węższe słowniki z niego: [[POP|Slownik-POP]] i [[POP0|Slownik-POP0]]. W przygotowaniu: [TEMATY](Slownik-TEMATY), 10 tematów, słowa z jednej dziedziny.

## Szczegóły
- [Decyzja o progu współczesnego użycia (runda 4)](https://github.com/robmar-net/literaki-slownik/blob/main/.maister/tasks/development/2026-10-04-generator-broad-standard/analysis/evidence/round4-sjp-benchmark-fixes-decision.md) · [tylko małe litery (runda 7)](https://github.com/robmar-net/literaki-slownik/blob/main/.maister/tasks/development/2026-10-04-generator-broad-standard/analysis/evidence/round7-contemporary-use-lowercase-decision.md)
- [Etykiety i ich warunki](https://github.com/robmar-net/literaki-slownik/blob/main/docs/generator/etykiety.md) · [Ortografia 2026](https://github.com/robmar-net/literaki-slownik/blob/main/docs/generator/ortografia.md)
