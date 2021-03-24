The dataset contains 155 FHR recordings in which a reference baseline, accelerations and decelerations have been annotated by expert consensus. 66 FHR recordings with a shared expert analysis have been included in a training dataset, and 90 other FHR recordings with a non-shared expert analysis have been included in an evaluation dataset. 

Researchers wishing to evaluate their automatic analysis method should submit their results for comparison with the expert consensus. 

The dataset also contains the results produced by 12 re-coded automatic analysis methods from the literature.

Main information are published in :

[1] Boudet, S., Houzé de l’Aulnoit, A., Demailly, R., Delgranche, A., Peyrodie, L., Beuscart, R., Houzé de l’Aulnoit,D. - Fetal heart rate signal dataset for training morphological analysis methods and evaluating them against an expert consensus. Preprints pp. Submitted to data in brief,2019, DOI:10.20944/preprints201907.0039.v1 [Download on researchgate](https://www.researchgate.net/publication/334164380_Fetal_Heart_Rate_Signal_Dataset_for_Training_Morphological_Analysis_Methods_and_Evaluating_them_Against_an_Expert_Consensus)

# Data Format 
The FHR recordings are stored as binary .fhr files. The signals were sampled at 4 Hz and stored in the following format. For each sample, a uint32 serves as the UNIX timestamp for the beginning of the recording. Next, a uint16 corresponds to the FHR from the first sensor (multiplied by 4), a uint16 for the FHR signal from the second sensor (multiplied by 4) (unused here), a uint8 for the TOCO signal (multiplied by 2), and a uint8 reserved to store signal quality (unused here). The FHR signal is set to 0 when it is missing. The .fhr files can be opened with the fhropen.m function in MATLAB.

Standard preprocessing can be applied by using the fhrpreprocess.m function in MATLAB. This consists in mremoving aberrant samples, and generating a linear interpolation of any missing parts.

Expert analyses are stored as exper-tAnalyses.mat MATLAB files. The file contains a table called “data”. Each element of this table corre-sponds to a recording on which information are stored, as follows:
* `filename`: the name of the file.
* `baseline`: the baseline signal, sampled at 4 Hz.
* `accelerations`: a 2 x n table that stores the be-ginning and end of each acceleration (in minutes).
* `decelerations`: the same information for decelerations.
* `overshoots`: the same information for overshoots (Are excluded from evaluation; see [2])
* `unreliableSignal`: periods of maternal heart rate or too much missing signal preventing good analysis (excluded from evaluation)
* `notToAnalyse`: periods not to be analyzed due to insufficient signal before or after for baseline positioning
* `trainingData`: a Boolean set to 1 if the record-ing is part of the training dataset and 0 if it is part of the evaluation dataset.

The baseline, accelerations, decelerations, and over-shoots are not publicly shared for the recordings in the evaluation dataset to avoid any training on those data.

Those files are also available on WFDB format on the physionet page.

The dataset contains also analyses of 12 re-coded AAMs, which are stored in .mat files. These files have the same format as the expert analyses, except that they only contain the filename, baseline, acceleration and deceleration variables. Table 1 gives the file names for the analyses of each of the 12 AAMs. Although each AAM provides a specific baseline, only some provide an algorithm for A/D detection (corresponding to *_orig.mat files). A standard method for A/D detection [2] has also been applied to all baseline methods (corresponding to *_std.mat files). 


| Filename      | Method        | 
| ------------- |:-------------:|
| A_std.mat     | Ayres de Campos et al. (2000) [3] | 
| C_orig.mat/ C_std.mat    | Cazares et al. (2002) [4] | 
| H_std.mat     | Houzé et al. (1990) [5] | 
| J_orig.mat / J_std.mat    | Jimenez et al. (2002) [6] | 
| L_std.mat     | Lu et Wei (2012) [7] | 
| MD_std.mat     | Maeda et al. (2012) [8] | 
| MT_orig.mat / MT_std.mat    | Mantel et al. (1990) [9,10] | 
| MG_std.mat    | Mongelli et al. (1997) [11] | 
| P_std.mat    | Pardey et al. (2002) [12] | 
| T_orig.mat / T_std.mat   | Taylor et al. (2000) [13] | 
| W_std.mat    | Wróbel et al. (2013) [14] | 
| WMFB_orig.mat    | Boudet et al. (2020) [15] |

_Table 1 The files for the 12 Automated Analyses Methods_

# References
[1] Boudet, S., Houzé de l’Aulnoit, A., Demailly, R., Delgranche, A., Peyrodie, L., Beuscart, R., Houzé de l’Aulnoit,D. - Fetal heart rate signal dataset for training morphological analysis methods and evaluating them against an expert consensus. Preprints pp. Submitted to data in brief,2019, DOI:10.20944/preprints201907.0039.v1

[2]	A. Houzé de l’Aulnoit, S. Boudet, R. Demailly, A. Delgranche, M. Génin, L. Peyrodie, R. Beuscart, D. Houzé de l’Aulnoit, Automated fetal heart rate analysis for baseline determination and acceleration/deceleration detection: A comparison of 11 methods versus expert consensus, Biomed. Signal Pro-cess. Control. 49 (2019) 113–123.

[3]	D. Ayres-de Campos, J. Bernardes, A. Garrido, J. Marques-de-Sá, L. Pereira-Leite, SisPorto 2.0: a program for automated analysis of cardiotocograms, J. Matern. Fetal Med. 9 (2000) 311–318. doi:10.1002/1520-6661(200009/10)9:5<311::AID-MFM12>3.0.CO;2-9.

[4]	S.M. Cazares, Automated identification of abnormal patterns in the intra-partum cardiotocogram, University of Oxford, 2002.

[5]	D. Houzé de l’Aulnoit, R. Beuscart, G. Brabant, L. Corette, M. Delcroix, Real-time analysis of the fetal heart rate, in: IEEE, 1990: pp. 1994–1995. doi:10.1109/IEMBS.1990.692125.

[6]	L. Jimenez, R. Gonzalez, M. Gaitan, S. Carrasco, C. Vargas, Computerized algorithm for baseline estimation of fetal heart rate, in: IEEE, 2002: pp. 477–480. doi:10.1109/CIC.2002.1166813.

[7]	Y. Lu, S. Wei, Nonlinear baseline estimation of FHR signal using empirical mode decomposition, in: IEEE, 2012: pp. 1645–1649. doi:10.1109/ICoSP.2012.6491896.

[8]	K. Maeda, M. Utsu, Y. Noguchi, F. Matsumoto, T. Nagasawa, Central Computerized Automatic Fetal Heart Rate Diagnosis with a Rapid and Di-rect Alarm System, Open Med. Devices J. 4 (2012) 28–33. doi:10.2174/1875181401204010028.

[9]	R. Mantel, H.P. van Geijn, F.J. Caron, J.M. Swartjes, E.E. van Woerden, H.W. Jongsma, Computer analysis of antepartum fetal heart rate: 1. Baseline de-termination, Int. J. Biomed. Comput. 25 (1990) 261–272. doi:https://doi.org/10.1016/0020-7101(90)90030-X.

[10]	R. Mantel, H.P. van Geijn, F.J. Caron, J.M. Swartjes, E.E. van Woerden, H.W. Jongsma, Computer analysis of antepartum fetal heart rate: 2. Detection of accelerations and decelerations, Int. J. Biomed. Comput. 25 (1990) 273–286. doi:https://doi.org/10.1016/0020-7101(90)90031-O.

[11]	M. Mongelli, R. Dawkins, T. Chung, D. Sahota, J.A. Spencer, A.M. Chang, Computerised estimation of the baseline fetal heart rate in labour: the low frequency line, Br. J. Obstet. Gynaecol. 104 (1997) 1128–1133. doi:https://doi.org/10.1111/j.1471-0528.1997.tb10935.x.

[12]	J. Pardey, M. Moulden, C.W.G. Redman, A computer system for the numer-ical analysis of nonstress tests, Am. J. Obstet. Gynecol. 186 (2002) 1095–1103. doi:https://doi.org/10.1067/mob.2002.122447.

[13]	G.M. Taylor, G.J. Mires, E.W. Abel, S. Tsantis, T. Farrell, P.F. Chien, Y. Liu, The development and validation of an algorithm for real-time computerised fe-tal heart rate monitoring in labour, BJOG Int. J. Obstet. Gynaecol. 107 (2000) 1130–1137. doi:https://doi.org/10.1111/j.1471-0528.2000.tb11112.x.

[14]	J. Wróbel, K. Horoba, T. Pander, J. Jeżewski, R. Czabański, Improving fetal heart rate signal interpretation by application of myriad filtering, Biocybern. Biomed. Eng. 33 (2013) 211–221. doi:10.1016/j.bbe.2013.09.004.Ayres-de-Campos, C.Y. Spong, E. Chandraharan, FIGO consensus guidelines on in-trapartum fetal monitoring: Cardiotocography, Int. J. Gynecol. Obstet. 131 (2015) 13–24. 








