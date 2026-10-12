# Porównanie z SJP.pl

Nasze listy mają zastąpić w grze listę SJP.pl, dlatego mierzymy, gdzie się od niej różnią. SJP.pl jest tu wyłącznie miarą: nie kopiujemy z niego słów ani nie dobieramy reguł tak, żeby się z nim zgadzać.

**Stan:** wydanie LL-PL v29 a lista growa SJP.pl `20260820` (3 240 471 słów, CC BY 4.0). Porównanie obejmuje 32 litery i długość 2–15.

| | BROAD | STANDARD | SJP.pl |
|---|---:|---:|---:|
| **różne słowa:** jaką część listy SJP.pl mamy | 81,1% | 78,1% | — |
| **teksty:** jaką część wszystkich słów w prawdziwych tekstach (korpus KWJP, 73 mln wystąpień) znamy | 95,3% | 95,2% | 95,4% |

Pierwsza miara liczy każde słowo raz. Druga waży je tym, jak często pojawia się w tekstach: częste `się` liczy się wtedy 1,7 mln razy, a rzadkie `fulminowałabyś` ani razu.

## Wnioski
- **W tekstach znamy prawie tyle słów co SJP.pl** (95,3% wobec 95,4%). W v25 było 93,0%; różnicę robiły `się` i `siebie`, brakujące w eksporcie SGJP. Niewielki spadek od v27 dają usunięte marki i nazwy: miara nie odróżnia „Ford” od `ford`.
- **Brakuje nam około 611 tys. różnych słów SJP.pl.** 98% z nich nie ma w SGJP i prawie żadne nie występuje w korpusie. Razem to 0,25% słów w tekstach.
- **Mamy 851 tys. słów, których SJP.pl nie ma.** To głównie pełne odmiany dawnych i rzadkich słów. Najczęstsze z nich: [Słowa spoza SJP.pl](Slowa-spoza-SJP.pl).
- **Krótkie słowa:** 2 litery: 23 tylko w SJP.pl, 10 tylko u nas; 3 litery: 247 i 152.
- **SJP.pl nie dopuszcza nazw własnych**, ale ma osobne zwykłe słowa o tym samym zapisie (`kraków` od „krak”, `janusz`, `mm`). SGJP ich nie zna: to luka źródła.
- **Znana luka:** przymiotniki z przedrostkiem spoza SGJP (`antydumpingowy`).

## Najczęstsze brakujące słowa
Lista 2000 najczęstszych słów SJP.pl, których nie mamy, z powodem przy każdym: [Brakujące słowa SJP.pl](Brakujace-slowa-SJP.pl).
- **BROAD:** 60% to słowa spoza SGJP, głównie angielskie i wykrzykniki (`play`, `sorry`, `hmm`). Około 33% to nazwy własne (`ewa`, `europa`, `kraków`).
- **STANDARD:** 615 słów (31%) ma w SGJP oznaczenie „daw.” albo „przest.”, czasem razem z nazwą własną. Część to słowa żywe: `desperacja`, `ekscytacją`, `niezbędnik`, `familia`. To kandydat do decyzji o regule form dawnych: [#4](https://github.com/robmar-net/literaki-slownik/issues/4).

## Najczęstsze słowa spoza SJP.pl
Lista 2000 najczęstszych naszych słów, których SJP.pl nie ma, ze źródłem przy każdym: [Słowa spoza SJP.pl](Slowa-spoza-SJP.pl).
- **Prawie żadne nie występuje w tekstach.** W korpusie jest tylko 1 216 takich słów STANDARD (1 740 BROAD). Razem to około 0,1% słów w tekstach.
- **Na górze listy są małoliterowe hasła SGJP o zapisie imion, miast i marek** (`paweł`, `ukraina`, `lublin`, `daewoo`, `ipad`). Liczba wystąpień zawiera tu „Paweł” czy „Lublin”, więc te słowa wyglądają na częstsze, niż są. SJP.pl takich haseł nie ma.
- **Możliwa wada konstrukcji `nie-`:** `nieta`, `nietę`, `nieto` (od „ten”) i `niewideo`. Do sprawdzenia.

Pełny raport: [sjp-benchmark-v29.md](https://github.com/robmar-net/literaki-slownik/blob/main/.maister/tasks/development/2026-10-04-generator-broad-standard/analysis/evidence/sjp-benchmark-v29.md) (wcześniej [v27](https://github.com/robmar-net/literaki-slownik/blob/main/.maister/tasks/development/2026-10-04-generator-broad-standard/analysis/evidence/sjp-benchmark-v27.md), [v25](https://github.com/robmar-net/literaki-slownik/blob/main/.maister/tasks/development/2026-10-04-generator-broad-standard/analysis/evidence/sjp-benchmark-v25.md)) · skrypt: [`scripts/benchmark_sjp.py`](https://github.com/robmar-net/literaki-slownik/blob/main/scripts/benchmark_sjp.py)

Atrybucja: lista słów „Słownik języka polskiego”, © sjp.pl, CC BY 4.0.
