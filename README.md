Project Title:  CNN Model for Image Classification 

Problem Statement

A horticulture company wants to automate flower identification using deep learning. Build a CNN model to classify flower images into one of the five categories. 
Dataset link: Flower Dataset

Load Dataset: 


dataset_url = "https://storage.googleapis.com/download.tensorflow.org/example_images/flower_photos.tgz"
data_dir = tf.keras.utils.get_file(
    "flower_photos",
    origin=dataset_url,
    untar=True
)
print("Dataset location:", data_dir)


Assignment Tasks

Task 1 – Load the image dataset, preprocess images (resize and normalize), and split the data into training and validation sets. 


Task 2—Build a Convolutional Neural Network (CNN) using Keras with appropriate layers such as Convolution, ReLU, Pooling, Flatten, and Fully Connected layers. 


Task 3 – Compile and train the CNN model using a suitable optimizer, loss function, and evaluation metrics.


Task 4—Evaluate the trained model using appropriate performance metrics and test it on sample images.


Task 5 – Analyze the model's performance using training/validation curves, discuss the results, and suggest possible improvements.


