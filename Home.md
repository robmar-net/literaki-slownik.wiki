# Literaki — niezależne polskie słowniki

Budujemy własne, otwarte listy słów do gry w Literaki (Literaki Lounge). Każde słowo na liście ma udokumentowane pochodzenie i powód, dla którego jest dopuszczone albo odrzucone.

**Linki:** [zagraj na literakilounge.com](https://literakilounge.com) · [wiki gry](https://github.com/robmar-net/literaki/wiki) · [jak budujemy grę z pomocą AI](https://github.com/robmar-net/literaki/wiki/How-we-build) (po angielsku)

**Dlaczego?** Od 30 października 2026 gra domyślnie korzysta z naszej listy [STANDARD](Slownik-STANDARD); przy zakładaniu stołu można wybrać też [BROAD](Slownik-BROAD) albo listę SJP.pl, a gra pamięta ostatni wybór. Chcemy mieć listy, które:
- opierają się na naukowym opisie języka, a nie na zgłoszeniach użytkowników;
- dają się odtworzyć: ten sam kod i te same źródła zawsze dają ten sam wynik;
- dla każdego słowa mówią, *dlaczego* jest albo go nie ma (`explain`).

## Źródła

| źródło | do czego |
|---|---|
| [SGJP](https://sgjp.pl/) — Słownik gramatyczny języka polskiego, eksport 2026-10-18 | wszystkie słowa i ich formy odmiany |
| [KWJP](https://kwjp.pl/) — Korpus Współczesnego Języka Polskiego | jak często słowa naprawdę występują w tekstach |
| [Zasady pisowni RJP](https://rjp.pan.pl/), wersja obowiązująca od 2026 | pisownia, np. wielka litera w nazwach mieszkańców |
| [Zasady Literaków na Kurniku](https://www.kurnik.pl/literaki/zasady.phtml) i [ZDS](https://sjp.pl/sl/dp.phtml) (§1, §4, §5) | co jest słowem w grze |
| [Słowosieć](https://plwordnet.pwr.wroc.pl/) 4.5 | słowa z jednej dziedziny dla [TEMATY](Slownik-TEMATY) |
| [IATE](https://iate.europa.eu/), eksport 2019 | terminy dziedziny dla [TEMATY](Slownik-TEMATY) |
| małe [uzupełnienie](https://github.com/robmar-net/literaki-slownik/blob/main/config/generator/sgjp-supplement.tab) | `się`, `siebie`, `sobie`, `sobą` (brak w eksporcie SGJP) |

SJP.pl **nie jest** źródłem słów. Służy tylko do porównania: [[Porównanie z SJP.pl|Porownanie-z-SJP.pl]].

## Słowniki

| słownik | w skrócie | słowa* | pobieranie |
|---|---|---:|---|
| [BROAD](Slownik-BROAD) | wszystko, co poprawne i dozwolone w grze, także formy dawne i rzadkie | 3 479 039 | [LL-PL-BROAD.txt.gz](https://github.com/robmar-net/literaki-slownik/releases/download/llpl-v31/LL-PL-BROAD.txt.gz) |
| [STANDARD](Slownik-STANDARD) | BROAD bez form dawnych, zgodny z pisownią 2026 | 3 092 261 | [LL-PL-STANDARD.txt.gz](https://github.com/robmar-net/literaki-slownik/releases/download/llpl-v31/LL-PL-STANDARD.txt.gz) |
| [POP](Slownik-POP) | słowa częste w tekstach; dla gry bez nieznanych słów i dla botów | 1 229 303 | [POP.txt.gz](https://github.com/robmar-net/literaki-slownik/releases/download/pop-v3/POP.txt.gz) |
| [POP0](Slownik-POP0) | tylko bardzo popularne słowa; dawniej dla słabszych botów | 388 763 | [POP0.txt.gz](https://github.com/robmar-net/literaki-slownik/releases/download/pop-v3/POP0.txt.gz) |
| [POP00](Slownik-POP00) | leksemy POP0 z wyborem form, z ochroną zwykłej odmiany; dla słabszych botów | 259 779 | [POP00.txt.gz](https://github.com/robmar-net/literaki-slownik/releases/download/pop00-v1/POP00.txt.gz) |
| [TEMATY](Slownik-TEMATY) | słowa z jednej dziedziny: 10 tematów, np. „morze”, „kuchnia”, „medycyna”; podzbiór STANDARD | 125 072 | [tematy-v2](https://github.com/robmar-net/literaki-slownik/releases/tag/tematy-v2) |

\* Wydanie [LL-PL v31](https://github.com/robmar-net/literaki-slownik/releases/tag/llpl-v31) (2026-11-09), polityka `approved-conditions-v30`. Gra korzysta jeszcze z [LL-PL v30](https://github.com/robmar-net/literaki-slownik/releases/tag/llpl-v30), która ma o 21 form mniej. Format: UTF-8, jedno słowo w wierszu. Sumy SHA256 i pełny pakiet z raportami są na stronie wydania. POP i POP0: wydanie [pop-v3](https://github.com/robmar-net/literaki-slownik/releases/tag/pop-v3). Zmiany: [Historia zmian](Historia-zmian). Zgłoszenia graczy: [Zgłoszone braki](Zgloszone-braki). Wszystkie reguły: [Reguły](Reguly).

POP00: wydanie [pop00-v1](https://github.com/robmar-net/literaki-slownik/releases/tag/pop00-v1) (2026-10-21), polityka `pop00-v1`. To słownik znajomości; częstość i przegląd techniczny nie zastępują badania graczy.

TEMATY: wydanie [tematy-v2](https://github.com/robmar-net/literaki-slownik/releases/tag/tematy-v2) (2026-10-29), metoda `tematy-v2`; jedna lista na temat, liczba to suma form 10 tematów.

Planowane dalej: słowa poświadczone w korpusie (ATTESTED). Będzie podzbiorem BROAD albo STANDARD.

## Jak to działa

1. **Źródło:** każda forma z SGJP jest osobną analizą, np. `zamek` (budowla) i `zamek` (w drzwiach) to dwie analizy.
2. **Ocena:** każdą analizę sprawdzamy w czterech warstwach: język, zasady gry, litery na płytkach i zakres wydania.
3. **Lista:** słowo trafia na listę, jeśli przynajmniej jedna jego analiza przejdzie wszystkie warstwy.

Strony: [[Słownik BROAD|Slownik-BROAD]] · [[Słownik STANDARD|Slownik-STANDARD]] · [[Porównanie z SJP.pl|Porownanie-z-SJP.pl]] · [[Historia zmian|Historia-zmian]]

Kod: [robmar-net/literaki-slownik](https://github.com/robmar-net/literaki-slownik) (BSD-2-Clause), dokumentacja CC BY 4.0.
