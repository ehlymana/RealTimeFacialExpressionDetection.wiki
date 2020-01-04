# Real-Time Facial Expression Detection

A Python application for training and testing a neural network for detecting facial expressions in real-time.

For the purpose of training the neural network, the **AM-FED+** dataset is used. This dataset contains hundreds of labeled (and unlabeled) videos with extracted landmark points (manually or by using the `openface` package) and labelled according to the facial expressions shown in representative video frames.

## Data Transformation

The first step is transforming the data in the dataset so that it can be fed to the neural network. Two different approaches are used:

1. Using the still frame images as input data for the neural network;

2. Using the facial landmark points as input data for the neural network.

Which approach will yield better results remains to be seen after feeding the neural network with the extracted data and analyzing the achieved rate of success.

### Extracting representative video frames

The labels for each video define only several relevant video frames (timestamps) with characteristic facial expression change. Therefore, instead of extracting hundreds of frames from labelled videos, only the characteristic timestamps are used as the points of image extraction. The images are extracted by using the `opencv` and `moviepy` libraries.

### Extracting labels

The labels for each video are located in separate CSV files. This data is extracted into a variable, and the contents of the variable after processing all videos are written to a new CSV file. This makes it easier to process the data later and feed it to the neural network as the expected output.

### Extracting landmarks

In order to extract the facial landmark points (68 different locations on the image), the `dlib´package is used, as well as the *shape_predictor_68_face_landmarks* shape predictor that can be downloaded from the ([**TensorFace** GitHub page](https://github.com/AKSHAYUBHAT/TensorFace/blob/master/openface/models/dlib/shape_predictor_68_face_landmarks.dat)). The facial landmark points are written to a CSV file, from which they can be easily extracted and fed to the neural network as the expected input.

## Defining and training the neural network

## Testing the neural network on still images

## Testing the neural network on webcamera videos in real-time

## Testing the neural network on NVIDIA Jetson

