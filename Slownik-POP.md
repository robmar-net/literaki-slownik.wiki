# Słownik POP

**Cel:** słowa częste w tekstach, bez rzadkich i dziwnych. Częstość to tylko przybliżenie tego, co ludzie znają; sprawdziliśmy ją na 420 próbkach.

**Stan:** 1 219 614 słów (51 805 leksemów), wydanie [pop-v1](https://github.com/robmar-net/literaki-slownik/releases/tag/pop-v1) · **pobieranie:** [POP.txt.gz](https://github.com/robmar-net/literaki-slownik/releases/download/pop-v1/POP.txt.gz), sha256 rozpakowanego pliku `504725ab…0139`

**Do czego:**
- opcja stołu: gra bez nieznanych słów;
- słownik botów: bot układa tylko znane słowa.

## Jak powstaje
- podzbiór [STANDARD](Slownik-STANDARD) z wydania LL-PL v29;
- ranking: częstość w korpusach [KWJP](https://kwjp.pl/) i [NKJP](https://zil.ipipan.waw.pl/NKJPNGrams), średnia logarytmów z obu;
- znany leksem daje wszystkie swoje formy (`kot` → `kota`, `kotami`);
- granica: ok. 60 000 leksemów w rankingu; pokrywa 97,4% słów w tekstach KWJP.

| zasada | przykład | skutek |
|---|---|---|
| słowo częste w tekstach | `kardamon`, `rowerzystka`, `mem` | jest |
| słowo rzadkie | `przelatek`, `scypuł`, `melchizedek` | nie ma |
| homonim wchodzi tylko przez własne dane | `targan` nie wchodzi przez `targać` | nie ma |
| nazwy własne nie biorą udziału w rankingu | `polski` liczony bez „Polska” | `polski` jest |

**Ograniczenia:** słowa potoczne bywają za nisko (korpusy to głównie teksty pisane). POP ⊆ STANDARD, nie ⊆ SJP.pl.

Szczegóły: [ADR-007](https://github.com/robmar-net/literaki-slownik/blob/main/docs/adr/ADR-007-metoda-pop-v1.md) · [ADR-006 (NKJP)](https://github.com/robmar-net/literaki-slownik/blob/main/docs/adr/ADR-006-nkjp-cc-by-bez-wersji.md) · [ticket #3](https://github.com/robmar-net/literaki-slownik/issues/3)
