
# World Cities Dataset (SimpleMaps)

This repository contains the **Basic World Cities Database** from SimpleMaps.

Source: https://simplemaps.com/data/world-cities

The dataset includes information about cities worldwide such as:
- city name
- country
- population
- latitude / longitude
- administrative region
- additional metadata

## License
The Basic World Cities Database is available under the **Creative Commons Attribution 4.0 license (CC BY 4.0)**.

See `LICENSE_simplemaps.txt` for the original license terms provided with the dataset.

## Using in Google Colab

Once this repository is public, you can load the dataset directly in Colab:

```python
import pandas as pd

url = "https://raw.githubusercontent.com/Yuvaraaj-Shaan-Rajput/simplemaps-worldcities-data/main/worldcities.csv"
df = pd.read_csv(url)

df.head()
```


## Attribution
Dataset provided by **SimpleMaps**:
https://simplemaps.com/data/world-cities
