# Boty na mniejszych słownikach

**Wniosek:** bot, który zna tylko [POP](Slownik-POP), traci ok. 40 pkt na partię. Na [POP0](Slownik-POP0) traci ok. 130 pkt i prawie zawsze przegrywa. Bot na [STANDARD](Slownik-STANDARD) przeciw [BROAD](Slownik-BROAD) traci tylko ok. 14 pkt.

**Jak mierzyliśmy:**
- bot gra sam ze sobą: jedna strona zna mniejszy słownik, druga większy;
- słowa sprawdza większy słownik (słownik stołu);
- 600 partii na pomiar, te same rozdania z zamianą miejsc;
- mniejszy słownik zawsze zawiera się w większym, więc żaden ruch nie został odrzucony;
- wydania: pop-v2 i LL-PL v29; pomiar z 12 października 2026.

> Wiersze z Brynhildr opisują jej wersję sprzed 23 października 2026. Od tego dnia gra na [POP00](Slownik-POP00) i inaczej szuka ruchów, więc te liczby jej już nie dotyczą.

| bot | mniejszy słownik | większy słownik | strata pkt na partię (95% przedział) | wygrane |
|---|---|---|---|---|
| Grażyna | POP | STANDARD | −41 (−48 do −34) | 35% |
| Żubr | POP | STANDARD | −44 (−50 do −37) | 30% |
| Brynhildr | POP | STANDARD | −35 (−40 do −30) | 34% |
| Grażyna | POP0 | STANDARD | −134 (−141 do −128) | 6% |
| Żubr | POP0 | STANDARD | −143 (−149 do −137) | 3,5% |
| Brynhildr | POP0 | STANDARD | −122 (−128 do −117) | 5% |
| Grażyna | STANDARD | BROAD | −12 (−19 do −5) | 42% |
| Żubr | STANDARD | BROAD | −16 (−21 do −10) | 41% |

„Wygrane” to odsetek partii wygranych przez stronę z mniejszym słownikiem; remis to 50%.

**Co z tego wynika:**
- POP osłabia bota mniej więcej tak samo, niezależnie od jego poziomu;
- POP0 to dużo słabszy przeciwnik, bo ma ok. jednej trzeciej form POP;
- dawne formy z BROAD dają mało: ok. trzy razy mniej niż różnica między POP a STANDARD.

**Ograniczenia:** bot przeciw botowi, nie przeciw człowiekowi. Liczby dotyczą tych wydań słowników. Obecne wydania (LL-PL v30, pop-v3) różnią się od nich o mniej niż 0,3% słów; pomiaru nie powtarzaliśmy.
