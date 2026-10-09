# Porównanie z SJP.pl

Nasze listy mają zastąpić w grze listę SJP.pl, dlatego mierzymy, gdzie się od niej różnią. SJP.pl jest tu wyłącznie miarą: nie kopiujemy z niego słów ani nie dobieramy reguł tak, żeby się z nim zgadzać.

**Stan:** wersja robocza v27 a lista growa SJP.pl `20260820` (3 240 471 słów, CC BY 4.0). Porównanie obejmuje 32 litery i długość 2–15.

| | BROAD | STANDARD | SJP.pl |
|---|---:|---:|---:|
| **różne słowa:** jaką część listy SJP.pl mamy | 81,1% | 78,1% | — |
| **teksty:** jaką część wszystkich słów w prawdziwych tekstach (korpus KWJP, 73 mln wystąpień) znamy | 95,4% | 95,3% | 95,4% |

Pierwsza miara liczy każde słowo raz. Druga waży je tym, jak często pojawia się w tekstach: częste `się` liczy się wtedy 1,7 mln razy, a rzadkie `fulminowałabyś` ani razu.

## Wnioski
- **W tekstach znamy tyle samo słów co SJP.pl** (95,4%). W v25 było 93,0%; różnicę robiły `się` i `siebie`, brakujące w eksporcie SGJP.
- **Brakuje nam około 611 tys. różnych słów SJP.pl.** 98% z nich nie ma w SGJP i prawie żadne nie występuje w korpusie. Razem to 0,25% słów w tekstach.
- **Mamy 852 tys. słów, których SJP.pl nie ma.** To głównie pełne odmiany dawnych i rzadkich słów.
- **Krótkie słowa:** 2 litery: 23 tylko w SJP.pl, 10 tylko u nas; 3 litery: 247 i 153.
- **SJP.pl nie dopuszcza nazw własnych**, ale ma osobne zwykłe słowa o tym samym zapisie (`kraków` od „krak”, `janusz`, `mm`). SGJP ich nie zna: to luka źródła.
- **Znane luki:** przymiotniki z przedrostkiem spoza SGJP (`antydumpingowy`), marki małą literą (`ford`, `toyota`) jeszcze przechodzą.

Pełny raport: [sjp-benchmark-v27.md](https://github.com/robmar-net/literaki-slownik/blob/main/.maister/tasks/development/2026-10-04-generator-broad-standard/analysis/evidence/sjp-benchmark-v27.md) (wcześniej [v25](https://github.com/robmar-net/literaki-slownik/blob/main/.maister/tasks/development/2026-10-04-generator-broad-standard/analysis/evidence/sjp-benchmark-v25.md)) · skrypt: [`scripts/benchmark_sjp.py`](https://github.com/robmar-net/literaki-slownik/blob/main/scripts/benchmark_sjp.py)

Atrybucja: lista słów „Słownik języka polskiego”, © sjp.pl, CC BY 4.0.
