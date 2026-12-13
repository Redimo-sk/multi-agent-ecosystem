# Kontrolný zoznam nezávislého posúdenia

Šablóna: použi ju, keď zmenu posudzuje druhý model z inej rodiny, než je model autora.

## Pravidlo

Autor nikdy neposudzuje vlastnú prácu. Verejnú alebo rizikovú prácu vytvorenú AI posúdi model z inej rodiny; potrebné rozhodnutie urobí človek. Posudzovateľ vidí zadanie úlohy, zmenu a dôkaz. Zmenu neupravuje. Len vydá verdikt.

## Kontroly

| Oblasť | Otázka | Výsledok (OK / Nález) |
|---|---|---|
| Správnosť | Robí zmena to, čo hovorí cieľ, a nič iné? | |
| Správnosť | Rešpektuje zoznam „čo sa nesmie meniť“? | |
| Hraničné prípady | Čo sa stane pri prázdnom, veľmi veľkom alebo chybnom vstupe? | |
| Hraničné prípady | Čo sa stane pri časových pásmach, dátumoch, duplicitách alebo zlyhanom volaní? | |
| Bezpečnosť | Môže niekto zmenu zneužiť alebo sa dostať k dátam, ku ktorým nemá mať prístup? | |
| Osobné údaje | Posiela, ukladá alebo zapisuje zmena osobné údaje bez potreby? | |
| Tajomstvá | Sú v kóde, logoch alebo texte heslá, kľúče či tokeny? Tajomstvá patria len do správcu tajomstiev. | |
| Testy | Existujú testy na nové správanie aj na hraničné prípady? | |
| Dôkaz | Je dôkaz priložený a zodpovedá tvrdeniu? | |
| Vrátenie | Dá sa zmena vrátiť? Je cesta späť zapísaná? | |

## Zoznam

- [ ] Zadanie úlohy je prečítané ako prvé.
- [ ] Posudzovateľ nie je autorom tejto zmeny.
- [ ] Každý riadok tabuľky je skontrolovaný.
- [ ] Každý nález uvádza súbor, riadok alebo krok.
- [ ] Verdikt je zapísaný nižšie.

## Verdikt

**PASS**: žiadne otvorené nálezy. Zmena môže ísť k miestu, kde rozhoduje človek.

**RETURN**: aspoň jeden nález. Zmena sa vracia autorovi.

| # | Nález | Kde | Závažnosť (nízka / stredná / vysoká) | Čo by to opravilo |
|---|---|---|---|---|
| 1 | | | | |

Verdikt: PASS / RETURN
Posudzovateľ:
Dátum:
