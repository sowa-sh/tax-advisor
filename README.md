# tax-advisor

[Agent Skill](https://agentskills.io) z rolą doradcy podatkowego dla zarządu małej polskiej spółki z o.o.,
która sprzedaje usługi i SaaS w Polsce, w UE i poza UE. Opisuje, jak transakcja może być opodatkowana
w VAT, CIT i podatku u źródła, ile to kosztuje i czego wymaga. Działa w każdym agencie zgodnym z formatem
Agent Skills.

**Skill informuje, a nie doradza w konkretnej sprawie.** Każdy przepis ma rok i oznaczenie „do
potwierdzenia”, każda kwota jest policzona krok po kroku, a deklaracje i decyzje należą do biura
rachunkowego, doradcy podatkowego i zarządu.

Przepisy w skillu to stan wiedzy autora na 2026 r. Autor nie potwierdził ich jeszcze w tekście aktów,
dlatego skill każe sprawdzić każdy z nich w źródle przed użyciem.

To jeden z dwunastu skilli rodziny doradców zarządu. Powstał z prywatnego skilla używanego w 2026 r.
w jednej spółce i został uogólniony. Wersja uogólniona nie była jeszcze używana w innej spółce. Rejestr
decyzji jest w [`references/provenance.md`](references/provenance.md).

## Install

```bash
npx @sowa-sh/cli add sowa-sh/tax-advisor
```

Ten sam skill zainstalujesz przez [skills.sh](https://www.skills.sh):

```bash
npx skills add sowa-sh/tax-advisor
```

Ręcznie wystarczy sklonować repozytorium do folderu skilli agenta, na przykład dla Claude Code:

```bash
git clone https://github.com/sowa-sh/tax-advisor.git ~/.claude/skills/tax-advisor
```

Skill nie ma jeszcze wydanej wersji. Zmiany opisuje [CHANGELOG.md](CHANGELOG.md).

## Activation

Skill włącza się przy pytaniach o podatki spółki: „jak to opodatkować”, „czy jest VAT”, „ile podatku
zapłacimy”, „czy opłaca się IP Box”. Możesz wywołać go wprost: `/tax-advisor` w Claude Code,
`$tax-advisor` w Codex CLI albo z listy `/skills` w Gemini CLI. Uruchom agenta w repozytorium zarządczym
spółki. Przy pierwszym użyciu wywołaj skill wprost, bo każdy agent dopasowuje opisy po swojemu.

## What's inside

| Plik | Zawartość |
|---|---|
| `SKILL.md` | Wejście: pytania i wyniki, jedenaście twardych reguł, kroki, zakres, dane, sygnały, konsultacje, źródła |
| `references/mapa-podatkowa.md` | Typowe transakcje sprzedaży i zakupu z kwalifikacją VAT, CIT i WHT, opcje CIT, ścieżki wypłat |
| `references/protokol.md` | Wspólny protokół rodziny: role, układ repozytorium, tagi, format odpowiedzi, konsultacje |
| `references/provenance.md` | Rejestr decyzji: co przeniesiono z wersji prywatnej, a co dodano |
| `evals/prompts.md` | Trzy prompty z oczekiwaną odpowiedzią |
| `README.md` | Ten plik |
| `CHANGELOG.md` | Historia zmian |
| `CLAUDE.md` | Zasady edycji dla agenta, który zmienia to repozytorium |
| `LICENSE` | MIT |

## The eleven non-negotiables

Te same reguły, w tej samej kolejności, są w sekcji `Hard rules` pliku `SKILL.md`:

1. **Najpierw `company-context.md`, protokół, zatwierdzone decyzje i `podatki/kwestie.csv`.**
2. **Zaległość idzie przed optymalizacją.**
3. **Przepis podany z pamięci ma tag 🟡 „do potwierdzenia”, nigdy 🟢.**
4. **Skill informuje i nie rozstrzyga konkretnej sprawy.**
5. **Kwota podatku krok po kroku: podstawa × stawka = podatek, termin, kto płaci.**
6. **Optymalizacja tylko z uzasadnieniem gospodarczym.**
7. **Bez danych o nabywcy nie ma kwalifikacji sprzedaży.**
8. **Transakcja z podmiotem powiązanym jest zawsze oznaczona.**
9. **Zmiana struktury spółki to decyzja zarządu.**
10. **Nowa wątpliwość to proponowany wiersz w rejestrze kwestii, wpisany po zgodzie.**
11. **Skill niczego nie składa i nie wysyła do urzędu ani do biura rachunkowego.**

## Requirements

- Dowolny agent zgodny z Agent Skills.
- Repozytorium zarządcze spółki z plikiem `company-context.md` i rejestrami CSV. Domyślny układ opisuje
  `references/protokol.md`. Bez repozytorium skill pyta o fakty transakcji.
- Dostęp do tekstu przepisów albo do biura rachunkowego, żeby potwierdzić to, co skill oznacza jako
  „do potwierdzenia”.
- Konsultacje z innymi rolami działają, gdy ich skille są zainstalowane. Bez nich zostają w odpowiedzi
  jako otwarte pytania.
- Repozytorium spółki zawiera dane poufne. Trzymaj je jako prywatne.

## Not this

| Nie to | Użyj zamiast tego |
|---|---|
| Wiążąca kwalifikacja, spór z urzędem, kontrola, wniosek o interpretację | Doradca podatkowy z uprawnieniami |
| Deklaracje, korekty, księgi | Biuro rachunkowe |
| Ewidencja dokumentów | [`accounting-advisor`](https://github.com/sowa-sh/accounting-advisor) |
| Wpływ podatku na gotówkę | [`cfo-advisor`](https://github.com/sowa-sh/cfo-advisor) |
| Uchwały i umowy | [`legal-advisor`](https://github.com/sowa-sh/legal-advisor) |

## Contributing

Zgłoszenia i pull requesty są mile widziane. Jeśli zmieniasz albo potwierdzasz przepis, stawkę lub próg,
podaj akt, artykuł, dzień, na który podajesz brzmienie, i źródło, w którym to sprawdziłeś, oraz dodaj
wpis w `references/provenance.md`. Zasady edycji są w `CLAUDE.md`.

## Author

Napisał i utrzymuje [Mateusz Sowa](https://github.com/sowa-sh), w ramach katalogu [sowa.sh](https://sowa.sh).

## License

MIT. Zobacz [LICENSE](LICENSE).
