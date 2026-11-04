# Słownik POP

**Cel:** słowa częste w tekstach, bez rzadkich i dziwnych. Częstość to tylko przybliżenie tego, co ludzie znają; sprawdziliśmy ją na 420 próbkach.

**Stan:** 1 229 303 słowa (53 033 leksemy), wydanie [pop-v3](https://github.com/robmar-net/literaki-slownik/releases/tag/pop-v3) (2026-10-14) · **pobieranie:** [POP.txt.gz](https://github.com/robmar-net/literaki-slownik/releases/download/pop-v3/POP.txt.gz), sha256 rozpakowanego pliku `30882815…05d6`. Starsze wydania: [Historia zmian](Historia-zmian).

**Do czego:**
- opcja stołu: gra bez nieznanych słów;
- słownik botów: Bà Triệu, Thalia i Grażyna układają tylko znane słowa, a Janek sięga po POP, gdy szuka siódemki. Przy stole SJP tylko te, które zna też SJP (POP/SJP). Brynhildr od 2026-10-23 gra na [POP00](Slownik-POP00).

## Jak powstaje
- podzbiór [STANDARD](Slownik-STANDARD) z wydania LL-PL v30;
- ranking: częstość w korpusach [KWJP](https://kwjp.pl/) i [NKJP](https://zil.ipipan.waw.pl/NKJPNGrams), średnia logarytmów z obu;
- znany leksem daje wszystkie swoje formy (`kot` → `kota`, `kotami`);
- granica: stały próg punktacji częstości (≥ −1,042878629), a nie limit leksemów; nowe słowa w STANDARD nie wypychają już innych; pokrywa 98,6% słów w tekstach KWJP;
- próg jest **tymczasowy**: to granica wydania pop-v2; docelową ustali [#6](https://github.com/robmar-net/literaki-slownik/issues/6);
- kontrola: 20 000 najczęstszych zwykłych słów z KWJP musi być w POP (5 000 w POP0).

| zasada | przykład | skutek |
|---|---|---|
| słowo częste w tekstach | `kardamon`, `rowerzystka`, `mem` | jest |
| słowo rzadkie | `przelatek`, `scypuł`, `melchizedek` | nie ma |
| homonim wchodzi tylko przez własne dane | `targan` nie wchodzi przez `targać` | nie ma |
| warianty jednego słowa liczą się razem | `pies` (dwa warianty w SGJP) | jest |
| nazwy własne nie biorą udziału w rankingu | `polski` liczony bez „Polska” | `polski` jest |

**Ograniczenia:** słowa potoczne bywają za nisko (korpusy to głównie teksty pisane). POP ⊆ STANDARD, nie ⊆ SJP.pl.

Szczegóły: [ADR-008 (stały próg)](https://github.com/robmar-net/literaki-slownik/blob/pop-v3/docs/adr/ADR-008-pop-v3-staly-prog.md) · [ADR-007](https://github.com/robmar-net/literaki-slownik/blob/main/docs/adr/ADR-007-metoda-pop-v1.md) · [ADR-006 (NKJP)](https://github.com/robmar-net/literaki-slownik/blob/main/docs/adr/ADR-006-nkjp-cc-by-bez-wersji.md) · [ticket #3](https://github.com/robmar-net/literaki-slownik/issues/3)

Jak słownik zmienia siłę botów: [Boty na mniejszych słownikach](Boty-na-mniejszych-slownikach).
