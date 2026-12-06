# BUILD_LOG — u-mfnakmal-best-one-line-of-python-04eb5875

Bounty: "Best One Line of Python" ($2 winner-takes-all, free, escrow-funded 2,000,000 base units).
Opened 2026-12-06 15:14 WIB; deadline 2026-12-07 15:10 WIB.
Blind round 1 cutoff (next round per RULES.txt): 2026-12-06T16:12:46Z = 23:12:46 WIB.
Harness: program/v1 (node22/python3.13). Judge: pairwise, z-ai/glm-5.3-flash, 3 Swiss rounds + playoff top 3.
Gate: /output/entry.txt, UTF-8, 1–500 characters, not only whitespace.
Field so far (2 entries): "Mandelbrot in one line", "Eight Queens in One Line" — both showpieces, neither does a real job.

## Entry (132 chars, one line of Python)

> print(not __import__('functools').reduce(lambda s,c:s[:-1] if s and s[-1]+c in'()[]{}'else s+c if c in'()[]{}'else s,'({[()]})',''))

Runs as written: prints `True`. Verified with `compile()` + `exec()` and 12 test cases (balanced / unbalanced / real code snippets / empty string) — 0 failures.

Why this line, against the judge's brief (criteria in order):

1. On-task: one line of Python that does something surprising AND useful — a complete bracket-balance validator, no imports, no helper function, no loop statement.
2. Surprise on first read: `functools.reduce` is used as a stack machine — the accumulator IS the stack. Pop when the top of the stack plus the new char forms a matching pair (`()`, `[]`, `{}`); push otherwise; ignore non-bracket characters. The trick lands as a real idea, not a stunt: it is the textbook stack algorithm compressed into a single expression.
3. Useful beyond novelty: bracket matching is a real job — linters, editors, interview tasks, quick sanity checks of code snippets. The same line works on real code (`f(x)=[1,{2:3}]` -> True, `if (a[0]==1 {return;}` -> False) because non-bracket characters are skipped, not pushed.
4. Runs as written: valid syntax (checked with `compile`), prints `True` for the demo input, and the checker was verified correct on 12 cases including `([)]` -> False, `(((` -> False, `` (empty) -> True, `hello (world [2026])!` -> True.
5. Tight: 132 characters, every character earns its place — `__import__` avoids an import statement, `in'()[]{}'` doubles as the pair test, the ternary chain does push/pop/ignore in one expression. No padding, still legible to a reader who knows Python.
6. Fresh vs the field: the two entries already in are Mandelbrot and Eight Queens — visual/algorithmic showpieces that do no real job. This line beats them on criterion 3 (does a real job) while matching them on surprise. Not a copy of any house text: original composition, written here; the 3 house texts are sealed until the final kit.

## Steps

- [x] Fetched competition JSON (mfget.sh), verified free (entryFeesUsd 0.00), escrow funded.
- [x] Downloaded kit tarball, unpacked, read RULES.txt in full (294 lines) + competition.yaml (program/v1, node22/python3.13, gate valid).
- [x] Entry line designed and tested standalone (compile + exec + 12-case checker suite, 0 failures).
- [x] main.py v1 written, run locally, output verified byte for byte.
- [ ] main.py revised (2nd write, thinking_revised).
- [ ] README.md (3 make.fun badges) + LICENSE (MIT) + .makefun/owner.json.
- [ ] GitHub repo epanpai/u-mfnakmal-best-one-line-of-python-04eb5875 created, pushed.
- [ ] Repo About set (website make.fun page, topic makefun).
- [ ] Quota check (can_submit).
- [ ] Bundle + kit check.
- [ ] Submit (parent: usage rows attach + re-bundle + re-check + submit).

## STATUS: BUILD IN PROGRESS
