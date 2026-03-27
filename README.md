This is a summary of the development of a pipeline that detects P300. The objective was to 
differentiate between “recognized” and “not-recognized” trials using a combination of 
spatial filtering and classification. 
1. Synthetic data generation 
To validate the pipeline, we first simulated a 14-channel EEG dataset on a standard 10-20 
montages. The simulation design incorporated realistic neurophysiological artifacts: 
 - Signal (P300): A Gaussian bump cantered at 350 ms with a 100 ms FWHM. To 
simulate biological variability, a temporal jitter of 20 ms was applied. 
 - Spatial Distribution: The P300 amplitude was weighted spatially, peaking at the Pz 
(parietal) electrode and tapering toward frontal and occipital sites.
 - Noise Profile: Background activity consisted of 1/f pink noise and a 10 Hz Alpha 
oscillation (2-8 microvolts). 
2. Feature engineering & spatial filtering 
We employed xDAWN spatial filtering (Rivet et al., 2009) to compress the 14-channel input 
into a reduced set of 3 components that maximize the Signal-to-Signal-plus-Noise Ratio 
(SSNR). 
 - Dimensionality Reduction: The algorithm isolates the evoked P300 response while 
suppressing background alpha and 1/f noise. 
 - Feature Extraction: For each trial, we extracted the mean amplitude within the 250
500 ms window across the top xDAWN components. 
 - Output: This transformed our raw data into a compact feature matrix of shape 
number of trials X xDAWN components, making it suitable for standard machine 
learning classifiers. 
3. Classification & validation 
We implemented a Linear Discriminant Analysis (LDA) classifier within a structured pipeline. 
 - Preprocessing: Data was normalized using to ensure all components contributed 
equally to the decision boundary. 
 - Model: LDA was selected for its efficiency and low risk of overfitting on small feature 
sets. 
 - Validation Strategy: We utilized stratified 5-Fold Cross-Validation. 
