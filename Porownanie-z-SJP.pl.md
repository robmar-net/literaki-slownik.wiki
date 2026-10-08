# Porównanie z SJP.pl

Nasze listy mają zastąpić w grze listę SJP.pl, dlatego mierzymy, gdzie się od niej różnią. SJP.pl jest tu wyłącznie miarą: nie kopiujemy z niego słów ani nie dobieramy reguł tak, żeby się z nim zgadzać.

**Stan:** wersja robocza v25 a lista growa SJP.pl `20260820` (3 240 471 słów, CC BY 4.0). Porównanie obejmuje 32 litery i długość 2–15.

| | BROAD | STANDARD | SJP.pl |
|---|---:|---:|---:|
| **różne słowa:** jaką część listy SJP.pl mamy | 80,9% | 77,8% | — |
| **teksty:** jaką część wszystkich słów w prawdziwych tekstach (korpus KWJP, 73 mln wystąpień) znamy | 93,0% | 92,8% | 95,4% |

Pierwsza miara liczy każde słowo raz. Druga waży je tym, jak często pojawia się w tekstach: częste `się` liczy się wtedy 1,7 mln razy, a rzadkie `fulminowałabyś` ani razu.

## Wnioski
- **Brakuje nam około 620 tys. różnych słów SJP.pl.** W 98% to słowa, których nie ma w SGJP, i prawie wszystkie (605 tys.) nie występują w korpusie ani razu. Razem dają tylko około 0,25% słów w tekstach.
- **W tekstach różnica (93,0% wobec 95,4%) to prawie w całości dwa bardzo częste słowa: `się` i `siebie`** (razem 2,45% wszystkich wystąpień). Brakowało ich w eksporcie SGJP, a v26 je dodaje. Po tej zmianie pokrycie tekstów powinno zrównać się z SJP.pl, choć różnych słów nadal będzie brakować.
- **Mamy 851 tys. słów, których SJP.pl nie ma.** To głównie pełne odmiany dawnych i rzadkich słów, a także zwykłe słowa, jak `warszawa` (samochód) czy `ford`.
- **Krótkie słowa różnią się niewiele:**
  - 2 litery: 23 tylko w SJP.pl, 18 tylko u nas;
  - 3 litery: 247 i 176.
- **Część słów odpada u nas jako nazwy własne lub skróty, a SJP.pl je dopuszcza.** SJP.pl nie dopuszcza nazw własnych (`Kraków` i `Ewa` są tam niedopuszczalne). Dopuszcza jednak osobne, zwykłe słowa o tym samym zapisie: `kraków` (od „krak”), `janusz` (potocznie: skąpiec), `mm` (wykrzyknik). SGJP takich zwykłych znaczeń nie zna, więc to luka źródła, a nie różnica zasad gry. Dotyczy to najwyżej około 8,5 tys. słów.
- **Znana luka:** niektóre nowsze przymiotniki z przedrostkiem (`antydumpingowy`, `prorosyjski`). Nie ma ich w samym SGJP.

Pełny raport: [sjp-benchmark-v25.md](https://github.com/robmar-net/literaki-slownik/blob/main/.maister/tasks/development/2026-10-04-generator-broad-standard/analysis/evidence/sjp-benchmark-v25.md) · skrypt: [`scripts/benchmark_sjp.py`](https://github.com/robmar-net/literaki-slownik/blob/main/scripts/benchmark_sjp.py)

Atrybucja: lista słów „Słownik języka polskiego”, © sjp.pl, CC BY 4.0.
