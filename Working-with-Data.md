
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
df['Field_4']=df['Field_2'].apply( np.square)
 
 
# printing dataframe
df
```

## Filtering values
Using the previous example you can filter values with conditional expressions. For example, filtering all the rows with `Field_1` equals to `20.0`
```python
df[df['Field_1' ] == 20.0]
```
Or the rows with `Field_2` smaller than `3.0`
```python
df[df['Field_2' ] < 3.0]
```
## Operations among columns
It is possible to do arithmetic operations with columns, for example adding `Field_1` and `Field_2` to create a new `Field_4` looks like:
```python
df['Field_5' ] = df['Field_1' ] + df['Field_2' ] 
```

Plotting with Pandas is relatively easy. The `Dataframe` object has some basic integrations with `mathplotlib`. For example a scatter plot can be plotted like:
```python
df.plot.scatter(x='Field_2', y='Field_5',s=2)
```
![](https://github.com/alvarovm/solarcelldata/blob/ff4944f70dca30ebb26d23cded7955f980ecf8f6/figures/plot1.png)

Other interesting package for visualization is `Seaborn`. Values from `Dataframes` could be extracted as list and passed directly to `Seaborn` like:
```python
import seaborn as sns
sns.distplot(df['Field_1'].values[:])
```
![](https://github.com/alvarovm/solarcelldata/blob/ff4944f70dca30ebb26d23cded7955f980ecf8f6/figures/plot2.png)

## Loading `Dataframes`

Pandas can import data a variety of formats, including  spreadsheets such as .XML and . CSV. For example, we could load a file into `Dataframe` as:

```python
df = pd.read_csv('../data/mydata.csv').fillna(value = 0)
```
Notice that in this example we are assigning a zero value to those cells that are empty.

## Storing `Dataframes`

`Dataframes` could be saved in multiple formats, such as .XML, .CSV, JSON, Pickle, etc. For example, we could save in Pickle (binary) format as:
```python
df.to_pickle('../data/mydata.pkl')
```

## T-SNE
t-SNE (t-distributed stochastic neighbor embedding) is a non-linear dimensionality reduction algorithm that is commonly used to visualize high-dimensional data in a two or three-dimensional space. t-SNE works by finding a low-dimensional representation of the data that preserves the local structure of the data in the high-dimensional space. This means that similar data points in the high-dimensional space will be close together in the low-dimensional space, and dissimilar data points will be far apart.

t-SNE is a powerful tool for visualizing high-dimensional data, but it can be computationally expensive. It is also important to note that t-SNE is a non-deterministic algorithm, which means that the results of the algorithm may vary slightly each time it is run.

The data from Pandas `Dataframe` could  

```python
# import packages
# datasets has the Iris dataset
from sklearn import datasets

# pandas and numPy for DataFrames and arrays
import pandas as pd
import numpy as np

# pyplot and seaborn for plots
import matplotlib.pyplot as plt
import seaborn as sns

# TSNE Model
from sklearn.manifold import TSNE

# load the data and target values
X, y = iris.data, iris.target

# create DataFrame with iris data
df = pd.DataFrame(X, columns = iris.feature_names)
df2 = df.copy()
df3 = df.copy()
df.head()
```

![](https://github.com/alvarovm/solarcelldata/blob/511b48c84319019ce4149f9913e4755ebc96b4ca/figures/tnse0.png)

```python
# initialize the model
model = TSNE(learning_rate=100, random_state=2)

# fit the model to the Iris Data
transformed = model.fit_transform(X)
df = pd.DataFrame(transformed)
df.columns = ['x', 'y']
df.head()
```
![](https://github.com/alvarovm/solarcelldata/blob/511b48c84319019ce4149f9913e4755ebc96b4ca/figures/tnse1.png)
```python
sns.scatterplot(x='x', y='y', data=df,hue=iris.target,palette="Set1")
```
![](https://github.com/alvarovm/solarcelldata/blob/511b48c84319019ce4149f9913e4755ebc96b4ca/figures/tnse2.png)

## RDKIT

## Converting `SMILES`  to a RDKIT molecule object


```
from rdkit.Chem import MolFromSmiles as smi2mol
smi = 'Clc1ccc(c(c1)Cl)OCCn1cncc1'
mol = smi2mol(smi)
mol
```
![](https://github.com/alvarovm/solarcelldata/blob/a0a9c89f1b73656128c602476ec7413c22bd39ec/figures/smi2mol.png)

