# Structure

Icelandic national law: the acts (lög) of Lagasafn, the Althingi's consolidated law collection, in `log/<year>/`; the
other instruments Lagasafn holds in one folder per kind; the gazette (Stjórnartíðindi) in `stjornartidindi/`; and the
Government's English translations in `constitution/` and `translations/`. The kind is the official title's first
word, the instrument's name (Ábúðarlög, Forsetaúrskurður, Tilskipun); the year is that of the act's number
(nr. 80/2004). Lög um stéttarfélög og vinnudeilur, nr. 80/1938, is `log/1938/log-um-stettarfelog-og-vinnudeilur/`.

## Top-level folders

- `log/`: 1,508 acts, in 122 year folders (at most 51 in one year).
- One folder per other instrument (81): `forsetaurskurdir/` (presidential decrees, 38), `tilskipanir/`
  (ordinances, 13), `forsetabref/` (8), `konungsbref/` (5), `auglysingar/` (4), `reglugerdir/` (2), `samningar/`
  (2), and `bref/`, `erindisbref/`, `felagsmalasattmalar/`, `forordningar/`, `konungsurskurdir/`, `kristinrettir/`,
  `prestastefnusamthykktir/`, `rettarbaetur/`, `urskurdir/` (1 each).
- `other/`: six instruments whose official title does not begin with the instrument's name: `almenn-hegningarlog/`,
  `eldri-log-um-lax-og-silungsveidi/`, `norsku-log-kristjans-v/`, `skipulags-og-byggingarlog/`,
  `opid-bref-fra-kanselliinu-um-medferd-a-fundnu-fe-i-kaupstodum/` and `opid-bref-um-rekatilkall-a-islandi/`.
- `stjornarskra/`: the Constitution of the Republic of Iceland, nr. 33/1944.
- `constitution/`: its English translation; `translations/`: the English translations of three acts
  (`contracts-act/`, `general-penal-code/`, `public-limited-companies-act/`).
- `stjornartidindi/`: acts, regulations, rules and presidential decrees as published in the gazette
  (`stjornartidindi/log/<year>/<number>-<slug>/`, `stjornartidindi/reglugerdir/<year>/<range>/<number>-<slug>/`).
- `data/`: tables the tools read (`versions.json`, `laws.csv`, `commits.csv`, `parts.json`, `repo.json`;
  `paths.json`: each act's id and its folder) and the completeness chart.
- `tools/`: the build, append, check and reading scripts (`on.py` reads an act on a given day).
- `vulnerabilities/` and `visualisations/`: placeholders, each with a `README.md`.

An act's id is its folder's name: the title slug (`abudarlog`), with `-nr-<n>-<year>` where several instruments share
a title (`abudarlog-nr-80-2004`). Such names are different instruments, an act and the later act that replaced it,
each in the folder of its own year (`log/1976/abudarlog/`, nr. 64/1976; `log/2004/abudarlog-nr-80-2004/`).

Until 2026-12-17 every act folder except `stjornartidindi/`'s was at the top of the repository. The commit
`Layout: Acts in log/<year>/, other instruments by kind, translations in translations/` moved them, file for file,
with no change to any text, and added `data/paths.json`, so commits and tags before it hold the old paths.
`tools/on.py` takes an act by its id or its folder and reads both layouts; `git log --follow
log/1938/log-um-stettarfelog-og-vinnudeilur/gr-020.md` follows a file across the move. The build, append and check
scripts work on act ids; Lexifina's publishers read `data/paths.json` and translate between ids and folders.

## Inside an act folder

- `README.md`: the act's title, source and date.
- `gr-001.md`, `gr-020.md`, ...: one file per article (grein); `inngangur.md`: the heading and amendment notes.
- `texti.md` instead of article files where the text has no article headings.
- The English translations hold `art-001.md`, `art-002-a.md`, ...

## Top-level files

- `README.md` (Icelandic) and `README.en.md` (English): what the repository is, the commands, how changes are
  credited.
- `corpus.json` and `jurisdiction.json`: describe the corpus for tools that read several Lexifina law repositories.
- `REPRODUCE.md`: how the history was built and checked.
- `LICENSE`.

## How commits are dated

Each commit carries the day its change took effect in an `In-force:` trailer. Read one act with
`git log -- log/1938/log-um-stettarfelog-og-vinnudeilur log-um-stettarfelog-og-vinnudeilur` (both paths, for the
commits before the move) or `python tools/on.py <date> <act> [article]`.
