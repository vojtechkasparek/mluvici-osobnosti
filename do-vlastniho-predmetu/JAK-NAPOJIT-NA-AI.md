# Jak napojit projekt na AI

Chcete projekt převést do svého předmětu? AI vám s tím pomůže. Stačí jí dát pár souborů z tohoto repozitáře a jedno úvodní zadání.

## Co budete potřebovat

1. Stažené materiály: na hlavní stránce repozitáře zelené tlačítko **Code** → **Download ZIP**, pak soubor rozbalte.
2. Účet v některém AI nástroji. Stačí bezplatná verze, s placenou se pracuje pohodlněji.

## Které soubory AI dát

| Vždycky | Podle toho, co chystáte |
|---|---|
| `AGENTS.md` (instrukce pro AI, v hlavní složce) | vytiskni a uč: `list-ucitele.md` a `sesit-zaka.md` z této složky |
| `idea-file.md` (z této složky) | celodenní verze: `celodenni-verze/metodika-pro-ucitele.md` a podle potřeby soubory ze složky `celodenni-verze/materialy` |

Méně je víc. Když AI dáte všechno, ztrácí se v tom. Začněte s `AGENTS.md`, `idea-file.md` a jednou metodikou.

## Postup podle nástroje

Názvy tlačítek se v nástrojích často mění, proto tu popisujeme jen kroky.

### ChatGPT (Projekty)

1. Založte nový projekt, třeba „Mluvící osobnosti, fyzika“.
2. Do souborů projektu nahrajte soubory z tabulky výše.
3. V projektu otevřete nový chat a vložte úvodní zadání (níže).

### Claude (Projekty)

1. Založte nový projekt.
2. Soubory nahrajte do znalostí projektu.
3. Obsah souboru `AGENTS.md` můžete vložit i do instrukcí projektu. Pak ho AI dodrží v každém chatu.
4. Otevřete nový chat v projektu a vložte úvodní zadání.

### Gemini (Gems)

1. Vytvořte nový Gem (vlastního asistenta).
2. Do jeho instrukcí vložte obsah souboru `AGENTS.md`.
3. Ostatní soubory nahrajte do znalostí Gemu.
4. Gem uložte, otevřete a vložte úvodní zadání.

### NotebookLM

1. Vytvořte nový notebook.
2. Soubory nahrajte jako zdroje.
3. Do chatu vložte úvodní zadání.

NotebookLM odpovídá jen z nahraných zdrojů. Hodí se na otázky typu „jak se v plné verzi hodnotí?“. Na vymýšlení nových materiálů jsou lepší ostatní nástroje.

## Úvodní zadání pro AI (prompt)

Zkopírujte a doplňte, co je v hranatých závorkách:

```
Jsem učitel/ka střední školy. Učím [předmět] v [ročník a obor].
V souborech máš projekt Mluvící osobnosti. Řiď se instrukcemi v AGENTS.md.

Chci projekt převést do svého předmětu.
- Čas: [tři vyučovací hodiny / celý den]
- Vybavení: [kolik počítačů, mobily, internet]
- Počet žáků: [počet], skupiny po [2 / 3]

Nejdřív se mě zeptej na to, co ti ještě chybí. Pak mi navrhni
osobnosti z mého předmětu (jednu na trojici) a ke každé jednou větou,
proč se do předmětu hodí. Fakta, která uvedeš, označ jako „ověřit“.
```

## Co od AI čekat

- Nejdřív se doptá, pak navrhne osobnosti (v celodenní verzi páry osobnost–pojem).
- Na vaši žádost napíše vodící otázky, upraví kartu faktu a hodnocení a vyrobí sešit žáka.
- Fakta o osobnostech si vždy ověřte. AI se umí splést stejně sebejistě, jako to v projektu zažijí žáci.

## Pro pokročilé: agent v rozbalené složce

Pracujete s nástroji jako Claude Code, Cursor nebo jiný agent pro práci se soubory? Otevřete v nich rozbalenou složku. Většina agentů si soubor `AGENTS.md` přečte sama. Když ne, napište mu na začátek „Přečti si AGENTS.md“. Materiály pro váš předmět uloží do nové podsložky. Stačí napsat třeba: „Převeď sadu vytiskni a uč do dějepisu pro 1. ročník gymnázia.“
