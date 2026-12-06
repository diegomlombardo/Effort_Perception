Neural Signatures of Physical Effort Valuation


All raw neuroimaging and behavioral data used in this study are publicly available on Zenodo at https://doi.org/10.5281/zenodo.20265708 and https://zenodo.org/records/24272280

In addition to this dataset, the repository requires the file behavioral_fMRIFD_data.mat containing Perceived Effort  behavioral Scores, framewise displacement (head motion), and behavioral metadata for 44 participants.

The analysis pipeline was first implemented for time-series extraction using Bash scripts and FSL functions within MATLAB and R. It encompasses behavioral data processing, ROI-based fMRI signal extraction, statistical modeling, and figure generation. The workflow begins with data preprocessing and the extraction of region-specific BOLD time series, followed by linear regression analyses with PES as the primary outcome variable. Head motion parameters are included as covariates in all relevant models to control for potential motion-related confounds. Statistical inference is based on permutation testing, with Holm–Bonferroni correction applied to account for multiple comparisons. Partial Spearman correlations are additionally performed to assess the unique contribution of each brain region while controlling for signals from other ROIs and head motion parameters.

Description of the dataset: 

The Effort_Less dataset comprises task-based fMRI and concurrent force measurements acquired during physical effort valuation under two experimental conditions: control (isometric contraction) and ischemic nerve block (INB). The dataset includes 47 participants and provides BOLD time series from 48 cortical regions of interest (ROIs), defined using the Harvard–Oxford atlas, alongside MRI-compatible handgrip force measurements and behavioral measures, including Physical Effort Scale (PES) scores. Functional MRI data were preprocessed using FSL, including motion correction, spatial smoothing, registration to individual T1-weighted anatomical images, and normalization to MNI-152 standard space, followed by ICA-based denoising using the ICA-AROMA/FIX framework with manual component classification (Griffanti et al., 2017). The Harvard–Oxford atlas was registered to each participant's functional data using FLIRT, and mean BOLD signals were extracted from each ROI using FSL's fslmeants function, yielding 184 time points per ROI and condition (TR = 2.5 s). Left and right homologous regions were averaged, and extracted time series were organized in MATLAB (.mat) format. The repository provides both raw ROI BOLD time series and z-scored signals for downstream time-series, connectivity, and statistical analyses. Subject-level quality control was performed to assess data quality and identify motion- and artifact-related issues. All preprocessing and extraction procedures are documented in the accompanying scripts to facilitate transparency and reproducibility.

How to use: 

Download the file “behavioral_fMRIFD_data.mat”, which contains PES scores, head movement data, and the full fMRI BOLD time series in .mat files (data structure explained in the Zenodo repository), from: https://doi.org/10.5281/zenodo.20265708
Then, run the MATLAB scripts from the main (home) directory using the subject-specific fMRI dataset, having the behavioral measures of PES and head motion data already loaded into the workspace

The main regression analyses are implemented in the scripts "RegressionModel_INB_Control_together" table S5, Model_Control_task, and Model_Experimental_task. The first script runs the full multivariate regression framework combining all ROIs and conditions and produces the main brain–behavior association results reported in the manuscript. The control and experimental task scripts apply the same modeling strategy separately for each condition. Statistical significance is assessed using permutation testing and corrected using Holm–Bonferroni procedures.

Effect sizes are computed in the script Effect_sizes using Cohen’s f². This is done by comparing a full model including all ROIs and head motion against reduced models where individual ROI groups are removed. Head motion is always retained in both models to avoid inflation of neural effects due to movement-related variance.

Generalization performance is assessed using leave-one-subject-out cross-validation in the script LOSO_cross_validation. In each iteration, the model is trained on all participants except one and used to predict the left-out participant’s perceived effort score. The procedure provides estimates of predictive accuracy, including Pearson correlation and root mean squared error, as well as variability in regression coefficients across folds.

Force data are processed using the Force_processing script. This script detects peaks and troughs in force signals, computes peak-to-peak differences, and normalizes force values relative to each participant’s maximal voluntary contraction. It also includes subject exclusion criteria, outlier detection, and group comparisons between conditions.

Descriptive statistics and group-level summaries are generated in the Table_S1 script. This script organizes participant information such as age, head motion, perceived effort, muscle strength, and ROI-based brain activity measures, and groups participants according to physical activity level.

How to Use and Reproduce the Analyses

A) Data Download and Organization
To reproduce the analyses, download the behavioral and head-motion data (behavioral_fMRIFD_data.mat) and the processed fMRI ROI time series from Zenodo V1. Complementary unnormalized ROI BOLD time series are available in Zenodo V2.

Extract the downloaded archives and place all MATLAB files and subject-specific data folders in the repository's main directory. Open MATLAB and set this directory as the working directory. Before running the analysis scripts, load the behavioral measures (Physical Effort Scale, PES), head-motion parameters (framewise displacement, FD), and corresponding subject-specific fMRI data into the workspace. The organization of the data and the corresponding variable structures are documented in the Zenodo repository.

B) Main Regression Analyses and Figure Reproduction
The primary brain–behavior analyses are implemented in Model_Experimental_task_Fig3 and Model_Control_task_Fig4, which perform the regression and partial correlation analyses for the ischemic nerve block (INB) and control conditions, respectively. These scripts reproduce the principal statistical results presented in Figures 2 and 3 of the manuscript.

After executing both models, run plot_figs3_4_Main_Manuscript to generate the corresponding figures and calculate the partial correlations reported in Table 1. The combined multivariate regression framework is implemented in RegressionModel_INB_Control_Table_S5, which jointly evaluates ROI contributions across both experimental conditions, reproduces the results reported in Supplementary Table S5, and computes variance inflation factors (VIFs) to assess potential multicollinearity.

Statistical inference relies on permutation testing, with 10,000 iterations where specified, and Holm–Bonferroni correction to account for multiple comparisons. Head motion is included as a covariate in the relevant models.

C) Cross-Validation and Robustness Analyses
The generalization performance of the regression models is evaluated using Figure_S1, which implements leave-one-subject-out (LOSO) cross-validation. At each iteration, the model is trained on all participants except one and used to predict the perceived effort score of the held-out participant. Predictive performance is quantified using Pearson correlation coefficients and root mean squared error (RMSE).

Additional analyses assess the specificity of the brain–behavior associations. Fig_S2 examines whether regional BOLD activity and perceived effort relationships can be explained by actual force production, using permutation-based Spearman correlations with 10,000 iterations and Holm–Bonferroni correction. Fig_S3 performs partial correlation analyses with permutation testing and bootstrap confidence intervals while controlling for force production. Finally, Fig_3_Main_Manuscript_ACC_Vs_PCC investigates the distinct contributions of the anterior cingulate cortex (ACC) and posterior cingulate cortex (PCC) beyond the cingulate cortex Meta-ROI.

D) Effect Size Estimation
Effect sizes are calculated using Effect_sizes, which estimates Cohen's  f2
 by comparing full regression models containing all ROIs against reduced models in which individual ROI groups are successively removed. Head-motion parameters are retained in both full and reduced models to ensure that estimated neural contributions are not inflated by movement-related variance.

E) Force Data Processing
Force measurements acquired using the MRI-compatible handgrip device are processed using Force_processing. The script identifies force peaks and troughs, calculates peak-to-peak differences, and normalizes force measurements relative to each participant's maximal voluntary contraction (MVC). It also implements subject-level exclusion criteria, outlier detection, and statistical comparisons between experimental conditions.

F) Descriptive Statistics
Participant characteristics and group-level descriptive statistics are generated using Table_S1. This script summarizes demographic, behavioral, physiological, and neuroimaging measures, including age, head motion, perceived effort, muscle strength, and ROI-based brain activity. Participants are additionally categorized according to physical activity level to facilitate group-level comparisons.

G) Reproducibility and Data Availability
This repository provides the MATLAB scripts and processed data required to reproduce the principal brain–behavior associations, manuscript figures, and supplementary analyses. The analytical framework combines multivariate regression, partial Spearman correlations, permutation-based statistical inference, multiple-comparison correction, effect-size estimation, and cross-validation. Together, these complementary approaches characterize the relationship between subjective physical effort valuation and regional brain activity while accounting for potential confounding effects of head motion and actual force production.

Author: Diego Lombardo
Université Savoie Mont Blanc

Associated datasets:

Zenodo V1 – Processed fMRI data:
https://doi.org/10.5281/zenodo.20265708

Zenodo V2 – Unnormalized ROI BOLD time series:
https://doi.org/10.5281/zenodo.17238287
