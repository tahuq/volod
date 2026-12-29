# qahec design notes

These design notes explain why qahec keeps its unit audit report sorted, small and free of runtime dependencies.

Goal: unit audit for locale identifiers. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Plural rules vary: some languages have six plural forms, so this case is handled explicitly.
