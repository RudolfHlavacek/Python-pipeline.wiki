# Welcome to the Python-pipeline wiki!

In PyCharm Terminal write `coverage run -m pytest -v` to create .coverage file from which can be created report by using command `coverage html`. First command also runs pytest with `-v` which displays all executed tests.

To display coverage in Terminal just type `coverage report -m`, parameter `-m` will show line numbers of statements in each module that weren't executed.
Command `coverage html` will generate htmlcov\index.html, which contains coverage report.


It's good to create file __init__.py in test folder.