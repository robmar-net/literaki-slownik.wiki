# Porównanie z SJP.pl

Nasze listy mają zastąpić w grze listę SJP.pl, dlatego mierzymy, gdzie się od niej różnią. SJP.pl jest tu wyłącznie miarą: nie kopiujemy z niego słów ani nie dobieramy reguł tak, żeby się z nim zgadzać.

**Stan:** wersja robocza v25 a lista growa SJP.pl `20260820` (3 240 471 słów, CC BY 4.0). Porównanie obejmuje 32 litery i długość 2–15.

| | BROAD | STANDARD | SJP.pl |
|---|---:|---:|---:|
| ile słów SJP.pl mamy | 80,9% | 77,8% | — |
| ile wystąpień słów w tekstach pokrywamy (KWJP) | 93,0% | 92,8% | 95,4% |

## Wnioski
- **Brakujące słowa SJP.pl to w 98% słowa, których nie ma w SGJP.** Prawie wszystkie (605 tys.) nie występują w korpusie ani razu.
- **Prawie całą różnicę w pokryciu tekstów robiły `się` i `siebie`.** Brakowało ich w eksporcie SGJP, a v26 je dodaje.
- **Mamy 851 tys. słów, których SJP.pl nie ma.** To głównie pełne odmiany dawnych i rzadkich słów, a także zwykłe słowa, jak `warszawa` (samochód) czy `ford`.
- **Krótkie słowa różnią się niewiele:**
  - 2 litery: 23 tylko w SJP.pl, 18 tylko u nas;
  - 3 litery: 247 i 176.
- **SJP.pl przyjmuje część słów, które zasady gry wykluczają:** nazwy własne małą literą (`ewa`, `kraków`) i skróty (`mm`).
- **Znana luka:** niektóre nowsze przymiotniki z przedrostkiem (`antydumpingowy`, `prorosyjski`). Nie ma ich w samym SGJP.

Pełny raport: [sjp-benchmark-v25.md](https://github.com/robmar-net/literaki-slownik/blob/main/.maister/tasks/development/2026-10-04-generator-broad-standard/analysis/evidence/sjp-benchmark-v25.md) · skrypt: [`scripts/benchmark_sjp.py`](https://github.com/robmar-net/literaki-slownik/blob/main/scripts/benchmark_sjp.py)

Atrybucja: lista słów „Słownik języka polskiego”, © sjp.pl, CC BY 4.0.
