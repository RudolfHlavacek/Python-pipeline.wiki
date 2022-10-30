# Rady na úvod
1. Než začnu, tak si vytvořím default `YML` soubory v branchi `main`. Umístení musí být v `.github/workflows/`!
2. V `main` soubor upravím aby obsahoval `on: [workflow_dispatch]`. Tím zajistím, že budu moct spouštět pipelinu ručně.
3. Poté mohu vytvořit z `main` novou branch `dev-ci`, na které poté upravuji vytvořené soubory


# Výpis obsahu objektu `github`
Podle YT videa [Twitch Stream - GitHub Actions - Concurrency](https://www.youtube.com/watch?v=XxufR0fjj8Y&list=PLiO7XHcmTsleGRnjT2o0ILzXUkzFJ87eR&index=4&t=2460s&ab_channel=MickeyGousset):

```yml
name: Pylint

on: [push,workflow_dispatch]

jobs:
  build:
    runs-on: windows-latest
    strategy:
      matrix:
        python-version: ["3.8", "3.9", "3.10"]
    steps:
    - name: Dump GitHub Context
      env:
        GITHUB_CONTEXT: ${{ toJson(github) }}
      run: echo "$GITHUB_CONTEXT"
```
---

# Build pouze nejnovějšího commit na branchi

```yml
name: Concurrency PR

on:
  pull_request:
    branches: [ main ]

concurrency:
  group: test-on-pr-${{ github.head_ref }}
  # group: build-and-test
  cancel-in-progress: true
```
---

# Pylint - Error: Process completed with exit code 1.
Vyřešit se dá přidání flagu `--exit-zero` k příkazu `pylint`:
```yml
- name: Analysing the code with pylint
  run: |
    pylint  $(git ls-files '*.py') --exit-zero
```

Celý kód:
```yml
jobs:
  build:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        python-version: ["3.8", "3.9", "3.10"]
        os: [windows-latest]
    steps:
    - uses: actions/checkout@v3
    - name: Set up Python ${{ matrix.python-version }}
      uses: actions/setup-python@v3
      with:
        python-version: ${{ matrix.python-version }}
    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install pylint
        pip install -r requirements.txt
    - name: Analysing the code with pylint
      run: |
        pylint  $(git ls-files '*.py') --exit-zero
```

---

# Pro uložení artefaktů (výsledky testů, logy, zbuilděný SW)
Podle YT [GitHub Actions - Upload Artifacts](https://www.youtube.com/watch?v=vlySg5UPIm4&list=PLiO7XHcmTsleGRnjT2o0ILzXUkzFJ87eR&index=4&ab_channel=MickeyGousset)

```yml
# 2 odsazeni (4 mezery)
    - name: Archive code coverage results
      uses: actions/upload-artifact@v3
      with:
          name: code-coverage-report-${{ github.head_ref}} # Takto se bude jmenovat artefakt na stazeni.
          path: coverage_html_report # Obsah teto slozky se bude uchovavat
          if-no-files-found: error
          retention-days: 90 # Doba, po kterou bude artefakt uchovan (defaultne 90 dni)
```

Celý kód:
```yml
name: Pylint

on: [push,workflow_dispatch]

jobs:
  build:
    runs-on: windows-latest
    strategy:
      matrix:
        python-version: ["3.8", "3.9", "3.10"]
    steps:
    - uses: actions/checkout@v3
    - uses: actions/download-artifact@v3
    - name: Set up Python ${{ matrix.python-version }}
      uses: actions/setup-python@v3
      with:
        python-version: ${{ matrix.python-version }}
    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install pylint
    - name: Analysing the code with pylint
      run: |
        pylint --exit-zero $(git ls-files '*.py')
    - name: Running python coverage
      run: |
        pip install pytest coverage loguru
        coverage run --branch -m pytest -v
        coverage report -m
        coverage html
    - name: Archive code coverage results
      uses: actions/upload-artifact@v3
      with:
          name: code-coverage-report-${{ github.head_ref}}
          path: coverage_html_report
```
---

# Skipping workflows on push
YT [GitHub Actions - Skipping workflows on a push to the main branch](https://www.youtube.com/watch?v=etzh-QlvpJY&list=PLiO7XHcmTsleGRnjT2o0ILzXUkzFJ87eR&index=5&ab_channel=MickeyGousset)
- Works ONLY with `push` and `pull request events`

Stačí pouze do commitu zadat jeden z následujících klíčových slov (včetně hranaté závorky):
- `[skip ci]`
- `[ci skip]`
- `[no ci]`
- `[skip actions]`
- `[actions skip]`
---

# Přidání jména autora do názvu runu

```yml
run-name: ${{ github.actor }} is learning GitHub Actions
```
---

# Navazující joby
Navazující joby používá se slovíčko `needs: NÁZEV-PŘEDCHOZÍHO-JOBU`, příklad: `needs: check-bats-version`

V kódu:
```yml
name: learn-github-actions
run-name: ${{ github.actor }} is learning GitHub Actions
on: [push, workflow_dispatch]
jobs:
  check-bats-version:
    runs-on: windows-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '14'
      - run: npm install -g bats
      - run: bats -v
      - run: ping 127.0.0.1
  
  job-to-run-after-first:
    runs-on: windows-latest
    needs: check-bats-version
    steps:
      - run: echo "Hello"
      - run: echo "Druhy Hello"
```
---

# Badge

Pro zlepšení přehlednosti lze použít badge.
Nějaké lze najít [GitHub Badge](https://badgen.net/github)

Například:

![Badge twitter](https://badgen.net/badge/hello/world/red?icon=twitter)

![Badge watchers](https://badgen.net/github/watchers/RudolfHlavacek/Python-pipeline)

![Badge issues](https://badgen.net/github/issues/RudolfHlavacek/Python-pipeline)

![Badge open issues](https://badgen.net/github/open-issues/RudolfHlavacek/Python-pipeline)

![Badge commits](https://badgen.net/github/commits/RudolfHlavacek/Python-pipeline)

![Badge last commit](https://badgen.net/github/last-commit/RudolfHlavacek/Python-pipeline)

![Badge downloads](https://badgen.net/github/assets-dl/RudolfHlavacek/Python-pipeline)




