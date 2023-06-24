# Welcome to the ToadFishFinder wiki!

## Background



## Running ToadFishFinder

**The main function is tfDeepCatalogger:**

 [predictedLabels, DetTime, Bcount, Ocount]=tfDeepCatalogger(v24,station,fileID,rootdir,classifier,predffreq,predffreq_uncert,deleteflag,fstartdatetime) 

**INPUT**

>  **v24** is a pressure-corrected waveform sampled at 24kHz unfiltered  

>  **station** is character string with the name of the station or site e.g., 'CB'

>  **fileID** is a character string with ID for recording.  If feeding in 2 min files, you might use the file name from which the data were extracted 

> **rootdir** is the output directory for 'bwhistle' and 'other' spectrograms:  e.g., 'detectionfolder' 

> **classifier** is the name of the classification object (pre-loaded into workspace) 

> **deleteflag** can be'bwhistle', 'other', 'all', 'none' - specify which spectrograms NOT to keep for review.  So, 'none' keeps everything.     


**OUTPUT**

> **predictedLabels** are the labels returned for each detection considered (n candidate calls long) 

> **DetTime** are the event times in seconds since the beginning of the data segment v24  (n long)  

> **Bcount** is the total number of boatwhistle calls classed 

> **Ocount** is the total number of other signals classed 

**USAGE**
 
1. Load a sample of passive acoustic data, apply pressure corrections and resample at 24,000 Hz. One would typically feed in a few minutes of data at a time.

    `[y,fs]=audioread('201351190.170417222002.wav');  % soundtrap data sampled at 96 kHz. `

    `y=y(6*fs:126*fs); % trim off calibration pulse at the start of the file and read 120 seconds. `

    `gain=172.2; y=(y-mean(y))*(10^(gain/20));  % apply calibration to uPa `

    `y=resample(y,1,4);  % resample to 24kHz, with anti-alias filter and correct for filter delay. `


    {Note that if your original sample rate is not an easy multiple of 24,000, use the MATLAB rat 
     function to determine by what factor 'p' to first upsample the data, before applying an 
     anti-aliasing filter and downsampling by 'q'. For example, if you collected data at 50,000 Hz.  
     [p,q] = rat(24000/50000); y = resample(y,p,q) } 



> %[predictedLabels, DetTime, Bcount, Ocount]=tfDeepCatalogger(v24,station,fileID,detectionfolder,classifier,predffreq, predffreq_uncert, deleteflag, fstartdatetime);

[predictedLabels, DetTime, Bcount, Ocount]=tfDeepCatalogger(data24,'DB','      ', 'd_outtest', classifier,220, 240, 'none', [2017,X,X,X,X]);

Note that the frequency range, sweep and standard deviation (width) of  kernels, as well as detection threshold, can be edited in the code 
near line 39. 
 Defaults are: 
> s=10;    % standard deviation of harmonic (Hz) width 
> sweep=3; % sweep applied to F1 harmonic (hz)  
> Frange=[100 339];   % min and max range of the first harmonic 
> thres=0.25;         % detection threshold for peak detection 
> %
% D. Bohnenstiehl 
% Toadfish Finder v.1
% Jan 2023  