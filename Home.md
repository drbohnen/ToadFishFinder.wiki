# **Welcome to the ToadFishFinder wiki!**

### Installation:
Place the ToadFishFinder folder in your MATLAB path

Install the ResNET50 model in MATLAB: 

-> In MATLAB, try opening the Add-Ons Explorer (in the home tab of the tool strip) -> In the Add-Ons Explorer, search for "reset-50". -> Open the "Deep Learning Toolbox Model for ResNet-50 Network" page in the search results. -> Click the Install button.

System Requirements:
The code is developed assuming the user has a multi-core CPU and CUDA-enabled NVIDIA GPU (i.e., a modern workstation running Windows v10/11 or Linux). It will run just fine -- although more slowly -- on Windows or Linux machines without GPUs or an OSX computer (where NVIDIA GPUs are not supported); lines of code where GPUArrays are called and would simply need to be commented out.  

The code has been developed and tested on MATLAB 2022a,b on Windows 11, Redhat Linux 8 and OSX v12 Monterey MATLAB Toolbox Requirements: Statistics and Machine Learning, Signal Processing, Deep Learning.

***

### Running ToadFishFinder

1. Load a sample of passive acoustic data, apply pressure corrections and resample at 24,000 Hz. One would typically feed in a few minutes of data at a time.

    `[y,fs]=audioread('201351190.170418174002.wav');  % soundtrap data sampled at 96 kHz. `

    `y=y(6*fs:126*fs); % trim off calibration pulse at the start of the file and read 120 seconds. `

    `gain=172.2; y=(y-mean(y))*(10^(gain/20));  % apply calibration to uPa `

    `y=resample(y,1,4);  % resample to 24kHz, with anti-alias filter and correct for filter delay. `


    {Note that if your original sample rate is not an easy multiple of 24,000, use the MATLAB rat 
     function to determine by what factor 'p' to first upsample the data, before applying an 
     anti-aliasing filter and downsampling by 'q'. For example, if you collected data at 50,000 Hz.  
     [p,q] = rat(24000/50000); y = resample(y,p,q) } 


2. Call the software. 

 `load tfClassifier_v4.mat % load the classifier model`  

`[predictedLabels, DetTime, Bcount, Ocount]=tfDeepCatalogger(y,'BB','201351190.170418174002.wav', 'd_test', classifier,220, 120, 'none',[2017,4,21,17,40,00])`

y is the 24 kHz data, 'BB' is the site name text string, '201351190.170418174002.wav' is the file name used as a File ID, 'd_test' is the directory where images and detection tables will be written, the weights of 1 will be applied to kernels with frequencies 220 +/-120, which spans the full range considered (i.e., no weighting is used), and [2017,4,21,17,40,00] is the UTC start time of the data segment y. 

The following directories are written: 

![image](https://github.com/drbohnen/ToadFishFinder/assets/56642536/ed6cf89e-c73a-4692-9c3d-682d05838644)

In this example, there were 151 candidate signals.  The classifier classes 117 as boatwhistles and 34 as other. 

### Function Help

[predictedLabels, DetTime, Bcount, Ocount]= ...tfDeepCatalogger(v24,station,fileID,rootdir,classifier,predffreq,predffreq_uncert,deleteflag,fstartdatetime) 

**INPUT**

**v24** is a pressure-corrected waveform sampled at 24kHz unfiltered  

 **station** is a character string with the name of the station or site e.g., 'CB'

**fileID** is a character string with ID for recording.  If feeding in 2 min files, you might use the file name from which the data were extracted 

**rootdir** is the output directory for 'bwhistle' and 'other' spectrograms:  e.g., 'detectionfolder' 

**classifier** is the name of the classification object (pre-loaded into workspace) 

**deleteflag** can be'bwhistle', 'other', 'all', 'none' - specify which spectrograms NOT to keep for review.  So, 'none' keeps everything.     

**predffreq** and **predffreq_uncert** are estimates of the fundamental frequency and the +/- range (Hz) over which you want to apply a weight of 1 to the kernel cross correlations.  Units of Hz.   To apply w = 1 to all kernel frequencies, use the center frequency of 220 and range of 150.  The lower cutoff predffreq-predffreq_uncert and highcutoff = predffreq+predffreq_uncert; 


**OUTPUT**

**predictedLabels** are the labels returned for each detection considered (n candidate calls long) 

**DetTime** are the event times in seconds since the beginning of the data segment v24  (n long)  

**Bcount** is the total number of boatwhistle calls classed 

**Ocount** is the total number of other signals classed 

> Note that the frequency range, sweep and standard deviation (width) of kernels, as well as the detection threshold can be edited in the code.  The default hardwired values have been judged appropriate base on work in Chesapeake Bay and Pamlico Sound. They are:  

    > s=10;    % standard deviation of harmonic (Hz) width 
    > sweep=3; % sweep applied to F1 harmonic (Hz)  
    > Frange=[100 339];   % min and the max range of the first harmonic to be considered.  
    > thres=0.25;         % detection threshold for peak detection 

***

### Making a wrapper 
Most users will what to make a wrapper script to feed data into the tfDeepCataloggerfunction.  As everyone organizes their data somewhat differently, I have not included a wrapper here.  But if you'd like an example, feel free to reach out:
drbohnen [AT] ncsu.edu 

***

### Other codes provided 
The function **tfLabler.m** can be used to label/generate new training data.  

The script **tfDeepToadTraining.m** can be used to retrain the model, or train a new model with additional site-specific labeled data.
 
The script **tfTSNE.m** will perform a TSNE visualization of the labeled data based on RESNET-50 Activations. 

### A bit about how it works

Candidate signals are identified by matching a suite of harmonic kernels using spectrogram cross-correlation (modified after Ricci et al., 2017 PlosOne).  Frequency-reassigned spectrogram images are then generated for each detection and fed into a pre-trained convolutional neural network (CNN). The activations from a fully connected layer within that network are used as features in a support vector machine (SVM) classifier, which identifies signals as belonging to a ‘boatwhistle’ or ‘other’ class.   

**Detection Stage**

For boatwhistle detection, spectrograms are created for each data segment using windows of 4096 points with 80% overlap, resulting in a time step ΔT = 34.1  msec. Each window is zero-padded to give a frequency resolution of Δf = 2.94 Hz. Following Ricci et al. (2017, PlosOne) the mean spectrum is removed from the spectrogram image.  In the ToadFishFinder software additional percussive filter is applied to suppress impulsive broadband signals (e.g., toadfish grunts, other fish sounds, and invertebrate noise) and emphasize harmonic tones.
The idealized boatwhistle kernel is 240 ms in duration and designed to mimic the two lowest-frequency harmonic bands of the signal. 


To capture variability in the boatwhistle frequency, which varies strongly with water temperature (Fine, 1978; Ricci et al., 2017), a suite of kernels is constructed with different fundamental frequencies. Each kernel, representing a specific harmonic frequency, is cross-correlated with the data spectrogram, returning a set of normalized (±1) correlation coefficients at each lag time. The detection score at a given time is the maximum correlation returned between the suite of kernels and the data spectrogram. A peak detection algorithm is then applied to the score time series, and peak scores exceeding a threshold value are returned as detections. By default, the score threshold for detection is set to 0.25, which by design tends to over-detect the true number of boatwhistles. The time and score of the detection, along with the fundamental frequency of the best-correlated kernel, are recorded. These candidate boatwhistles are passed to the feature extraction and classification stages. 


The ToadFishFinder software includes an option to down-weight the correlation scores for kernel frequencies outside a user-defined frequency range (as you might be able to exclude some frequencies given the correlation with water temperature). Correlation scores for kernels within this range are assigned a weight of 1, and weights fall exponentially to ⅓ for kernel frequencies 50 Hz above or below these limits.   The local relationship between boatwhistle frequency and water temperature should be estimated first by running the detector without any weights applied.  Then, when weights are applied, the range of the kernels receiving full weight should be set much larger than the confidence interval of the prediction. 

![image](https://github.com/drbohnen/ToadFishFinder/assets/56642536/5e94ac06-2a2b-4d71-9be2-3c49a2313387)

Above: Spectrogram cross-correlation workflow applied to different acoustic scenes observed with Pamlico Sound NC.  The panels on the left and center depicted boatwhistle activity in the spring and summer months, with harmonic frequencies of ~200 and ~300 Hz, respectively.  The right panel shows a data segment dominated by harmonic vessel noise, exhibiting a high correlation value with the kernels. a) Spectrogram processed with background subtraction.  b) Spectrogram with an additional percussive filter applied.  Black crosses identify the lowest two harmonics associated with the candidate detections.  c) correlation between data spectrograms and kernels with different fundamental frequencies at each time step. The y-axis represents the fundamental frequency of the kernel. In this example, no weights have been applied. d) Detection score as a function of time. The score is calculated from the maximum correlation of the data spectrogram and the suite of kernels (i.e., the max in each column of the matrix shown in c).  Circles identify peaks (detection times) exceeding a threshold correlation score of 0.25.   e) correlations as a function of kernel frequency at times when detections are declared.  The frequency exhibiting the maximum correlation is retained as the fundamental frequency of the candidate call.  Each detection is colored individually. 
 
**Feature Extraction and Classification Stages**

For each detection, an 850-ms-duration sample, beginning 400 ms before and extending 450 ms after the detection time, is extracted from the unfiltered waveform data.  A spectrogram is made using time-frequency reassignment. The frequency range of the spectrogram image is set to between 0 and 1200 Hz, and the amplitude information is rescaled based on the peak spectral amplitude in this range at the time of detection.  Each spectrogram is converted to an RGB image and resized to 224-by-224 pixels. A suite of features is extracted automatically using the activations from ResNet-50’s deep, fully connected layer fc1000, located just before its classification layer.  Based on these activations, a one vs. all support vector machine (SVM) classifier is then used to differentiate ‘boatwhistles’ from ‘other’ signals.  

![image](https://github.com/drbohnen/ToadFishFinder/assets/56642536/890fefad-8d8c-47e3-9798-b78b8f497c48)

Above: Feature extraction and classification workflows as applied to the same data segments in Figure 4. An 850-ms long data segment (boxes) is extracted from the unfiltered waveform around each detection to form a frequency-reassigned spectrogram image.  These images are fed into ResNet-50 CNN, and activations from the fully connected layer (fc1000) are used as a feature vector for each detected signal.  SVM classifier is used to classify the detections based on the layer activations.