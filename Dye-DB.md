# Dye DB

Dyes are composed of molecules that absorb light within the visible spectrum, imparting color to various materials and liquids. Organic dyes are particularly significant due to their potential derivation from natural sources, which makes them environmentally friendly. These dyes are crucial components in dye-sensitized solar cells (DSSCs), where one of the main challenges is identifying dyes that can efficiently harvest light across a broad spectrum, absorb numerous photons, and facilitate electron donation.

In a recent study, Professor Jacqueline Cole from the University of Cambridge and Argonne National Laboratory presented an extensive dataset of organic dyes. This dataset was compiled using data mining techniques to extract chemical compounds from scientific articles published over the past 30 years, encompassing nearly 140,000 papers. The dataset includes a comprehensive list of chemicals with optical activity, along with experimental data such as the first peak of excitation energy and extinction coefficient, which is indicative of light absorption. Additionally, it features theoretical evaluations derived from quantum chemistry methods. One initial approach to assess a molecule's excitability is examining the energy gap between the Highest Occupied Molecular Orbital (HOMO) and the Lowest Unoccupied Molecular Orbital (LUMO). However, this method often lacks accuracy as it assumes fixed orbitals and single-electron participation. More advanced techniques involve time-dependent quantum chemical calculations, which, despite being computationally intensive, are considered state-of-the-art. Semi-empirical quantum chemistry methods offer more affordable approximations, providing quick results with moderate computational resources, though they may compromise accuracy.

In this project, we aim to analyze Professor Cole's dataset to identify correlations between experimental and theoretical findings. We will explore molecules with specific compositions and uncover patterns that contribute to optical activity. Utilizing unsupervised machine learning, we will investigate the dataset without preconceived chemical assumptions, comparing these findings with established chemistry concepts such as electron delocalization and aromaticity. Furthermore, we will employ supervised learning to predict molecular properties based on this dataset.

The relevance of this project to a High-Performance Computing (HPC) workshop lies in the fact that the dataset was generated at one of the largest computing facilities in the United States. The techniques employed to analyze these datasets are applicable to various data science projects. We will leverage hardware acceleration and evaluate the performance of specialized libraries, demonstrating their utility in handling large-scale data analysis tasks.

## Loading the dataset

The data set in distributed in a CSV file (spread sheet like). We will use PANDAS package open the data set. See the section [Getting Started](https://github.com/alvarovm/solarcelldata/wiki/Getting-Started). Opening the data set looks like:

```python
import pandas as pd
df = pd.read_csv('../data/extended_db_Zindo_Nov_2019_V5.csv').fillna(value = 0)
print('Column names: {}'.format(str(df.columns.tolist())))
```

## What are the values in the DyeDB?

The DyeDB data set that we will use in this project is augmented with supplementing calculations.

List of columns:

* **inchikey** ,  InChIKey is a 27-character alphanumeric string that is used to uniquely identify a chemical compound. 
* **smi_pre**, SMILES representation of molecules as were originally retrieved from the literature.
* **smi_post**, Trimmed SMILES preserving the active center of the molecules found in the literature.
* **lambda_sTDA (nm)**, Wavelength of the first peak in the spectra estimated with the ultrafast method sTDA, in nanometer units.
* **f1_sTDA**, Oscillator strength of the first peak computed with the method sTDA.
* **lumo_dft**, Energy of the lowest unoccupied molecular orbital computed with the density functional method LC-B3LYP/6-31G**
* **homo_dft**, Energy of the highest occupied molecular orbital computed with the density functional method LC-B3LYP/6-31G**
* **dmom_dft (D)**, Dipole moment computed with the density functional method LC-B3LYP/6-31G**
* **lambda_z (nm)**, Wavelength of the first peak in the spectra estimated the semi empirical quantum chemistry method ZINDO, in nanometer units.
* **f1_z**, Oscillator strength of the first peak computed with the ZINDO method.
* **lumo_z**, Energy of the lowest unoccupied molecular orbital computed with the ZINDO method.
* **homo_z**, Energy of the highest occupied molecular orbital computed with the ZINDO method.
* **dmom_z (D)**, Dipole moment computed with the ZINDO method.
* **lumo_mopac**, Energy of the lowest unoccupied molecular orbital computed with the semi empirical quantum chemistry method PM6.
* **homo_mopac**, Energy of the highest occupied molecular orbital computed with the semi empirical quantum chemistry method PM6.
* **dmom_mopac (D)**, Dipole moment computed with the PM6 method.
* **lambda_tddft (nm)**, Wavelength of the first peak in the spectra estimated the method LC-B3LYP/6-31G**,  in nanometer units.
* **f1_tddft**, Oscillator strength of the first peak from the method LC-B3LYP/6-31G**.
* **lambda_exp_max (nm)**, Wavelength of the most intense peak in the experimental spectra found reported in literature, in nanometer units. 
* **epsilon_exp_max**, Extinction coefficient of the most intense peak in the experimental spectra found reported in literature.
* **lambda_exp_min (nm)**, Wavelength of the first peak in the experimental spectra found reported in literature, in nanometer units.
* **epsilon_exp_min**, Extinction coefficient of the first peak in the experimental spectra found reported in literature.
* **solvent**, Solvent used to obtain the spectra reported in the literature.
Notice that some values are missing, therefore we load this table using `filna()` and replacing the empty spaces with zero.

## Reference
Beard, E.J., Sivaraman, G., Vázquez-Mayagoitia, Á. et al. Comparative dataset of experimental and computational attributes of UV/vis absorption spectra. Sci Data 6, 307 (2019). [https://doi.org/10.1038/s41597-019-0306-0](https://www.nature.com/articles/s41597-019-0306-0)