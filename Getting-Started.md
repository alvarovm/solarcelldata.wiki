

## Setup and Installation

To install / setup your environment to run the code for this project we need to

* [Download the data](https://github.com/alvarovm/solarcelldata/wiki/Getting-Started#download-the-data)
* Install the DyeDB python package which we describe below.

### Clone the repo
### In NERSC computers
1. Clone the [Githhub repo](https://github.com/alvarovm/solarcelldata)
```
git clone /global/cfs/cdirs/m4388/Project3-ANL3/solarcelldata
cd ./solarcelldata
```
2. Create a virtual environment with [conda](anaconda.com)
```
module add python
conda activate /global/common/software/m4388/solarcelldata/
```



#### Outside NERSC
1. Clone the [Githhub repo](https://github.com/alvarovm/solarcelldata)
```
git clone git@github.com:alvarovm/solarcelldata.git
cd ./solarcelldata
```
2. Create a virtual environment with [conda](anaconda.com)
```
conda create -f environment.yml
conda activate solarcelldata
```

### Download the data

```
cd  ./solarcelldata/data
sh download.sh
```

###

https://github.com/CannyLab/tsne-cuda/blob/master/INSTALL.md


## Tools for working with molecules

Molecules are just a set of ordered atoms. Depending on how those atoms are positioned the molecules have different properties.

### Molecules from literature

We used [ChemDataExtractor](http://chemdataextractor.org/) to retrive molecules and their properties from scientific papers. You can try 

You could find an example [here](https://github.com/mcs07/ChemDataExtractor/blob/master/examples/extracting_a_custom_property.ipynb).

### Installation of chemdataextractor (optional)
```
conda create -n chemdata python==3.8 pip
conda activate chemdata
pip install chemdataextractor
cde data download
```

### Chemical Identifier Resolver

The National Institute of Health provides an online name resolver ([Cactus](https://cactus.nci.nih.gov/chemical/structure)) that we use to convert molecular names in chemical formular or identifiers.
This is used quering to an web address like: `https://cactus.nci.nih.gov/chemical/structure/"structure identifier"/"representation"`

For example, the address composed for the molecule [aspirin](https://en.wikipedia.org/wiki/Aspirin) would look like:
`https://cactus.nci.nih.gov/chemical/structure/aspirin/smiles`
and this will result in a SMILES string:
`CC(=O)Oc1ccccc1C(O)=O`

### Molecules in SMILES format

Molecules could be represented in many ways (eg. names, sketches, 3D models with balls and sticks, etc.). One useful way is the [simplified molecular-input line-entry system or SMILES](https://en.wikipedia.org/wiki/Simplified_molecular-input_line-entry_system). SMILES are helpful to represent molecules in 2D as string of characters.
This representation cannot provide information about distances or angles among atoms, also there there is not a unique way to describe a molecule with SMILES. Nevertheless, SMILES are very useful to create molecules and or get an idea of its composition.

You can visualize the aspirine's SMILES in the follow link: [https://cactus.nci.nih.gov/chemical/structure/CC(=O)Oc1ccccc1C(O)=O/image](https://cactus.nci.nih.gov/chemical/structure/CC(=O)Oc1ccccc1C(O)=O/image)


![](https://github.com/alvarovm/solarcelldata/blob/e94ae24f502622ff975423f8532be04ce8aa8628/figures/aspirin.gif)

## Example


