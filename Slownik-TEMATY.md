# Słownik TEMATY

**Stan: W przygotowaniu**, jeszcze niewydany. Decyzje właściciela dla tematów czekają.

**Cel:** słowa z jednej dziedziny, np. o morzu. **Do czego:** np. dla botów albo gry na temat. Włączenie do gry wymaga osobnej pracy.

**Co wchodzi:** tylko formy, które są w [STANDARD](Slownik-STANDARD). Słowo trafia do tematu z jednej z warstw:

| warstwa | źródło |
|---|---|
| T1 | etykiety dziedzin w [SGJP](https://sgjp.pl/) |
| T2 | [Słowosieć](https://plwordnet.pwr.wroc.pl/) 4.5: słowa podrzędne wobec pojęć wyjściowych tematu |
| T3 | [IATE](https://iate.europa.eu/) 2019, unijna baza terminów; tylko „morze” i „medycyna” |
| D | ręczne dodatki; na razie tylko „morze” (6 słów, np. `sztorm`) |

**Pierwsza fala (2026-10-29, metoda `tematy-v2`, stan BUILT, niewydana):**

| temat | wersja | wpisy | formy | ∩ [POP](Slownik-POP) | ∩ [POP00](Slownik-POP00) | test słów | stan |
|---|---|---:|---:|---:|---:|---:|---|
| grzyby | v1 | 207 | 1 812 | 40,1% | 5,3% | 21/34 | W przygotowaniu |
| pogoda | v1 | 232 | 2 105 | 59,5% | 19,8% | 23/36 | W przygotowaniu |
| matematyka | v1 | 475 | 4 320 | 61,3% | 28,0% | 28/35 | W przygotowaniu |
| muzyka | v1 | 1 063 | 9 188 | 58,8% | 16,9% | 28/37 | W przygotowaniu |
| sport | v1 | 794 | 7 811 | 72,0% | 21,2% | 20/36 | W przygotowaniu |
| kuchnia | v1 | 1 818 | 16 094 | 63,9% | 14,4% | 31/37 | W przygotowaniu |
| rośliny | v1 | 2 371 | 22 244 | 41,2% | 8,6% | 38/38 | W przygotowaniu |
| zwierzęta | v1 | 2 765 | 23 880 | 44,0% | 7,8% | 37/37 | W przygotowaniu |
| medycyna | v1 | 3 246 | 29 775 | 56,0% | 16,9% | 32/39 | W przygotowaniu |
| morze | v2 | 970 | 11 035 | 44,5% | 11,6% | 37/37 | W przygotowaniu |

- **wpisy:** słowa (leksemy); **∩ POP, ∩ POP00:** jaka część wpisów jest też w tym słowniku.
- **test słów:** ile oczywistych słów tematu ma lista, np. `borowik` (grzyby), `mżawka` (pogoda), `ułamek` (matematyka), `gorączka` (medycyna).
- **Jak sprawdzamy:** każda budowa dwa razy, z tym samym wynikiem. Trafność warstw ocenia próbka słów; w pierwszej fali oceny dał agent AI (decyzja właściciela). Potem właściciel decyduje: dalej, poprawić albo przerwać.

Szczegóły: [ADR-012](https://github.com/robmar-net/literaki-slownik/blob/main/docs/adr/ADR-012-tematy-fala-1.md) · [#11](https://github.com/robmar-net/literaki-slownik/issues/11) („morze”) · [#12](https://github.com/robmar-net/literaki-slownik/issues/12) (pierwsza fala)
