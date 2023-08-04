# Dye DB

Dyes have molecules that absorb light with wavelengths in the visible spectra. These molecules provide color to materials and liquids. Organic dyes are particularly important because could come from natural sources and be environmentally friendly. In particular, dyes are the core component of sensitized solar cells (DSSC). One of the biggest challenges to having efficient DSSC is to find the best dyes that could harvest light in a wide spectrum and absorb lots of photons and donate electrons.

In a recent publication, Prof. Jacqueline Cole (University of Cambridge and Argonne National Laboratory) reported a large organic dye data set. This data set was generated using data mining tools to extract chemical compounds published in the last 30 years in scientific articles, and nearly 140,000 papers. In addition to a large list of chemicals that have optical activity, this data set contains experimental data, such as the first peak of excitation energy and extinction coefficient, which is proportional to the light absorption, also this data set includes theoretical evaluations from quantum chemistry methods.
One of the first approximations to evaluate how easily a molecule could be excited is the energy difference (gap) between the Highest Occupied Molecular Orbital (HOMO) and the Lowest Unoccupied Molecular Orbital (LUMO). This approach is not accurate because in most cases because assumes that the orbitals are fixed and only one electron participates. Other approaches more advanced use time-dependent quantum chemical calculations. Quantum chemical calculations could be computationally expensive, but they are considered state-of-the-art. Some affordable approximations such as semi-empirical quantum chemistry methods could provide quick approximation with moderate computational resources. One disadvantage of such approximations is the accuracy of their predictions, which could lead to wrong results.

In this project, we would analyze Prof. Cole's dataset. We would find relations between experimental and theoretical results. We would find molecules within particular compositions, and find underlying patterns that provide optical activity. Also, we would use unsupervised machine learning, to explore the database without any chemical assumption, and we would compare these chemistry concepts such as electron delocalization and aromaticity. We would apply supervised learning to use this data set to predict molecular properties.

Why is this interesting in an HPC workshop? This data set was produced in one of the largest computing facilities in the US. The techniques used here to describe the datasets are common for other data science projects. We would take advantage of hardware acceleration and we will compare the performance of specialized libraries.


## Loading the dataset

The data set in distributed in a CSV file (spread sheet like). We will use PANDAS package open the data set. See the section [Getting Started](https://github.com/alvarovm/solarcelldata/wiki/Getting-Started). Opening the data set looks like:

```python'
import pandas as pd
df = pd.read_csv('../data/extended_db_Zindo_Nov_2019_V5.csv').fillna(value = 0)
print('Column names: {}'.format(str(df.columns.tolist())))
```

## What are the values in the DyeDB?

The DyeDB data set that we will use in this project is augmented with supplementing calculations.

List of columns:

* 'inchikey' ,  InChIKey is a 27-character alphanumeric string that is used to uniquely identify a chemical compound. 
* 'smi_pre', SMILES representation of molecules as were originally retrieved from the literature.
* 'smi_post', Trimmed SMILES preserving the active center of the molecules found in the literature.
* 'lambda_sTDA (nm)', Wavelength of the first peak in the spectra estimated with the ultrafast method sTDA, in nanometer units.
* 'f1_sTDA', Oscillator strength of the first peak computed with the method sTDA.
* 'lumo_dft', Energy of the lowest unoccupied molecular orbital computed with the density functional method LC-B3LYP/6-31G**
* 'homo_dft', Energy of the highest occupied molecular orbital computed with the density functional method LC-B3LYP/6-31G**
* 'dmom_dft (D)', Dipole moment computed with the density functional method LC-B3LYP/6-31G**
* 'lambda_z (nm)', Wavelength of the first peak in the spectra estimated the semi empirical quantum chemistry method ZINDO, in nanometer units.
* 'f1_z', Oscillator strength of the first peak computed with the ZINDO method.
* 'lumo_z', Energy of the lowest unoccupied molecular orbital computed with the ZINDO method.
* 'homo_z', Energy of the highest occupied molecular orbital computed with the ZINDO method.
* 'dmom_z (D)', Dipole moment computed with the ZINDO method.
* 'lumo_mopac', Energy of the lowest unoccupied molecular orbital computed with the semi empirical quantum chemistry method PM6.
* 'homo_mopac', Energy of the highest occupied molecular orbital computed with the semi empirical quantum chemistry method PM6.
* 'dmom_mopac (D)', Dipole moment computed with the PM6 method.
* 'lambda_tddft (nm)', Wavelength of the first peak in the spectra estimated the method LC-B3LYP/6-31G**,  in nanometer units.
* 'f1_tddft', Oscillator strength of the first peak from the method LC-B3LYP/6-31G**.
* 'lambda_exp_max (nm)', Wavelength of the most intense peak in the experimental spectra found reported in literature, in nanometer units. 
* 'epsilon_exp_max ', Extinction coefficient of the most intense peak in the experimental spectra found reported in literature.
* 'lambda_exp_min (nm)', Wavelength of the first peak in the experimental spectra found reported in literature, in nanometer units.
* 'epsilon_exp_min ', Extinction coefficient of the first peak in the experimental spectra found reported in literature.
* 'solvent', Solvent used to obtain the spectra reported in the literature.

Notice that some values are missing, therefore we load this table using `filna()` and replacing the empty spaces with zero.

## Reference
Beard, E.J., Sivaraman, G., Vázquez-Mayagoitia, Á. et al. Comparative dataset of experimental and computational attributes of UV/vis absorption spectra. Sci Data 6, 307 (2019). [https://doi.org/10.1038/s41597-019-0306-0](https://www.nature.com/articles/s41597-019-0306-0)