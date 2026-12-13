# Ukážkový priebeh: jedna úloha od požiadavky po vydanie

Vymyslený príklad: projekt, ľudia aj údaje sú vymyslené.

Malá dielňa chce online rezerváciu termínov. Úloha: poslať zákazníkovi pripomienku deň pred termínom.

## Kroky

| Kedy | Rola | Čo sa stane |
|---|---|---|
| Deň 1 | Majiteľ | Zadá požiadavku na pripomienku. Napíše cieľ jednou vetou. |
| Deň 1 | Manažérsky agent projektu | Zmení požiadavku na zadanie úlohy: cieľ, „čo sa nesmie meniť“ (rezervačný formulár), hotovo znamená, dôkaz, termín. |
| Deň 1 | Majiteľ | Rozhodne o kanáli na rozhodovacej karte: najprv e-mail. |
| Deň 1 | Výkonný agent | Vytvorí úlohu na odosielanie pripomienok a napíše testy. |
| Deň 2 | Posudzovací agent, model z inej rodiny | Posúdi zmenu. Verdikt: RETURN. |
| Deň 2 | Výkonný agent | Opraví nález a pridá test. |
| Deň 2 | Posudzovací agent | Posúdi znova. Verdikt: PASS. |
| Deň 2 | Majiteľ | Skontroluje dôkaz a schváli vydanie. |
| Deň 2 | Manažérsky agent projektu | Zapíše dôkaz a označí úlohu ako čakajúcu na overenie v prevádzke. |

## Nález

Posudzovací agent zistil, že úloha počíta „deň pred“ v časovom pásme servera. Dielňa pracuje v miestnom časovom pásme. V deň zmeny času dostane zákazník s ranným termínom pripomienku v zlú hodinu alebo v zlý deň.

**Oprava:** pri každom termíne uložiť časové pásmo dielne. Čas pripomienky počítať v tomto pásme. **Nový test:** termín v deň zmeny času.

## Brány pred vydaním

- [ ] Ochrana osobných údajov: záznam o pripomienkach neobsahuje celú e-mailovú adresu, len číslo rezervácie.
- [ ] Tajomstvá sú chránené: kľúč k poštovej službe je odkaz, nie text v kóde.
- [ ] Nezávislé posúdenie modelom inej rodiny: PASS v druhom kole.
- [ ] Cesta späť je zapísaná: vypnúť úlohu na odosielanie pripomienok.

## Záznam dôkazu

| Čo | Dôkaz | Kto overil | Kedy | Ďalší krok |
|---|---|---|---|---|
| Pripomienka odíde deň pred termínom | Záznam z testu, bežný dátum | Posudzovací agent | Deň 2 | Žiadny |
| Prípad zmeny času | Záznam z testu, nový test | Posudzovací agent | Deň 2 | Žiadny |
| Vydanie schválené | Poznámka majiteľa | Majiteľ | Deň 2 | V deň 3 skontrolovať prvé skutočné pripomienky |
