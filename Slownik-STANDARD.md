# Słownik STANDARD

**Cel:** współczesna polszczyzna zgodna z zasadami pisowni obowiązującymi od 2026 r. Bez form, które SGJP opisuje jako dawne, chyba że są dziś w użyciu. Zawsze jest podzbiorem [[BROAD|Slownik-BROAD]].

**Stan:** 3 090 194 słów (wydanie LL-PL v29) · **pobieranie:** [LL-PL-STANDARD.txt.gz](https://github.com/robmar-net/literaki-slownik/releases/download/llpl-v29/LL-PL-STANDARD.txt.gz), sha256 rozpakowanego pliku `a432c7c5…9d877`

## Filtry ponad BROAD

| filtr | przykłady (są w BROAD, nie ma w STANDARD) | podstawa |
|---|---|---|
| formy oznaczone jako dawne lub przestarzałe (`daw.`, `przest.`) | `ninie`, `trzykroć`, `azaliż` | kwalifikatory SGJP |
| zapisy niezgodne z pisownią 2026 | `jeśliby` (dziś: „jeśli by”) | RJP 2026 |

**Wyjątek od dawności:** forma wraca do STANDARD, jeśli ma co najmniej 30 wystąpień zapisanych małymi literami w tekstach nieliterackich KWJP, czyli w prasie i literaturze faktu. Wystąpień z wielkiej litery nie liczymy: „Nowak” nie dowodzi dawnego `nowak` (przybysz). Beletrystykę pomijamy, bo stylizuje. Dzięki temu zostają `wraz`, `ponoć`, `ilekroć`, `niewiasta`, `hospicjum`, choć SGJP oznacza je jako dawne.

Formy rzadkie, gwarowe, potoczne i środowiskowe zostają, bo nie są błędne ani przestarzałe.

Węższe słowniki z niego: [[POP|Slownik-POP]] i [[POP0|Slownik-POP0]] (w przygotowaniu).

## Szczegóły
- [Decyzja o progu współczesnego użycia (runda 4)](https://github.com/robmar-net/literaki-slownik/blob/main/.maister/tasks/development/2026-10-04-generator-broad-standard/analysis/evidence/round4-sjp-benchmark-fixes-decision.md) · [tylko małe litery (runda 7)](https://github.com/robmar-net/literaki-slownik/blob/main/.maister/tasks/development/2026-10-04-generator-broad-standard/analysis/evidence/round7-contemporary-use-lowercase-decision.md)
- [Etykiety i ich warunki](https://github.com/robmar-net/literaki-slownik/blob/main/docs/generator/etykiety.md) · [Ortografia 2026](https://github.com/robmar-net/literaki-slownik/blob/main/docs/generator/ortografia.md)
