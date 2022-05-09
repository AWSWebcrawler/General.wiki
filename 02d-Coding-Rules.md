# Zum Einrücken werden Tabs verwendet ... keine Leerzeichen. (ง'-')ง

# Naming Conventions:
  - Package/Module Names: lowercase
  - Class Names: CapWords
  - Global Variable Names:: __all__
  - Function/Local Variable Names: lower_case_with_underscores
  - Private Variable Names: _lower_case_with_underscore
  - Constants: MAX_OVERFLOW

**Grundsätzlich halten wir uns an die PEP 8 Konventionen. Bei Unklarheiten, bitte [hier](https://peps.python.org/pep-0008/#naming-conventions) nachschauen.**

# Docstrings:
## Einzeilige Docstrings:
`def kos_root():

    """Return the pathname of the KOS root directory."""

    global _kos_root

    if _kos_root: return _kos_root

    ...`
## Mehrzeilige Docstrings
