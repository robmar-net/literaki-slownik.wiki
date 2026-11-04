# Słownik POP00

**Stan:** 259 779 form, 13 896 leksemów, [wydanie pop00-v1](https://github.com/robmar-net/literaki-slownik/releases/tag/pop00-v1) (2026-10-21).

**Pobieranie:** [POP00.txt.gz](https://github.com/robmar-net/literaki-slownik/releases/download/pop00-v1/POP00.txt.gz). SHA256 rozpakowanego pliku: `332739e8…6ad7`. Pakiet, raporty, przegląd i pełne sumy są na stronie wydania.

**Cel:** znajome słowa i naturalne odmiany dla gracza bez treningu słownikowego.

**Do czego:** słownik Janka, Gniewka i Jagienki w grze (od 2026-10-22) oraz Brynhildr (od 2026-10-23). Gniewko, Janek i Jagienka najpierw szukają w nim słów ze swojego [tematu](Slownik-TEMATY): morza, muzyki i kuchni. Przy stole SJP biorą z niego tylko słowa, które zna też SJP (POP00/SJP).

**Jak powstaje:** leksemy [POP0](Slownik-POP0), z wyborem form według polityki `pop00-v1`. O 128 984 formy mniej niż POP0 (33,18%); każdy jego leksem zachowuje formę. POP00 ⊆ POP0 ⊆ STANDARD.

| reguła | przykłady |
|---|---|
| zwykła odmiana zostaje także bez wiersza w korpusie | `kotach`, `czytajcie`, `zrobiłem`, `bym` |
| nijaka pierwsza/druga osoba odpada jako analiza | `remontowałoś`, `przeczytałobym` |
| wybrane grupy wymagają co najmniej 0,1 wystąpienia na milion w KWJP | `czytany` zostaje, `czytanymi` odpada |
| inna zachowana analiza może uratować napis | `niezadowoleniom` zostaje jako rzeczownik |

**Ograniczenia:** pierwszy próg, bez badania znajomości graczy. Odpadają też poprawne, rzadkie odmiany, np. `najmilszemu`. Brak wiersza KWJP nie jest częstością zero. Przegląd 891 próbek sprawdza zgodność z regułami, nie wiedzę ludzi.

[Pełne kryteria: ADR-009](https://github.com/robmar-net/literaki-slownik/blob/pop00-v1/docs/adr/ADR-009-pop00-v1.md) · [Zadanie #10](https://github.com/robmar-net/literaki-slownik/issues/10)
