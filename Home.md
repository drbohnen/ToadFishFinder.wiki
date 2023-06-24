# **Welcome to the ToadFishFinder wiki!**

### Installation:
Place the TopadFishFinder folder in your MATLAB path

Install the ResNET50 model in MATLAB: 

-> In MATLAB, try opening the Add-Ons Explorer (in the home tab of the tool strip) -> In the Add-Ons Explorer, search for "reset-50". -> Open the "Deep Learning Toolbox Model for ResNet-50 Network" page in the search results. -> Click the Install button.

System Requirements:
The code is developed assuming the user has a multi-core CPU and CUDA-enabled NVIDIA GPU (i.e., a modern workstation running Windows v10/11 or Linux). It will run just fine -- although more slowly -- on Windows or Linux machines without GPUs or an OSX computer (where NVIDIA GPUs are not supported); lines of code where GPUArrays are called and would simply need to be commented out.  

The code has been developed and tested on MATLAB 2022a,b on Windows 11, Redhat Linux 8 and OSX v12 Monterey MATLAB Toolbox Requirements: Statistics and Machine Learning, Signal Processing, Deep Learning.

### Running ToadFishFinder

1. Load a sample of passive acoustic data, apply pressure corrections and resample at 24,000 Hz. One would typically feed in a few minutes of data at a time.

    `[y,fs]=audioread('201351190.170417222002.wav');  % soundtrap data sampled at 96 kHz. `

    `y=y(6*fs:126*fs); % trim off calibration pulse at the start of the file and read 120 seconds. `

    `gain=172.2; y=(y-mean(y))*(10^(gain/20));  % apply calibration to uPa `

    `y=resample(y,1,4);  % resample to 24kHz, with anti-alias filter and correct for filter delay. `


    {Note that if your original sample rate is not an easy multiple of 24,000, use the MATLAB rat 
     function to determine by what factor 'p' to first upsample the data, before applying an 
     anti-aliasing filter and downsampling by 'q'. For example, if you collected data at 50,000 Hz.  
     [p,q] = rat(24000/50000); y = resample(y,p,q) } 


2. Call the software. 

`[predictedLabels, DetTime, Bcount, Ocount]=tfDeepCatalogger(data24,'DB','      ', 'd_outtest', classifier,220, 240, 'none', [2017,X,X,X,X]);`


**Function Help**

[predictedLabels, DetTime, Bcount, Ocount]= ...tfDeepCatalogger(v24,station,fileID,rootdir,classifier,predffreq,predffreq_uncert,deleteflag,fstartdatetime) 

**INPUT**

>  **v24** is a pressure-corrected waveform sampled at 24kHz unfiltered  

>  **station** is a character string with the name of the station or site e.g., 'CB'

>  **fileID** is a character string with ID for recording.  If feeding in 2 min files, you might use the file name from which the data were extracted 

> **rootdir** is the output directory for 'bwhistle' and 'other' spectrograms:  e.g., 'detectionfolder' 

> **classifier** is the name of the classification object (pre-loaded into workspace) 

> **deleteflag** can be'bwhistle', 'other', 'all', 'none' - specify which spectrograms NOT to keep for review.  So, 'none' keeps everything.     

> **predffreq** and **predffreq_uncert** are estimates of the fundamental frequency and the +/- range (Hz) over which you want to apply a weight of 1 to the kernel cross correlations.  Units of Hz.   To apply w = 1 to all kernel frequencies, use the center frequency of 220 and range of 150.  The lower cutoff predffreq-predffreq_uncert and highcutoff = predffreq+predffreq_uncert; 


**OUTPUT**

> **predictedLabels** are the labels returned for each detection considered (n candidate calls long) 

> **DetTime** are the event times in seconds since the beginning of the data segment v24  (n long)  

> **Bcount** is the total number of boatwhistle calls classed 

> **Ocount** is the total number of other signals classed 

> Note that the frequency range, sweep and standard deviation (width) of kernels, as well as the detection threshold can be edited in the code.  

The default or hardwired, which have been judge appropriate base on work in Chesapeake Bay and Pamlico Sound, are:  

    > s=10;    % standard deviation of harmonic (Hz) width 
    > sweep=3; % sweep applied to F1 harmonic (Hz)  
    > Frange=[100 339];   % min and the max range of the first harmonic to be considered.  
    > thres=0.25;         % detection threshold for peak detection 

### Making a wrapper 
Most users will what to make a wrapper script to feed data into the tfDeepCataloggerfunction.  As everyone organizes their data somewhat differently, I have not included a wrapper here.  But if you'd like an example, feel free to reach out:
drbohnen [AT] ncsu.edu 