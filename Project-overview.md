* The directory [correlators](../blob/master/correlators/) contains all the data in form of HDF5 files.

* This data is loaded into numpy arrays using the [load_data.py](../blob/master/load_data.py) script. This script
returns the data for each correlation function in the format (T_src, config, Delta T).

* The [autofit.py](../blob/master/autofit.py) script takes this raw data and generates a class object which
computes and stores statistical information about the data as attributes. Then for
each type of correlation function, it performs several fits over various fit ranges
and determines a best fit interval and stores it in a dictionary. This dictionary is
then stored as a pickle file in [best_fits_sm(True/False).p](../blob/master/pickles/) corresponding to
use of point-like or smeared source data. 

* The script [correlation_functions.py](../blob/master/correlation_functions.py) also loads the raw data and performs single
fits for all correlation functions with the choice of fit interval available in 
best_fits_sm(True/False).p](../blob/master/pickles/). This skips the time taken in finding the best
fit ranges, and easily makes these correlation functions available for secondary
analysis as class objects which have already been fitted for primary observables
(for examples masses of mesons from their two-point functions etc.)

* The script [analysis.py](../blob/master/analysis.py) uses 
[correlation_functions.py](../blob/master/correlation_functions.py) to load all the prepped
correlation functions to perform combined fits of the point-like and smeared
data together over various fit ranges to find the best fit range (of the C_Kpi
correlation function - from where we wish to extract the Kpi composite energy
and hence compute the scattering length). It stores the best fit ranges chosen
into [fit_intervals.p](pickles/fit_intervals.p) and also saves the pandas DataFrames containing
information on all the fits attempted in [pt_sm_df.p](../blob/master/pickles/pt_sm_df.p). It also saves
some information on these DataFrames in dictionaries in [pt_sm_dicts.p](../blob/master/pickles/pt_sm_dicts.p).
This is so that this information can be reloaded easily later without having
to rerun the several fit routines. The plots are made available in the [plots](../blob/master/plots/)
folder by running this script.

* The script [run_through.py](../blob/master/run_through.py) uses all the pre-computed pickles to recreate the
class objects for the combined fits, which have the final information on the
computed scattering length, other observables, and errors. The combined fit
class objects are called `pt_sm_corrI12` and `pt_sm_corrI32`. Details on the various
objects available for closer inspection after running this script is described
in the page on correlation functions.

* The scripts [errors.py](../blob/master/errors.py) and [error_support.py](../blob/master/error_support.py)
contain functions and data from various references for estimating the systematic errors on the final
value of the scattering length in each isospin channel. The errors are directly available as the dictionaries
`errors` and `errors_pc` (percentage errors) once [run_through.py](../blob/master/run_through.py) is executed.

* [ATW_study.py](../blob/master/ATW_study.py) runs a study on the sensitivity of the results to accounting for
around-the-world (ATW) terms in the spectral decomposition of the correlation functions. It generates several
plots which describe the time-dependent contributions of these ATW terms and their effect on the value of E_{K\pi}
and hence the scattering length.

A detailed explanation of the class object that stores correlation function data and processes it is given in 
[correlation functions](https://github.com/rajnandinimukherjee/kpi-scattering/wiki/Correlation-Functions).
