How to solve paths in test_*.py files:

```python
import pandas as pd
from pathlib import Path

EXCEL = 'test_Potraviny.xlsx'
PATH_TO_EXCEL = Path(__file__).parent.joinpath(EXCEL)


def test_dataset_contains_necessary_columns():
    # Arrange
    dataset = pd.read_excel(PATH_TO_EXCEL)
    # Act - Not used

    # Assert
    assert 'Název' in dataset.columns
```

