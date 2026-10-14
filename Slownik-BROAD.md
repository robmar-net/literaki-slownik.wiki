# Słownik BROAD

**Cel:** jak najszersza lista słów poprawnych po polsku i dozwolonych w grze. Obejmuje formy dawne, rzadkie, gwarowe, potoczne i wulgarne, jeśli opisuje je SGJP.

**Stan:** 3 479 018 słów (wydanie [LL-PL v30](https://github.com/robmar-net/literaki-slownik/releases/tag/llpl-v30), 2026-10-14) · **pobieranie:** [LL-PL-BROAD.txt.gz](https://github.com/robmar-net/literaki-slownik/releases/download/llpl-v30/LL-PL-BROAD.txt.gz), sha256 rozpakowanego pliku `4f1aace9…b01271`

## Co wchodzi
- Wszystkie formy odmiany z SGJP, np. `kot`, `kotu`, `kotami`.
- Uzupełnienie, którego brakuje w eksporcie SGJP: `się`, `siebie`, `sobie`, `sobą`.
- Formy łączone według zasad gry (ZDS §5), np. `doń`, `nań` (przyimek + `ń`), `dajże`, `trzebaż`, `bodajem`, `niedroższy`, `nienajdrożej` (`nie-` w każdym stopniu, tylko tam, gdzie pisze się łącznie). [Reguły](https://github.com/robmar-net/literaki-slownik/blob/main/docs/generator/konstrukcje.md)
- Warunkowo, z możliwością wycofania:
  - formy przyimkowe przymiotników (`polsku` z „po polsku”);
  - człony stałych wyrażeń (`wznak` z „na wznak”).

## Co odpada i dlaczego

| filtr | przykłady | podstawa |
|---|---|---|
| wielka litera: imiona, nazwy miejsc, nazwy własne | `Ewa`, `Kraków`, `Europa` | zasady gry |
| nazwy mieszkańców (od 2026 wielką literą) | `warszawianin`, `krakowianka` | RJP 2026 + zasady gry |
| skróty i skrótowce | `nr`, `dr`, `km`, `pkt`, `sms`, `bmw`, `abc` | zasady gry |
| marki zapisane w SGJP małą literą (zamknięta lista) | `toyota`, `ford`, `facebook` | ZDS §1 |
| nazwy sklepów, domen, formatów i inne przykłady z ZDS | `desa`, `com`, `doc`, `spodeń` | ZDS §1, §5 |
| słowa z łącznikiem lub apostrofem | `sms-a`, `polsko-` | zasady gry |
| `nie` z zaimkiem albo słowem nieodmiennym (piszemy osobno) | `nieta`, `niemój`, `niesuper` | zasady pisowni, [#5](https://github.com/robmar-net/literaki-slownik/issues/5) |
| cząstki niesamodzielne | `-śmy`, `owocowo-`, `mogł` (z „mogłem”) | to nie są osobne słowa |
| formy oznaczone w SGJP jako niepoprawne | `branzlowali` | SGJP |
| litery spoza 32 płytek | `aerobox`, `vw` | zestaw płytek |
| długość poza 2–15 | `a`, bardzo długie formy | plansza 15×15 |

**Zostają zwykłe słowa podobne do skrótów** (`dom`, `ul`, `sen`, `gen`, `kat`) i zwykłe słowa o zapisie nazwy własnej (`sielanka`, `francuz` jako klucz, `brytania` jako stop metali).

Zostają hasła, w których marka dzieli zapis ze zwykłym słowem: `polonez` (taniec), `syrena`, `tesla` (jednostka).

## Szczegóły
- Decyzje: [runda 1](https://github.com/robmar-net/literaki-slownik/blob/main/.maister/tasks/development/2026-10-04-generator-broad-standard/analysis/evidence/owner-decisions-round1-decision.md) · [runda 2](https://github.com/robmar-net/literaki-slownik/blob/main/.maister/tasks/development/2026-10-04-generator-broad-standard/analysis/evidence/owner-decisions-round2-decision.md) · [runda 3](https://github.com/robmar-net/literaki-slownik/blob/main/.maister/tasks/development/2026-10-04-generator-broad-standard/analysis/evidence/agent-decisions-round3-decision.md) · [runda 4](https://github.com/robmar-net/literaki-slownik/blob/main/.maister/tasks/development/2026-10-04-generator-broad-standard/analysis/evidence/round4-sjp-benchmark-fixes-decision.md) · [rundy 5–6 (ZDS, marki)](https://github.com/robmar-net/literaki-slownik/blob/main/.maister/tasks/development/2026-10-04-generator-broad-standard/analysis/evidence/zds-game-rules-decision.md)
- Reguły w kodzie: [`policy.py`](https://github.com/robmar-net/literaki-slownik/blob/main/literaki_slownik/policy.py)
