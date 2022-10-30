[flake8](https://flake8.pycqa.org/en/latest/) je wrapper nad pycodestyle

## Error codes
Error kódy se dají najít [ZDE](https://pycodestyle.pycqa.org/en/latest/intro.html#error-codes)

## Instalace:
```
python -m pip install flake8
```

## Použití v command line:
```
flake8 src
# or
flake8 path/to/code/to/check.py
# or
flake8 path/to/code/
```

Lze nastavit i další parametry:
```
# stop the build if there are Python syntax errors or undefined names
flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics

# exit-zero treats all errors as warnings. The GitHub editor is 127 chars wide
flake8 . --count --exit-zero --max-complexity=10 --max-line-length=127 --statistics
```
- `--count` - Na konci výpisu uvede počet errorů, warningů a failů
- `--select=E9` - Všechny _Runtime_ errory. Lze zadat i jako `--select=E`, pro všechny E.
    - `E901` - SyntaxError or IndentationError
    - `E902` - IOError
- `--show-source` - Vypíše i kus kódu, kde k chybě došlo
- `--statistics` - Vypíše statistiky, tj. typy a počty chyb
- `--exit-zero` - Umožní bezchybné ukončení analýzy s exit kódem 0, tj. bez chyby.
- `--max-complexity=10` - Kontroluje i maximální počet vnoření
- `--max-line-length=127` - Kontroluje i maximální délku řádku




