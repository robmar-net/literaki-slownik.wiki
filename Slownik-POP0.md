# Słownik POP0

**Cel:** tylko bardzo popularne słowa. Najczęstsza część [POP](Slownik-POP).

**Stan:** 380 489 słów (13 181 leksemów), wydanie [pop-v1](https://github.com/robmar-net/literaki-slownik/releases/tag/pop-v1) · **pobieranie:** [POP0.txt.gz](https://github.com/robmar-net/literaki-slownik/releases/download/pop-v1/POP0.txt.gz), sha256 rozpakowanego pliku `6fde7b6a…d966`

**Do czego:** słabsze boty. Znają mniej słów, więc grają gorzej w naturalny sposób.

**Jak powstaje:** ta sama metoda co POP, granica ok. 20 000 leksemów w rankingu; pokrywa 92,9% słów w tekstach KWJP. POP0 ⊂ POP ⊂ STANDARD.

| przykład | w POP0 |
|---|---|
| `kot`, `ryba`, `zamek`, `fajny`, `spoko` | tak |
| `mem`, `niebyt`, `kardamon` (są w POP) | nie |
