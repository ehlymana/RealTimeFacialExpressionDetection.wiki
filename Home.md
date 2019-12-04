# Real-Time Facial Expression Detection

A Python application for training and testing a neural network for detecting facial expressions in real-time.

For the purpose of training the neural network, the **AM-FED+** dataset is used. This dataset contains hundreds of labeled (and unlabeled) videos with extracted landmark points (manually or by using the `openface` package) and labelled according to the facial expressions shown in representative video frames.

## Data Transformation

The first step is transforming the data in the dataset so that it can be fed to the neural network. Two different approaches are used:

1. Using the still frame images as input data for the neural network;

2. Using the landmark points as input data for the neural network.

The first approach is convenient for both the labeled and unlabeled images, due to the fact that image frames can easily be extracted from all videos, labeled or not.

The second approach is not as simple, due to the fact that `openface` landmarks for representative video frames are a part of the dataset only for the labeled images, and need to be manually created for the unlabeled images.

### Extracting representative video frames

The labels for each video define only several relevant video frames (timestamps) with characteristic facial expression change. Therefore, instead of extracting hundreds of frames from labelled videos, only the characteristic timestamps are used as the points of image extraction. The images are extracted by using the `opencv` and `moviepy` libraries.

### Extracting labels

The labels for each video are located in separate CSV files. This data is extracted into a variable, and the contents of the variable after processing all videos are written to a new CSV file. This makes it easier to process the data later and feed it to the neural network.

### Extracting landmarks

### Defining landmarks for unlabeled videos

## Defining and training the neural network

## Testing the neural network on still images

## Testing the neural network on webcamera videos in real-time

## Testing the neural network on NVIDIA Jetson

