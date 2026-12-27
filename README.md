# Kursdateien

Große Dateien zu den Online-Kursen von Datamics, die für die Webseite zu groß sind.

| Datei | Ort |
| --- | --- |
| `Flyboard.mov` | in diesem Repository |
| `club_loan_two.zip` (enthält `lending_club_loan_two.csv`) | in diesem Repository |
| `all_banks`, `all_banks.csv` (Bankaktien 2006 bis 2015) | in diesem Repository |
| `cell_images.zip` | im [Release „dateien“](https://github.com/datamics/kursdateien/releases/tag/dateien) |

Bitte die Dateinamen und den Namen des Releases nicht ändern. Die Links in den Kursen führen dorthin.

`all_banks` lässt sich so einlesen:

```python
import pandas as pd
bank_stocks = pd.read_pickle('all_banks')
# oder
bank_stocks = pd.read_csv('all_banks.csv', header=[0, 1], index_col=0, parse_dates=True)
```
