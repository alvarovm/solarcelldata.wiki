
## Pandas cookbook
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

It is possible to take just a sample of the whole data set. In this example we take `1000` random rows
```python
df =df.sample(n=1000)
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

## Useful methods data description

In cases when the amount of data is large Pandas has methods that could give you a glimpse of the content. The method `count()` prints out the number of elements.

```python
df.count()
```
The method `describe()` gets a number of useful summaries for a dataset, including minimum, maximum, mean, deviation, etc.

```python
df.describe()
```

The method `hist()` could give you a visual reference of the data, and how this is distributed.

```python
df.hist(bins=50, figsize=(15,15))
plt.show()
```


# Machine Learning

## Unsupervised learning - Principal Component Analysis

Principal component analysis (PCA) is a statistical procedure that uses an orthogonal transformation to convert a set of observations of possibly correlated variables into a set of values of linearly uncorrelated variables called principal components.

In other words, PCA is a way of reducing the dimensionality of a dataset while preserving as much of the information as possible. This can be useful for visualization, as it can make it easier to see patterns in high-dimensional data.

PCA works by finding the directions in the data that have the most variance. These directions are called principal components. The first principal component is the direction with the most variance, the second principal component is the direction with the second most variance, and so on.

The principal components are then ranked in order of decreasing variance. The first principal component will contain the most information about the data, the second principal component will contain the second most information, and so on.

PCA can be used to reduce the dimensionality of a dataset by selecting a subset of the principal components. For example, if a dataset has 100 features, we could use PCA to reduce the dimensionality to 10 or 20 features.

The number of principal components to select depends on the specific application. In general, we want to select enough principal components to capture as much of the information in the data as possible, while still keeping the number of dimensions manageable.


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

# PCA Model
from sklearn.decomposition import PCA

# Get dataset
iris = datasets.load_iris()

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
transformed = PCA(n_components=2).fit_transform(X)
df = pd.DataFrame(X_reduced)
df.columns = ['x', 'y']
df.head()
```
![](https://github.com/alvarovm/solarcelldata/blob/eff8f8992ce184f66e88fd0c373c297384a7e315/figures/pca1.png)

```python
sns.scatterplot(x='x', y='y', data=df,hue=iris.target,palette="Set1")
```
![](https://github.com/alvarovm/solarcelldata/blob/eff8f8992ce184f66e88fd0c373c297384a7e315/figures/pca2.png)



## Cluster Analysis T-SNE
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

# Get dataset
iris = datasets.load_iris()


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


## Clustering with HDBSCAN
HDBSCAN (Hierarchical Density-Based Spatial Clustering of Applications with Noise) is a clustering algorithm that is based on density. It works by first identifying clusters of high density, and then merging these clusters together until all of the data points have been assigned to a cluster.

HDBSCAN is a density-based algorithm, which means that it only considers the density of data points when clustering. This makes it different from other clustering algorithms, such as k-means, which consider the distance between data points when clustering.

HDBSCAN is a relatively new algorithm, but it has been shown to be effective in a variety of clustering tasks. It is particularly well-suited for clustering data that is not well-separated, such as data that has noise or outliers.

Using the `Dataframe` from the t-SNE analysis in the previous section, we could obtain the clusters from HDSCAN with the following script:

```python

import hdbscan
cluster_tsne = hdbscan.HDBSCAN(min_cluster_size=2
                               , gen_min_span_tree=True)
cluster_tsne.fit(transformed)
plt.figure(figsize=(6,8))
plt.scatter(transformed.T[0], transformed.T[1], marker='o',c=cluster_tsne.labels_,s=5, cmap='brg')
#plt.scatter(tsne_X.T[0], df[ 'lambda_sTDA (nm)'][x_index].values[:]  , marker='o',c=cluster_tsne.labels_,s=50, cmap='hsv')
        

#plt.scatter(X_skernpca[y==1, 0], X_skernpca[y==1, 1], 
#             color='blue', marker='o', alpha=0.5)

plt.xlabel('X')
plt.ylabel('Y')
plt.title('Organic Dyes: HDBSCAN')
cbar = plt.colorbar(orientation='horizontal')
cbar.set_label('Cluster Label')
plt.show()
```
![](https://github.com/alvarovm/solarcelldata/blob/a699855ae52d868a3631a4be54fb028bd5d44509/figures/hdbscan.png)

Alternatively, we could append the HDSCAN results to our `Dataframe`. For example:
 
```python
df['cluster']=cluster_tsne.labels_
df['clusterprob']=cluster_tsne.probabilities_
```
## RDKIT

## Converting `SMILES`  to a RDKIT molecule object


```python
from rdkit.Chem import MolFromSmiles as smi2mol
smi = 'Clc1ccc(c(c1)Cl)OCCn1cncc1'
mol = smi2mol(smi)
Draw.MolToImage(mol,size=(800, 800))
```
![](https://github.com/alvarovm/solarcelldata/blob/a0a9c89f1b73656128c602476ec7413c22bd39ec/figures/smi2mol.png)

## Visualizing data in a grid

```python
from rdkit.Chem import Draw
smiles = ['N#CC(=Cc1ccc(N(c2ccccc2)c2ccccc2)cc1)c1ccc(Cl)cc1','N#CC(=Cc1ccc(N(c2ccccc2)c2ccccc2)cc1)c1ccc(Br)cc1']
lengend=['Cl','Br']
from rdkit.Chem import MolFromSmiles as smi2mol
mol = [smi2mol(e) for e in smiles]
Draw.MolsToGridImage(mol, molsPerRow=2, subImgSize=(250,250), legends=['X = {}'.format(x) for x in lengend] )
```
![](https://github.com/alvarovm/solarcelldata/blob/5add624a72bae9b70a17ea016de2e50c9d08d2fa/figures/molgrid.png)

## Computing the fingerprint of a molecule

One way to translate molecules in forms that computers could represent as mathematical objects, such as vector or matrices, are the fingerprints. In this representation we could compare molecules and define similarity. Rdkit package include a good number of fingerprints, see this
[tutorial](https://greglandrum.github.io/rdkit-blog/posts/2023-01-18-fingerprint-generator-tutorial.html).

For example, the Morgan fingerprint constructs vectors fragmenting molecules around an atom  within a radius. The algorithm counts how many fragments are present and produces a vector with positive real numbers. Alternatively, this could produce a bit vectors that just indicate whether the fragment is present or not. For small and medium size molecules radius 6 and vector length of 1024 is enough. See the follow example for a bit vector.

```python
from rdkit.Chem.rdMolDescriptors import  GetMorganFingerprintAsBitVect
np.array(GetMorganFingerprintAsBitVect(mol, radius=6, nBits=2048))
```

`array([0, 0, 0, ..., 0, 0, 1])`

## Computing molecular descriptors
A molecular descriptor in cheminformatics is a numerical value that summarizes a particular property of a molecule. Many times descriptors are not unique, therefore, for machine learning is preferable to use a set of descriptors. For an overview of the descriptor implemented in RDkit visit [this blog](https://greglandrum.github.io/rdkit-blog/posts/2022-12-23-descriptor-tutorial.html).
```python
import rdkit.Chem.Descriptors as Descriptors
#Compute molecular weight
Descriptors.MolWt(mol)
```

`257.11999999999995`
