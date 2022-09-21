# Welcome to the Python-pipeline wiki!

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

---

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
# Tip for python project get_recheable_ip_adresses.py

## Ziel: Script shall write recheable IP addresses into the file. 

## Details

Script will ask user to set starting address and stop address. It evaluates validity of input addresses.
Counts number of addresses which will be ping through cmd. Estimates time and ask user if want to proceed.
- If YES, then it start pinging addresses. Outputs shall be ALL log file, current log file, txt and csv files and console logging (script or pycharm studio.)


It shall be PyCharm project with:
- logging module
- colorlog
- pytest


[Python 3: create a list of possible ip addresses from a CIDR notation](https://stackoverflow.com/questions/1942160/python-3-create-a-list-of-possible-ip-addresses-from-a-cidr-notation)
[netaddr - IPTutorial.wiki](https://code.google.com/archive/p/netaddr/wikis/IPTutorial.wiki)
