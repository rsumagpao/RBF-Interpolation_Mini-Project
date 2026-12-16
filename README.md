# RBF Interpolation for Bathymetric Surface Reconstruction and Water Volume Estimation of Lake Panlabuhan, Agusan
Marsh
## Project Description
This project evaluates four Radial Basis Function (RBF) interpolation kernels—Linear, Cubic, Thin Plate Spline, and Multiquadric—for reconstructing the bathymetric surface of Lake Panlabuhan, Agusan Marsh, Philippines. Bathymetric observations extracted from the GLOBathy dataset is used, then the geographic coordinates are transformed into WGS 84 / UTM Zone 51N (EPSG:32651) to provide spatial coordinates in meters for interpolation. A Triangulated Irregular Network (TIN) using linear interpolation is also implemented as a baseline method.

## Requirements
The project uses Python and the following libraries:

Data extraction:
- Earth Engine API
- geemap
- PyProj

RBF Interpolation:
- NumPy
- Pandas
- SciPy
- Matplotlib
- Scikit-learn

## Dataset
The bathymetric observations are extracted from the GLOBathy dataset using Google Earth Engine. The extracted dataset is stored in the data folder with the filename:

`agusan_lake_globathy.csv`

## How to Run
1. Open  `02_rbf_interpolation.ipynb` using Jupyter Notebook, JupyterLab, or Google Colab.
2. Ensure that the dataset is located in the specified data folder.
3. Install the required dependencies using `Requirements.txt`.
4. Run all notebook cells sequentially.

## Experimental Configuration
The following parameters are used in the interpolation experiments:
- Training proportion: 20%
- Testing proportion: 80%
- Random state: 42
- RBF regularization parameter: 1e-5
- Evaluation grid resolution: 100 × 100
- Spatial cross-validation: 5 folds
- Spatial block size: 100 meters
- MQ epsilon candidates: 15 logarithmically spaced values from 1 to 100

The dataset is divided into training and testing subsets. Spatially grouped 5-fold cross-validation is performed using only the training observations. Observations within the same spatial block are assigned to the same fold.

For the Multiquadric kernel, the epsilon parameter is tuned separately within each cross-validation fold using the fold-training observations.

The held-out testing subset is reserved for final model evaluation and is not used for kernel selection or parameter tuning.

## Interpolation Methods
### Radial Basis Function (RBF)
The four RBF kernels are evaluated:
- Linear
- Cubic
- Thin Plate Spline (TPS)
- Multiquadric (MQ)

### TIN Baseline
A Triangulated Irregular Network (TIN) using Delaunay triangulation and linear interpolation is implemented as a baseline for comparison with the RBF methods.

## Evaluation Metrics
The following are used in the evaluation of interpolation methods:
- Root Mean Square Error (RMSE)
- Total Variation (TV) Roughness (Schall, 2022)
- Relative Volume Error

The best-performing RBF kernel is selected based on the lowest mean spatial cross-validation RMSE. The held-out testing set is used only for final evaluation.

## Water Volume Estimation
Water volume is estimated numerically using the two-dimensional composite trapezoidal rule

The reference volume is calculated using the full dataset (training + test sets). It serves as a computational reference for comparing the estimated volumes and does not represent an independently measured actual lake volume.

A lake-domain mask is applied during numerical integration to restrict the volume calculation to the study area.


All experimental parameters, data processing procedures, interpolation methods, and evaluation calculations are documented in the notebook.
