# Results of our Latency Compensation Project
We developed a latency simulation framework and latency compensation models, which utilize motion forecasting neural networks to reduce latency artifacts.
With the framework, we evaluated the performance of the models based on a VR motion dataset. Both the training and testing data can be found below as well.

The image below shows two exemplary motion sequences for no latency compensation, and latency compensation with STS-GCN and siMLPe rendered on top of the ground-
truth pose (without latency, transparent). The network was configured with a smaller lag of 120 ms, up to 60 ms jitter, and 20% packet loss. For every method (row), a
red rectangle highlights the most apparent differences, which can be seen for the third frame of each sequence.
<img width="1010" height="818" alt="Error Comparison Different Models" src="https://github.com/user-attachments/assets/c669ff5c-4514-446b-a37e-862741411fdb" />

# Latency Compensation Video Comparison
To analyze the differences in fluidity, we also recorded a video comparison. It also highlights the groundtruth in white, compared to no latency compensation and our two models.
What can be seen is the improvements in accuracy of both models. The STS-GCN however, shows a clear jitter in the motion it creates. Visually, the siMLPe model seems to perform 
the best in comparison.
[![Latency Compensation Comparison](https://img.youtube.com/vi/5XOt3LUyfzg/maxresdefault.jpg)](https://youtu.be/5XOt3LUyfzg)

# Latency Compensation Video Cross Validation
Besides the base evaluation on a test dataset, we also recorded the model performance with out-of-distribution data as a cross validation. 
[![Latency Compensation Crossvalidation](https://img.youtube.com/vi/8sFQEAG3B7U/maxresdefault.jpg)](https://youtu.be/8sFQEAG3B7U)


# Virtual Reality Motion Dataset
The VR Motion Dataset we used for training and testing can be found in the following google drive link:  
[Latency Compensation VR Motion Dataset](https://drive.google.com/drive/folders/1lGwflfAsQydhsdcNpoC2tKGolsYZwjG_?usp=drive_link)

