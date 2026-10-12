# Słownik POP0

**Cel:** tylko bardzo popularne słowa. Najczęstsza część [POP](Slownik-POP).

**Stan:** 388 509 słów (13 896 leksemów), wydanie [pop-v2](https://github.com/robmar-net/literaki-slownik/releases/tag/pop-v2) · **pobieranie:** [POP0.txt.gz](https://github.com/robmar-net/literaki-slownik/releases/download/pop-v2/POP0.txt.gz), sha256 rozpakowanego pliku `594a3bd6…276e`. (Wydanie pop-v1 wycofane.)

**Do czego:** słabsze boty. Znają mniej słów, więc grają gorzej w naturalny sposób.

**Jak powstaje:** ta sama metoda co POP, granica ok. 20 000 leksemów w rankingu; pokrywa 94,6% słów w tekstach KWJP. POP0 ⊂ POP ⊂ STANDARD.

| przykład | w POP0 |
|---|---|
| `kot`, `pies`, `ryba`, `zamek`, `fajny`, `spoko` | tak |
| `mem`, `niebyt`, `kardamon` (są w POP) | nie |

Jak słownik zmienia siłę botów: [Boty na mniejszych słownikach](Boty-na-mniejszych-slownikach).
