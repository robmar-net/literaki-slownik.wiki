# Słownik POP0

**Cel:** tylko bardzo popularne słowa. Najczęstsza część [POP](Slownik-POP).

**Stan:** 388 763 słowa (13 896 leksemów), wydanie [pop-v3](https://github.com/robmar-net/literaki-slownik/releases/tag/pop-v3) (2026-10-14) · **pobieranie:** [POP0.txt.gz](https://github.com/robmar-net/literaki-slownik/releases/download/pop-v3/POP0.txt.gz), sha256 rozpakowanego pliku `b6f3a5f4…740b`. Starsze wydania: [Historia zmian](Historia-zmian).

**Do czego:** dawniej słabsze boty. Od 2026-10-22 grają na [POP00](Slownik-POP00); Boty grają na POP0 (w wersji pop-v2) już tylko przy starszych stołach STANDARD i BROAD, z wydania v29. POP0 z pop-v3 nie jest słownikiem żadnego bota.

**Jak powstaje:** ta sama metoda co POP, wyższy stały próg punktacji (≥ 0,57370099); pokrywa 94,6% słów w tekstach KWJP. POP0 ⊂ POP ⊂ STANDARD. Próg jest **tymczasowy** (granica wydania pop-v2); docelowy ustali [#6](https://github.com/robmar-net/literaki-slownik/issues/6). [ADR-008](https://github.com/robmar-net/literaki-slownik/blob/pop-v3/docs/adr/ADR-008-pop-v3-staly-prog.md)

| przykład | w POP0 |
|---|---|
| `kot`, `pies`, `ryba`, `zamek`, `fajny`, `spoko` | tak |
| `mem`, `niebyt`, `kardamon` (są w POP) | nie |

Jak słownik zmienia siłę botów: [Boty na mniejszych słownikach](Boty-na-mniejszych-slownikach).

**Mniejszy wariant:** [POP00](Slownik-POP00) — te same leksemy, 259 779 form z ochroną zwykłej odmiany. [Wydanie pop00-v1](https://github.com/robmar-net/literaki-slownik/releases/tag/pop00-v1).
