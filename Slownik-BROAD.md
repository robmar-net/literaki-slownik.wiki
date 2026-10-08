# Słownik BROAD

**Cel:** jak najszersza lista słów poprawnych po polsku i dozwolonych w grze. Obejmuje formy dawne, rzadkie, gwarowe, potoczne i wulgarne, jeśli opisuje je SGJP.

**Stan:** 3 469 938 słów (wersja robocza v25) · **pobieranie:** jeszcze niewydany

## Co wchodzi
- Wszystkie formy odmiany z SGJP, np. `kot`, `kotu`, `kotami`.
- Uzupełnienie, którego brakuje w eksporcie SGJP: `się`, `siebie`, `sobie`, `sobą`.
- Formy łączone według zatwierdzonych reguł, np. `doń`, `nań` (przyimek + `ń`), `dajże` (rozkaźnik + `-że`), `byłbym`. [Reguły](https://github.com/robmar-net/literaki-slownik/blob/main/docs/generator/konstrukcje.md)
- Warunkowo, z możliwością wycofania:
  - formy przyimkowe przymiotników (`polsku` z „po polsku”);
  - człony stałych wyrażeń (`wznak` z „na wznak”).

## Co odpada i dlaczego

| filtr | przykłady | podstawa |
|---|---|---|
| wielka litera: imiona, nazwy miejsc, nazwy własne | `Ewa`, `Kraków`, `Europa` | zasady gry |
| nazwy mieszkańców (od 2026 wielką literą) | `warszawianin`, `krakowianka` | RJP 2026 + zasady gry |
| skróty i skrótowce | `nr`, `dr`, `km`, `pkt`, `sms`, `bmw`, `bhp` | zasady gry |
| słowa z łącznikiem lub apostrofem | `sms-a`, `polsko-` | zasady gry |
| cząstki niesamodzielne | `-śmy`, `owocowo-`, `mogł` (z „mogłem”) | to nie są osobne słowa |
| formy oznaczone w SGJP jako niepoprawne | `branzlowali` | SGJP |
| litery spoza 32 płytek | `aerobox`, `vw` | zestaw płytek |
| długość poza 2–15 | `a`, bardzo długie formy | plansza 15×15 |

**Zostają zwykłe słowa podobne do skrótów** (`dom`, `ul`, `sen`, `gen`, `kat`) oraz zwykłe słowa pisane małą literą, choć mają też znaczenie nazwy własnej (`warszawa` jako samochód, `ford`, `sielanka`).

## Szczegóły
- Decyzje: [runda 1](https://github.com/robmar-net/literaki-slownik/blob/main/.maister/tasks/development/2026-10-04-generator-broad-standard/analysis/evidence/owner-decisions-round1-decision.md) · [runda 2](https://github.com/robmar-net/literaki-slownik/blob/main/.maister/tasks/development/2026-10-04-generator-broad-standard/analysis/evidence/owner-decisions-round2-decision.md) · [runda 3](https://github.com/robmar-net/literaki-slownik/blob/main/.maister/tasks/development/2026-10-04-generator-broad-standard/analysis/evidence/agent-decisions-round3-decision.md) · [runda 4](https://github.com/robmar-net/literaki-slownik/blob/main/.maister/tasks/development/2026-10-04-generator-broad-standard/analysis/evidence/round4-sjp-benchmark-fixes-decision.md)
- Reguły w kodzie: [`policy.py`](https://github.com/robmar-net/literaki-slownik/blob/main/literaki_slownik/policy.py)
