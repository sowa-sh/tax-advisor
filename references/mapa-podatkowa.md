# Mapa podatkowa: typowe transakcje

**Stan wiedzy autora na 2026 r. Autor nie potwierdził tych przepisów w tekście aktów.** Każdy wiersz ma
tag 🟡 „do potwierdzenia”: przed użyciem sprawdź artykuł, stawkę i próg w ustawie albo w biurze
rachunkowym. Jeśli nie możesz, powiedz użytkownikowi, że dane są z 2026 r. i niepotwierdzone. Przy
rozbieżności z aktualnym przepisem wygrywa przepis, a tę tabelę trzeba poprawić.

Mapa informuje o typowej kwalifikacji. Nie rozstrzyga konkretnej transakcji: o niej decydują fakty,
które zna biuro rachunkowe albo doradca podatkowy.

## Sprzedaż

| Transakcja | VAT | KSeF | CIT i uwagi |
|---|---|---|---|
| Projekt IT dla firmy z Polski | 23%; mechanizm podzielonej płatności, gdy brutto przekracza 15 000 zł i usługa jest w załączniku nr 15 do ustawy o VAT | tak, w okresie obowiązku spółki | przychód w dacie wykonania usługi albo wystawienia faktury |
| Projekt IT dla firmy z UE z numerem VAT-UE | nie podlega w Polsce, art. 28b ustawy o VAT, adnotacja „odwrotne obciążenie”; wykazanie w JPK i w informacji VAT-UE | niewymagany dla nabywcy zagranicznego | przychód walutowy po kursie NBP z dnia roboczego przed wystawieniem faktury; różnice kursowe przy wpływie |
| Projekt IT dla firmy spoza UE | nie podlega w Polsce, art. 28b ustawy o VAT | jak wyżej | jak wyżej; sprawdź podatek u źródła w kraju nabywcy i umowę o unikaniu podwójnego opodatkowania |
| SaaS przez operatora płatności, nabywca to firma | jak wyżej, według kraju nabywcy; potrzebny NIP albo numer VAT | polski nabywca z NIP: tak, także przy fakturze w walucie obcej | przychód po kursie NBP z dnia roboczego przed wystawieniem faktury |
| SaaS, konsument w UE | usługa elektroniczna: VAT polski do 10 000 EUR rocznie łącznie w UE, powyżej VAT kraju konsumenta w procedurze OSS | nie | narzędzie operatora płatności może liczyć stawki, ale wymaga konfiguracji |
| SaaS, konsument spoza UE | zwykle poza polskim VAT; sprawdź obowiązki w kraju konsumenta | nie | |

## Zakupy

| Transakcja | VAT | CIT i WHT |
|---|---|---|
| Reklama od dostawcy z UE | import usług (art. 28b ustawy o VAT), VAT należny równy naliczonemu | usługi reklamowe są w art. 21 ust. 1 pkt 2a ustawy o CIT: certyfikat rezydencji przed zapłatą, informacja IFT-2R do końca marca |
| Chmura, API, SaaS od dostawcy zagranicznego | import usług | sprawdź „przetwarzanie danych” i licencje; certyfikat rezydencji |
| Prowizje operatora płatności z UE | import usług; usługi finansowe mogą być zwolnione, sprawdź fakturę operatora | koszt; WHT zwykle nie dotyczy prowizji płatniczych |
| Podwykonawca z Polski | 23% albo zwolnienie podmiotowe; KSeF | koszt; jeśli to wspólnik albo jego spółka, to podmiot powiązany |
| Spółka wspólnika (podmiot powiązany) | 23%, KSeF | cena rynkowa; próg dokumentacji cen transferowych dla usług: 2 mln zł rocznie na kontrahenta; informacja TPR do końca 11. miesiąca po roku |

Certyfikat rezydencji jest zwykle ważny 12 miesięcy od wydania.
Sprawdzaj go przed zapłatą, a nie po niej.

## CIT: opcje

| Opcja | Warunki w skrócie | Co sprawdzić w spółce |
|---|---|---|
| Stawka 9% małego podatnika | przychód brutto z poprzedniego roku do 2 mln EUR; stawka dotyczy przychodów innych niż zyski kapitałowe; stawka podstawowa to 19% | przychód poprzedniego roku z zeznania i sprawozdania |
| Zaliczki kwartalne | status małego podatnika | jak spółka płaci zaliczki teraz |
| Estoński CIT | wspólnikami są wyłącznie osoby fizyczne; co najmniej 3 osoby zatrudnione albo równoważnie; przychody pasywne do 50% | struktura wspólników: wspólnik będący spółką wyklucza tę opcję |
| IP Box (5%) | działalność badawczo-rozwojowa, która tworzy kwalifikowane prawo własności intelektualnej, na przykład autorskie prawo do programu; ewidencja dochodu dla każdego prawa; wskaźnik nexus | przychody z przeniesienia praw do kodu i z licencji; ewidencja musi być prowadzona od początku roku |
| Ulga B+R | koszty kwalifikowane działalności badawczo-rozwojowej odliczane od podstawy | analizuj razem z IP Box, bo łączenie jest ograniczone |

Przedawnienie zobowiązania podatkowego: 5 lat od końca roku.

## Wypłaty dla wspólników

Porównuj ścieżki na tej samej kwocie brutto i pokaż każde obliczenie krok po kroku.

| Ścieżka | Obciążenie | Uwagi |
|---|---|---|
| Dywidenda | CIT spółki (9% albo 19%) i 19% podatku od dywidendy; dla wspólnika będącego spółką możliwe zwolnienie z art. 22 ust. 4 ustawy o CIT przy co najmniej 10% udziałów i 2 latach posiadania | wymaga zysku z zatwierdzonego sprawozdania albo zaliczki na dywidendę, jeśli umowa spółki ją przewiduje; uchwała: `PRAWNIK` |
| Wynagrodzenie z powołania | PIT według skali i składka zdrowotna; bez składek społecznych | koszt spółki; wymaga uchwały wspólników |
| Faktura od członka zarządu albo jego spółki | podatek u wystawcy, koszt u spółki | ryzyko: usługi zarządzania od członka zarządu, ceny transferowe |

Formę wypłaty wybiera zarząd po potwierdzeniu obliczeń w biurze rachunkowym albo u doradcy podatkowego.
