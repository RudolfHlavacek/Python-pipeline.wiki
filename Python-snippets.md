How to solve paths in test_*.py files:

```python
from pathlib import Path

EXCEL = 'test_Potraviny.xlsx'
PATH_TO_EXCEL = Path(__file__).parent.joinpath(EXCEL)
```