## RDKIT

## Converting `SMILES`  to molecule object

```
from rdkit.Chem import MolFromSmiles as smi2mol
smi = 'Clc1ccc(c(c1)Cl)OCCn1cncc1'
mol = smi2mol(smi)
mol
```
![](https://github.com/alvarovm/solarcelldata/blob/a0a9c89f1b73656128c602476ec7413c22bd39ec/figures/smi2mol.png)

## Pandas

### Applying a functions data 
We can apply functions to a single row in a `Dataframe` with the method `.apply()`, see the following example:

```python
# importing pandas and numpy libraries
import pandas as pd
import numpy as np
 
# creating and initializing a nested list
values_list = [[15, 2.5, 100], [20, 4.5, 50], [25, 5.2, 80],
               [45, 5.8, 48], [40, 6.3, 70], [41, 6.4, 90],
               [51, 2.3, 111]]
 
# creating a pandas dataframe
df = pd.DataFrame(values_list, columns=['Field_1', 'Field_2', 'Field_3'],
                  index=['a', 'b', 'c', 'd', 'e', 'f', 'g'])
 
 
# Apply function numpy.square() to square
# the values of one row only i.e. row
# with index name 'd'
df = df.apply(lambda x: np.square(x) if x.name == 'd' else x, axis=1)
 
 
# printing dataframe
df
```