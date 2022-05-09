# Zum Einrücken werden Tabs verwendet ... keine Leerzeichen. (ง'-')ง

# Naming Conventions:
  - Package/Module Names: ``lowercase``
  - Class Names: ``CapWords``
  - Global Variable Names: ``__all__``
  - Function/Local Variable Names: ``lower_case_with_underscores``
  - Private Variable Names: ``_lower_case_with_underscore``
  - Constants: ``MAX_OVERFLOW``

**Grundsätzlich halten wir uns an die PEP 8 Konventionen. Bei Unklarheiten, bitte [hier](https://peps.python.org/pep-0008/#naming-conventions) nachschauen.**


# Docstrings:
Damit unser Code auch in ferner Zukunft verständlich und wartbar bleibt wollen wir DocStrings benutzen.

Diese werden bei allen _public modules_, _functions_, _classes_, und _methods _benutzt.


**Grundsätzlich halten wir uns an die PEP 257  Konventionen. Bei Unklarheiten, bitte [hier](https://peps.python.org/pep-0257/) nachschauen.**

## Einzeilige Docstrings:
- Verwendung von `"""`
- Keine Leerzeilen vor oder nach Docstring

```
def hello_world():
    """Example description what the code does."""
    print('Hello, world!')
    ...
```

## Mehrzeilige Docstrings
- Nur nötig falls die Methoden so komplex sind, das einzeilige Docstrings nicht zur Erklärung ausreichen
- Kurzbeschreibung in der ersten Zeile, dann eine Leerzeile und schließlich die genauere Beschreibung des Codes
```
def complex(real=0.0, imag=0.0):
    """Form a complex number.

    Keyword arguments:
    real -- the real part (default 0.0)
    imag -- the imaginary part (default 0.0)
    """
    if imag == 0.0 and real == 0.0:
        return complex_zero
    ...
```