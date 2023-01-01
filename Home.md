# Welcome to the Python-pipeline wiki!
---
main

[![Get GITHUB CONTEXT](https://github.com/RudolfHlavacek/Python-pipeline/actions/workflows/get-github-context.yml/badge.svg?branch=main)](https://github.com/RudolfHlavacek/Python-pipeline/actions/workflows/get-github-context.yml)


dev-ci

[![Get GITHUB CONTEXT dev-vi](https://github.com/RudolfHlavacek/Python-pipeline/actions/workflows/get-github-context.yml/badge.svg?branch=dev-ci)](https://github.com/RudolfHlavacek/Python-pipeline/actions/workflows/get-github-context.yml)


[![Get GITHUB CONTEXT](https://github.com/RudolfHlavacek/Python-pipeline/actions/workflows/get-github-context.yml/badge.svg?branch=dev-ci)](https://github.com/RudolfHlavacek/Python-pipeline/actions/workflows/get-github-context.yml)


![alt tex](obr URL)

![example workflow](https://github.com/github/docs/actions/workflows/main.yml/badge.svg)


[text](URL)
---



[![Python application](https://github.com/RudolfHlavacek/Python-pipeline/actions/workflows/python-app.yml/badge.svg?branch=main)](https://github.com/RudolfHlavacek/Python-pipeline/actions/workflows/python-app.yml)

[![Pylint](https://github.com/RudolfHlavacek/Python-pipeline/actions/workflows/pylint.yml/badge.svg)](https://github.com/RudolfHlavacek/Python-pipeline/actions/workflows/pylint.yml)

[![Pylint v2.7](https://github.com/RudolfHlavacek/Python-pipeline/actions/workflows/pylint.yml/badge.svg?branch=dev-ci)](https://github.com/RudolfHlavacek/Python-pipeline/actions/workflows/pylint.yml)

[![Python package](https://github.com/RudolfHlavacek/Python-pipeline/actions/workflows/python-package.yml/badge.svg)](https://github.com/RudolfHlavacek/Python-pipeline/actions/workflows/python-package.yml)
---
In PyCharm Terminal write `coverage run -m pytest -v` to create .coverage file from which can be created report by using command `coverage html`. First command also runs pytest with `-v` which displays all executed tests.

To display coverage in Terminal just type `coverage report -m`, parameter `-m` will show line numbers of statements in each module that weren't executed.
Command `coverage html` will generate htmlcov\index.html, which contains coverage report.

To run coverage test with branch coverage use `--branch` -> `coverage run --branch -m pytest -v`,
then run command `coverage report -m` or `coverage html` for export.


## More sources
---
* Article on [How to use code coverage in Python with pytest?](https://breadcrumbscollector.tech/how-to-use-code-coverage-in-python-with-pytest/)
* YT video [**Automated Testing in Python with pytest, tox, and GitHub Actions**](https://www.youtube.com/watch?v=DhUpxWjOhME) - 27 min.
    * Looks good CI CD pipeline implementation with assets like badges, testing on different OS, etc.
* Video [100 Percent Test Coverage in Python](https://www.youtube.com/watch?v=7BJ_BKeeJyM) - 12 min
* Article [Testing Python Applications with Pytest](https://semaphoreci.com/community/tutorials/testing-python-applications-with-pytest)
* Article [20 Types of Tests Every Developer Should Know](https://semaphoreci.com/blog/20-types-of-testing-developers-should-know)
* About `pytest` [at tutorialspoint.com](https://www.tutorialspoint.com/pytest/pytest_quick_guide.htm)
* Article [Python Code Coverage Using GitHub Actions and Codecov](https://about.codecov.io/blog/python-code-coverage-using-github-actions-and-codecov/)
* [Don't know](https://www.mabl.com/articles/how-to-improve-test-coverage-in-software-development)
* Repository [Testing and Code coverage with Python](https://github.com/IBM/IBMDeveloper-recipes/blob/main/testing-and-code-coverage-with-python/index.md)
* [How Much Test Coverage Is Enough For Your Testing Strategy?](https://www.seguetech.com/how-much-test-coverage-enough-testing-strategy/)


It's good to create file __init__.py in test folder.



---
## How to count number of function calls and also Fibonacci example

- Article about Memoization [Memoization and Decorators](https://python-course.eu/advanced-python/memoization-decorators.php) - This site python-course.eu looks **really GREAT!**
- Article from blog [How to Write Independent Unit Test with Pytest and Mock Techniques](https://blogs.sap.com/2022/02/16/how-to-write-independent-unit-test-with-pytest-and-mock-techniques/)
- Documentation for py lib [pytest-mock](https://pytest-mock.readthedocs.io/en/latest/configuration.html#use-standalone-mock-package)
---
- Toto by mohlo resit muj problem s urcenim poctu zavolani funkce: [Spy in pytest-mock](https://pytest-mock.readthedocs.io/en/latest/usage.html#spy)
    - Nevim
- stack overflow [How to count function calls using decorators?](https://stackoverflow.com/questions/44968004/how-to-count-function-calls-using-decorators)

---
## YT kanál RealPython
Video [What's the meaning of underscores (_ & __) in Python variable names?](https://www.youtube.com/watch?v=ALZmCy2u0jQ)

Mají další videa na témata jako:
- [Optional Arguments in Python With *args and **kwargs](https://www.youtube.com/watch?v=WcTXxX3vYgY)
- [Python Context Managers and the "with" Statement (__enter__ & __exit__)](https://www.youtube.com/watch?v=iba-I4CrmyA)
- [Method Types in Python OOP: @classmethod, @staticmethod, and Instance Methods](https://www.youtube.com/watch?v=PNpt7cFjGsM)

---
## Logging
- Dobré video na YT [Logging in Python - Advanced Python 10 - Programming Tutorial](https://www.youtube.com/watch?v=p0A4CV4MWd0)
- Pěkně vysvětlené v půl hodinovém YT videu [A guided tour of Python logging](https://www.youtube.com/watch?v=DxZ5WEo4hvU). Vysvětleny pojmy jako:
    - Logger, LogRecord, Handler, Formatter - (4 základní "hráči", když jde o logování)
    - Vypadá to docela odborné, na úrovni a srozumitelné

### colorlog
- Projit [colorlog on pypi.org](https://pypi.org/project/colorlog/)

[Two Logging Options Better than Print Statements](https://www.peterbaumgartner.com/blog/logging-beyond-print/)
- Loguru
- Tqdm

---
## Pandas

Příklady použití metody drop: [Pandas Drop Column(s) from DataFrame](https://sparkbyexamples.com/pandas/pandas-drop-columns-examples/)



---

---
## Další zdroje
- Video [25 nooby Python habits you need to ditch](https://www.youtube.com/watch?v=qUeud6DvOWI)
- Video  na YT kanalu Socratica [A Random Walk & Monte Carlo Simulation || Python Tutorial || Learn Python Programming](https://www.youtube.com/watch?v=BfS2H1y6tzQ)
    - [ ] Projit zda mají parteon a popremýšlet o sponzoringu - Socratica, Cherno nebo Zákony bohatství - Udělat ticket

---
---
## Dokumetace

### sphinx

- [Creating Documentation on packaging.python.org](https://packaging.python.org/en/latest/tutorials/creating-documentation/)
- [Importing Your Documentation on docs.readthedocs.io](https://docs.readthedocs.io/en/latest/intro/import-guide.html)
- Another article on [The Hitchhiker's Guide to Python](https://docs.python-guide.org/writing/documentation/)
- [YT search](https://www.youtube.com/results?search_query=how+to+use+sphinx+for+python+documentation)
- [Guides on packaging.python.org](https://packaging.python.org/en/latest/guides/)


---
---
---
# Tips for python projects...
- "Always looking for a new ideas" - [Mastermind](https://www.youtube.com/watch?v=BOWdMBt8YVQ&t=19s&ab_channel=ReiMustang)


- [Simple unit converter in Python](https://stackoverflow.com/questions/32091117/simple-unit-converter-in-python) - stackoverflow
- PDF to MP3 convertor ve videu [Automating My Life with Python: The Ultimate Guide | Code With Me](https://www.youtube.com/watch?v=LXsdt6RMNfY&ab_channel=TiffInTech)
- [CODE WITH ME | Build in Python a **YouTube Downloader** | How To Build YouTube Downloader Using Python](https://www.youtube.com/watch?v=EMlM6QTzJo0&ab_channel=TiffInTech)


