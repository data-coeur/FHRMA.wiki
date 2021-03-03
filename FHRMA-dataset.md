The dataset contains 155 FHR recordings in which a reference baseline, accelerations and decelerations have been annotated by expert consensus. 66 FHR recordings with a shared expert analysis have been included in a training dataset, and 90 other FHR recordings with a non-shared expert analysis have been included in an evaluation dataset. 

Researchers wishing to evaluate their automatic analysis method should submit their results for comparison with the expert consensus. 

The dataset also contains the results produced by 11 re-coded automatic analysis methods from the literature.

Main information are published in :
[3] Boudet, S., Houzé de l’Aulnoit, A., Demailly, R., Delgranche, A., Peyrodie, L., Beuscart, R., Houzé de l’Aulnoit,D. - Fetal heart rate signal dataset for training morphological analysis methods and evaluating them against an expert consensus. Preprints pp. Submitted to data in brief,2019, DOI:10.20944/preprints201907.0039.v1 [Download on researchgate](https://www.researchgate.net/publication/334164380_Fetal_Heart_Rate_Signal_Dataset_for_Training_Morphological_Analysis_Methods_and_Evaluating_them_Against_an_Expert_Consensus)

# Data Format 
The FHR recordings are stored as binary .fhr files. The signals were sampled at 4 Hz and stored in the following format. For each sample, a uint32 serves as the UNIX timestamp for the beginning of the recording. Next, a uint16 corresponds to the FHR from the first sensor (multiplied by 4), a uint16 for the FHR signal from the second sensor (multiplied by 4) (unused here), a uint8 for the TOCO signal (multiplied by 2), and a uint8 reserved to store signal quality (unused here). The FHR signal is set to 0 when it is missing. The .fhr files can be opened with the fhropen.m function in MATLAB.

Standard preprocessing can be applied by using the fhrpreprocess.m function in MATLAB. This consists in mremoving aberrant samples, and generating a linear interpolation of any missing parts.

Expert analyses are stored as exper-tAnalyses.mat MATLAB files. The file contains a table called “data”. Each element of this table corre-sponds to a recording on which information are stored, as follows:
* `filename`: the name of the file.
* `baseline`: the baseline signal, sampled at 4 Hz.
* `accelerations`: a 2 x n table that stores the be-ginning and end of each acceleration (in minutes).
* `decelerations`: the same information for decelerations.
* `overshoots`: the same information for overshoots (Are excluded from evaluation; see [1])
* `unreliableSignal`: periods of maternal heart rate or too much missing signal preventing good analysis (excluded from evaluation)
* `notToAnalyse`: periods not to be analyzed due to insufficient signal before or after for baseline positioning
* `trainingData`: a Boolean set to 1 if the record-ing is part of the training dataset and 0 if it is part of the evaluation dataset.

The baseline, accelerations, decelerations, and over-shoots are not publicly shared for the recordings in the evaluation dataset to avoid any training on those data.

Those files are also available on WFDB format on the physionet page.

The dataset contains also analyses of 11 re-coded AAMs, which are stored in .mat files. These files have the same format as the expert analyses, except that they only contain the filename, baseline, acceleration and deceleration variables. Table 1 gives the file names for the analyses of each of the 11 AAMs. Although each AAM provides a specific baseline, only some provide an algorithm for A/D detection (corresponding to *_orig.mat files). A standard method for A/D detection [1] has also been applied to all baseline methods (corresponding to *_std.mat files). 


| Filename      | Method        | 
| ------------- |:-------------:|
| A_std.mat     | Ayres de Campos et al. (2000) [6] | 
| C_orig.mat/ C_std.mat    | Cazares et al. (2002) [7] | 
| H_std.mat     | Houzé et al. (1990) [8] | 
| J_orig.mat / J_std.mat    | Jimenez et al. (2002) [9] | 
| L_std.mat     | Lu et Wei (2012) [10] | 
| MD_std.mat     | Maeda et al. (2012) [11] | 
| MT_orig.mat / MT_std.mat    | Mantel et al. (1990) [12,13] | 
| MG_std.mat    | Mongelli et al. (1997) [14] | 
| P_std.mat    | Pardey et al. (2002) [15] | 
| T_orig.mat / T_std.mat   | Taylor et al. (2000) [16] | 
| W_std.mat    | Wróbel et al. (2013) [17] | 
| WMFB_orig.mat    | Boudet et al. (2020) [] |

[Table caption, The files for the 12 Automated Analyses Methods][section-mmd-tables-table1]




