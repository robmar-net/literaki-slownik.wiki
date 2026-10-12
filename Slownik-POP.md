# Słownik POP

**Cel:** słowa częste w tekstach, bez rzadkich i dziwnych. Częstość to tylko przybliżenie tego, co ludzie znają; sprawdziliśmy ją na 420 próbkach.

**Stan:** 1 227 250 słów (53 002 leksemy), wydanie [pop-v2](https://github.com/robmar-net/literaki-slownik/releases/tag/pop-v2) · **pobieranie:** [POP.txt.gz](https://github.com/robmar-net/literaki-slownik/releases/download/pop-v2/POP.txt.gz), sha256 rozpakowanego pliku `d846b7f0…ebd7`. (Wydanie pop-v1 wycofane: brakowało w nim częstych słów, np. `pies`.)

**Do czego:**
- opcja stołu: gra bez nieznanych słów;
- słownik botów: bot układa tylko znane słowa.

## Jak powstaje
- podzbiór [STANDARD](Slownik-STANDARD) z wydania LL-PL v29;
- ranking: częstość w korpusach [KWJP](https://kwjp.pl/) i [NKJP](https://zil.ipipan.waw.pl/NKJPNGrams), średnia logarytmów z obu;
- znany leksem daje wszystkie swoje formy (`kot` → `kota`, `kotami`);
- granica: ok. 60 000 leksemów w rankingu; pokrywa 98,6% słów w tekstach KWJP;
- kontrola: 20 000 najczęstszych zwykłych słów z KWJP musi być w POP (5 000 w POP0).

| zasada | przykład | skutek |
|---|---|---|
| słowo częste w tekstach | `kardamon`, `rowerzystka`, `mem` | jest |
| słowo rzadkie | `przelatek`, `scypuł`, `melchizedek` | nie ma |
| homonim wchodzi tylko przez własne dane | `targan` nie wchodzi przez `targać` | nie ma |
| warianty jednego słowa liczą się razem | `pies` (dwa warianty w SGJP) | jest |
| nazwy własne nie biorą udziału w rankingu | `polski` liczony bez „Polska” | `polski` jest |

**Ograniczenia:** słowa potoczne bywają za nisko (korpusy to głównie teksty pisane). POP ⊆ STANDARD, nie ⊆ SJP.pl.

Szczegóły: [ADR-007](https://github.com/robmar-net/literaki-slownik/blob/main/docs/adr/ADR-007-metoda-pop-v1.md) · [ADR-006 (NKJP)](https://github.com/robmar-net/literaki-slownik/blob/main/docs/adr/ADR-006-nkjp-cc-by-bez-wersji.md) · [ticket #3](https://github.com/robmar-net/literaki-slownik/issues/3)

Jak słownik zmienia siłę botów: [Boty na mniejszych słownikach](Boty-na-mniejszych-slownikach).
