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

Here, all convolution layers are applying 1-D convolution through time and each have 32 kernels of size 5. We also use max pooling of size 5 and stride 2 in all pooling layers. The predictor network consists of five residual blocks followed by two fully-connected layers with 32 neurons each and a softmax layer to predict output class probabilities. Each residual block contains two convolutional layers, two ReLU nonlinearities [19], a residual skip connection [20], and a pooling layer. In total, the resulting network is a deep network consisting of 13 weight layers.

# Transfer Learning for other tasks such as MI Prediction
After training the network as shown above, we use the output activations of the very last convolution layer as a representation of input beats. Here, we use this representation as input to a two layer fully-connected network with 32 neurons at each layer to predict MI. It is noteworthy to mention that during the training for the MI prediction task, we freeze the weights for all other layers aside from the last two. In other words, we only train the last two network layers and use the learned representation of the above architecture.

