# Porównanie z SJP.pl

Nasze listy są w grze domyślne (STANDARD), a SJP.pl zostaje do wyboru na stałe. Dlatego mierzymy, gdzie się od niej różnią. SJP.pl jest tu wyłącznie miarą: nie kopiujemy z niego słów ani nie dobieramy reguł tak, żeby się z nim zgadzać.

**Stan:** wydanie LL-PL v30 (2026-10-14) a lista growa SJP.pl `20260820` (3 240 471 słów, CC BY 4.0). Porównanie obejmuje 32 litery i długość 2–15.

| | BROAD | STANDARD | SJP.pl |
|---|---:|---:|---:|
| **różne słowa:** jaką część listy SJP.pl mamy | 81,1% | 78,1% | — |
| **teksty:** jaką część wszystkich słów w prawdziwych tekstach (korpus KWJP, 73 mln wystąpień) znamy | 95,3% | 95,2% | 95,4% |

Pierwsza miara liczy każde słowo raz. Druga waży je tym, jak często pojawia się w tekstach: częste `się` liczy się wtedy 1,7 mln razy, a rzadkie `fulminowałabyś` ani razu.

## Wnioski
- **W tekstach znamy prawie tyle słów co SJP.pl** (95,3% wobec 95,4%). W v25 było 93,0%; różnicę robiły `się` i `siebie`, brakujące w eksporcie SGJP. Niewielki spadek od v27 dają usunięte marki i nazwy: miara nie odróżnia „Ford” od `ford`.
- **v30 prawie nie zmienia wyników.** STANDARD ma 2 269 słów SJP.pl więcej (brakuje 708 102 zamiast 710 371), dzięki formom przywróconym w [#4](https://github.com/robmar-net/literaki-slownik/issues/4). Usunięte formy `nie…` ([#5](https://github.com/robmar-net/literaki-slownik/issues/5)) prawie nie były w SJP.pl: tylko 2 z 346 (`niemikro`, `nienijako`).
- **Brakuje nam około 611 tys. różnych słów SJP.pl.** 98% z nich nie ma w SGJP i prawie żadne nie występuje w korpusie. Razem to 0,25% słów w tekstach.
- **Mamy 851 tys. słów, których SJP.pl nie ma.** To głównie pełne odmiany dawnych i rzadkich słów. Najczęstsze z nich: [Słowa spoza SJP.pl](Slowa-spoza-SJP.pl).
- **Krótkie słowa:** 2 litery: 23 tylko w SJP.pl, 10 tylko u nas; 3 litery: 247 i 152.
- **SJP.pl nie dopuszcza nazw własnych**, ale ma osobne zwykłe słowa o tym samym zapisie (`kraków` od „krak”, `janusz`, `mm`). SGJP ich nie zna: to luka źródła.
- **Znana luka:** przymiotniki z przedrostkiem spoza SGJP (`antydumpingowy`).

## Najczęstsze brakujące słowa
Lista 2000 najczęstszych słów SJP.pl, których nie mamy, z powodem przy każdym: [Brakujące słowa SJP.pl](Brakujace-slowa-SJP.pl).
- **BROAD:** 60% to słowa spoza SGJP, głównie angielskie i wykrzykniki (`play`, `sorry`, `hmm`). Około 33% to nazwy własne (`ewa`, `europa`, `kraków`).
- **STANDARD:** 529 słów (26%) ma w SGJP oznaczenie „daw.” albo „przest.”, czasem razem z nazwą własną; w v29 było 615 (31%). Z dawnej listy 2000 wróciło 131 słów, wszystkie przez wyjątki [#4](https://github.com/robmar-net/literaki-slownik/issues/4): `desperacja`, `niezbędnik`, `familia`, `surdut`. Brakujących słów obecnych w KWJP jest 7 202 zamiast 7 647.

## Najczęstsze słowa spoza SJP.pl
Lista 2000 najczęstszych naszych słów, których SJP.pl nie ma, ze źródłem przy każdym: [Słowa spoza SJP.pl](Slowa-spoza-SJP.pl).
- **Prawie żadne nie występuje w tekstach.** W korpusie jest tylko 1 211 takich słów STANDARD (1 735 BROAD). Razem to około 0,1% słów w tekstach.
- **Na górze listy są małoliterowe hasła SGJP o zapisie imion, miast i marek** (`paweł`, `ukraina`, `lublin`, `daewoo`, `ipad`). Liczba wystąpień zawiera tu „Paweł” czy „Lublin”, więc te słowa wyglądają na częstsze, niż są. SJP.pl takich haseł nie ma.
- **Wada konstrukcji `nie-` naprawiona w v30:** `nieta`, `nieto` (od „ten”) i `niewideo` już nie są na liście ([#5](https://github.com/robmar-net/literaki-slownik/issues/5)). W 2000 słów STANDARD nie ma już żadnej konstrukcji `nie-`.

Pełny raport (stan v29): [sjp-benchmark-v29.md](https://github.com/robmar-net/literaki-slownik/blob/main/.maister/tasks/development/2026-10-04-generator-broad-standard/analysis/evidence/sjp-benchmark-v29.md) (wcześniej [v27](https://github.com/robmar-net/literaki-slownik/blob/main/.maister/tasks/development/2026-10-04-generator-broad-standard/analysis/evidence/sjp-benchmark-v27.md), [v25](https://github.com/robmar-net/literaki-slownik/blob/main/.maister/tasks/development/2026-10-04-generator-broad-standard/analysis/evidence/sjp-benchmark-v25.md)) · skrypt: [`scripts/benchmark_sjp.py`](https://github.com/robmar-net/literaki-slownik/blob/main/scripts/benchmark_sjp.py)

Atrybucja: lista słów „Słownik języka polskiego”, © sjp.pl, CC BY 4.0.
