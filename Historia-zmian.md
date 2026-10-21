# Historia zmian

Najnowsze na górze. Każda wersja polityki to nowy build. Wcześniejsze wyniki nie są nadpisywane.

| data | wersja | co się zmieniło |
|---|---|---|
| 2026-10-21 | POP00 — **w przygotowaniu** | nowy kierunek: znajome słowa i naturalne odmiany na podstawie POP0. [Opis](Slownik-POP00), [zadanie #10](https://github.com/robmar-net/literaki-slownik/issues/10). Filtry i progi czekają na zatwierdzenie; lista jeszcze niewydana |
| 2026-10-14 | **wydanie pop-v3** | POP i POP0 liczone na LL-PL v30. Granica to stały próg punktacji częstości, a nie limit 60 000 leksemów (POP) i 20 000 (POP0). Dzięki temu nowe słowa STANDARD nie wypychają innych. Progi tymczasowe: granice pop-v2; docelowe ustali [#6](https://github.com/robmar-net/literaki-slownik/issues/6). [POP](Slownik-POP) 1 229 303 słowa (+2 372 z #4, −319 z #5), [POP0](Slownik-POP0) 388 763 (+481, −227); [pobieranie](https://github.com/robmar-net/literaki-slownik/releases/tag/pop-v3) |
| 2026-10-14 | v30 — **wydanie LL-PL v30** | odbiór K1–K10 VERIFIED, [pobieranie](https://github.com/robmar-net/literaki-slownik/releases/tag/llpl-v30). STANDARD: wraca 2 382 współczesne formy wcześniej odrzucanych za dawność (`desperacja`, `niezbędnik`, `familia`); lista wyjątków to edytowalny plik JSON ([#4](https://github.com/robmar-net/literaki-slownik/issues/4)). BROAD i STANDARD: `nie` z zaimkami i słowami nieodmiennymi osobno, odpada `nieta`, `niemój`, `niesuper` ([#5](https://github.com/robmar-net/literaki-slownik/issues/5)). BROAD 3 479 018 (−346), STANDARD 3 092 240 (+2 382, −336) |
| 2026-10-12 | pomiar botów | bot na [POP](Slownik-POP) traci ok. 40 pkt na partię, na [POP0](Slownik-POP0) ok. 130, na [STANDARD](Slownik-STANDARD) przeciw [BROAD](Slownik-BROAD) ok. 14; [szczegóły](Boty-na-mniejszych-slownikach) |
| 2026-10-11 | **wydanie pop-v2** | poprawione POP/POP0: warianty jednego słowa razem (`pies`), kontrola najczęstszych słów; warunki list jak LL-PL. [POP](Slownik-POP) 1 227 250 słów, [POP0](Slownik-POP0) 388 509; [pobieranie](https://github.com/robmar-net/literaki-slownik/releases/tag/pop-v2) |
| 2026-10-11 | **wydanie pop-v1 — wycofane** (brak częstych słów, np. `pies`) | nowe słowniki popularnych słów: [POP](Slownik-POP) 1 219 614 słów, [POP0](Slownik-POP0) 380 489; [pobieranie](https://github.com/robmar-net/literaki-slownik/releases/tag/pop-v1) |
| 2026-10-11 | v29 — **wydanie LL-PL v29** | odbiór K1–K10 VERIFIED, [pobieranie](https://github.com/robmar-net/literaki-slownik/releases/tag/llpl-v29). STANDARD: wyjątek dla form dawnych liczy tylko zapis małymi literami, bo „Nowak” nie dowodzi `nowak`. Odpada 230 słów (`nowak`, `amerykanie`, `ali`). STANDARD 3 090 194 |
| 2026-10-10 | v28 | odrzucone marki zapisane w SGJP małą literą (`toyota`, `ford`, `warszawa` jako samochód); zostają hasła o zwykłym znaczeniu (`polonez`, `syrena`). BROAD 3 479 364, STANDARD 3 090 424 |
| 2026-10-09 | v27 | zasady gry z ZDS: `nie-` w każdym stopniu (`niedroższy`), `trzebaż`, `bodajem`; odrzucone `abc`, `desa`, `spodeń`. BROAD 3 479 827, STANDARD 3 090 887 |
| 2026-10-08 | v26 (nie budowany osobno) | dodane `się`/`siebie`; odrzucone skróty zapisane jako rzeczowniki (`nr`, `sms`, `bmw`) i tematy typu `mogł`; poprawione wyjątki nazw mieszkańców (`sielanka`); STANDARD zachowuje dawne formy, które są dziś w użyciu (`wraz`, `ponoć`) |
| 2026-10-08 | v25 | pierwsze pełne listy: BROAD 3 469 938, STANDARD 3 081 120; `doń`, `nań` dopuszczone |
| 2026-10-08 | v24 | zamknięta lista klas gramatycznych i warunki gry z zasad Kurnika |
| 2026-10-08 | v22–v23 | decyzje właściciela: nazwy mieszkańców wielką literą, `polsku` i `wznak` warunkowo |
