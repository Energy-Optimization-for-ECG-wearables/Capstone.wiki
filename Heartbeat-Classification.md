# Different classification for heartbeats

<img src="https://github.com/Energy-Optimization-for-ECG-wearables/Capstone/assets/27565752/7ef89584-787c-45cf-b6de-741277187ad7" alt="heartbeat classification" width="500" height="500">

The above image shows the 5 heartbeat categories which we need to perform our final prediction.
Each beat is annotated by at least two cardiologists. We use annotations in this dataset to create five different beat categories in accordance with Association for the Advancement of Medical Instrumentation (AAMI) EC57 standard

# Data repository
Possible data sources include PhysioNet MIT-BIH Arrhythmia and PTB Diagnostic ECG Databases as data source for labeled ECG records.

# Pre-processing
Pre-processing ECG signals for extracting heartbeats.

The steps used for extracting beats from an ECG signal are as follows (see Fig. 1):
1) Splitting the continuous ECG signal to 10s windows and select a 10s window from an ECG signal.
2) Normalizing the amplitude values to the range of between zero and one.
3) Finding the set of all local maximums based on zero crossings of the first derivative.
4) Finding the set of ECG R-peak candidates by applying a threshold of 0.9 on the normalized value of the local maximums.
5) Finding the median of R-R time intervals as the nominal heartbeat period of that window (T).
6) For each R-peak, select a signal part with the length equal to 1.2T.
7) Padding each selected part with zeros to make its length equal to a predefined fixed length.

The suggested beat extraction method is simple and effective in extracting R-R intervals from signals with different morphologies. For example, we have not used any form of filtering or any processing that makes any assumption about the signal morphology or spectrum. Additionally, all the extracted beats have identical lengths which is essential for being used as inputs to the subsequent processing parts. (Kachuee et al., 2018)

# Architecture of the neural network
<img src="https://github.com/Energy-Optimization-for-ECG-wearables/Capstone/assets/27565752/907c674a-ecc4-4103-a4ea-42d4e5d1e665" alt="" width="500" height="800">

