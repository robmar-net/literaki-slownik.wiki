# Słownik TEMATY

**Stan: wydanie `tematy-v2`** (2026-10-29): 10 tematów, 13 597 słów, 125 072 formy. [Pobieranie](https://github.com/robmar-net/literaki-slownik/releases/tag/tematy-v2): lista każdego tematu (`GRZYBY.txt.gz` itd.) i pełne pakiety.

**Cel:** słowa z jednej dziedziny, np. o morzu. **Do czego:** dla botów i, kiedyś, gry na temat. Trzy tematy są już w grze jako słowniki botów: morze (Gniewko, od 2026-10-30), muzyka (Janek) i kuchnia (Jagienka, obie od 2026-11-02) — bot najpierw szuka słowa ze swojego tematu. Pozostałych tematów ani stołu tematycznego w grze jeszcze nie ma.

**Co wchodzi:** tylko formy, które są w [STANDARD](Slownik-STANDARD). Słowo trafia do tematu z jednej z warstw:

| warstwa | źródło |
|---|---|
| T1 | etykiety dziedzin w [SGJP](https://sgjp.pl/) |
| T2 | [Słowosieć](https://plwordnet.pwr.wroc.pl/) 4.5: słowa podrzędne wobec pojęć wyjściowych tematu |
| T3 | [IATE](https://iate.europa.eu/) 2019, unijna baza terminów; tylko „morze” |
| D | ręczne dodatki: „morze” (6, np. `sztorm`), „grzyby” (9, np. `grzybobranie`), „pogoda” (7, np. `susza`), „sport” (14, np. `boisko`) |

**Wydanie `tematy-v2` (2026-10-29). Wersje v2 i v3 poprawiają 7 tematów: dodatki, usunięte słowa spoza tematu, „medycyna” bez IATE:**

| temat | wersja | wpisy | formy | ∩ [POP](Slownik-POP) | ∩ [POP00](Slownik-POP00) | test słów | pobierz |
|---|---|---:|---:|---:|---:|---:|---|
| grzyby | v2 | 211 | 1 848 | 42,2% | 6,6% | 30/34 | [GRZYBY.txt.gz](https://github.com/robmar-net/literaki-slownik/releases/download/tematy-v2/GRZYBY.txt.gz) |
| pogoda | v2 | 239 | 2 191 | 60,7% | 21,8% | 30/36 | [POGODA.txt.gz](https://github.com/robmar-net/literaki-slownik/releases/download/tematy-v2/POGODA.txt.gz) |
| matematyka | v3 | 467 | 4 248 | 61,0% | 28,1% | 28/35 | [MATEMATYKA.txt.gz](https://github.com/robmar-net/literaki-slownik/releases/download/tematy-v2/MATEMATYKA.txt.gz) |
| muzyka | v2 | 1 060 | 9 158 | 58,7% | 16,8% | 28/37 | [MUZYKA.txt.gz](https://github.com/robmar-net/literaki-slownik/releases/download/tematy-v2/MUZYKA.txt.gz) |
| sport | v2 | 808 | 8 021 | 72,5% | 22,5% | 34/36 | [SPORT.txt.gz](https://github.com/robmar-net/literaki-slownik/releases/download/tematy-v2/SPORT.txt.gz) |
| kuchnia | v2 | 1 815 | 16 064 | 63,9% | 14,4% | 31/37 | [KUCHNIA.txt.gz](https://github.com/robmar-net/literaki-slownik/releases/download/tematy-v2/KUCHNIA.txt.gz) |
| rośliny | v1 | 2 371 | 22 244 | 41,2% | 8,6% | 38/38 | [ROSLINY.txt.gz](https://github.com/robmar-net/literaki-slownik/releases/download/tematy-v2/ROSLINY.txt.gz) |
| zwierzęta | v1 | 2 765 | 23 880 | 44,0% | 7,8% | 37/37 | [ZWIERZETA.txt.gz](https://github.com/robmar-net/literaki-slownik/releases/download/tematy-v2/ZWIERZETA.txt.gz) |
| medycyna | v3 | 2 891 | 26 383 | 55,0% | 15,8% | 31/39 | [MEDYCYNA.txt.gz](https://github.com/robmar-net/literaki-slownik/releases/download/tematy-v2/MEDYCYNA.txt.gz) |
| morze | v2 | 970 | 11 035 | 44,5% | 11,6% | 37/37 | [MORZE.txt.gz](https://github.com/robmar-net/literaki-slownik/releases/download/tematy-v2/MORZE.txt.gz) |

- **wpisy:** słowa (leksemy); **∩ POP, ∩ POP00:** jaka część wpisów jest też w tym słowniku.
- **test słów:** ile oczywistych słów tematu ma lista, np. `borowik` (grzyby), `mżawka` (pogoda), `ułamek` (matematyka), `gorączka` (medycyna).
- **Jak sprawdzamy:** każda budowa dwa razy, z tym samym wynikiem. Trafność warstw ocenia próbka słów; w pierwszej fali oceny dał agent AI (decyzja właściciela). Potem właściciel decyduje: dalej, poprawić albo przerwać. Ręczne dodatki pochodzą z listy słów oczywistych, więc w „grzyby”, „pogoda” i „sport” test słów pokazuje też te dodatki.

Szczegóły: [ADR-012](https://github.com/robmar-net/literaki-slownik/blob/main/docs/adr/ADR-012-tematy-fala-1.md) · [#11](https://github.com/robmar-net/literaki-slownik/issues/11) („morze”) · [#12](https://github.com/robmar-net/literaki-slownik/issues/12) (pierwsza fala) · [ADR-013](https://github.com/robmar-net/literaki-slownik/blob/main/docs/adr/ADR-013-tematy-v2-fali-1.md) · [#13](https://github.com/robmar-net/literaki-slownik/issues/13) (wersje v2) · [#14](https://github.com/robmar-net/literaki-slownik/issues/14) (przed wydaniem)
