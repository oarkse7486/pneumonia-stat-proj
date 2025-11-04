# Pneumonia Detection: Statistical Comparison of Grayscale vs Augmented CNN Training

This project investigates whether convolutional neural network (CNN) performance in pneumonia detection differs significantly when trained on grayscale versus augmented chest X-ray images. The dataset used is the Kaggle "chest_xray_pneumonia" dataset available at https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia

Research Question: 
Does a CNN’s ability to predict pneumonia (assessed by accuracy, precision, recall, and AUC) vary to a statistically significant extent when trained on standard chest X-ray images versus augmented chest X-ray images?

Null Hypothesis (H₀):
A model’s ability to predict pneumonia does not differ to a statistically significant extent when trained on augmented chest X-rays and as opposed to when it is trained on grayscale chest X-ray images.

Alternative Hypothesis (H₁):
A model’s ability to predict pneumonia differs to a statistically significant extent when trained on augmented chest X-rays and as opposed to when it is trained on grayscale chest X-ray images.

Steps For Reproduction:
1) Run the peform_data_augmentation_and_experiment.py file under the src directory in 
order to augment the images from the train portion of the Kaggle dataset and run the experiment. Please note that you will need access to a Kaggle API token in order to run this file and access the Kaggle dataset. In the end, you should have augmented images similar to those in the chest_xray_resized.zip file in the data/ folder and csv files similar to those in the data/ folder.

2) Run the perform_model_statistics_analysis.py file under the src directory in order to run the Wilcoxon Signed-Rank test on the metrics (accuracy, precision, recall, and AUC),
compute effect sizes, and run power analysis. In the end, you should have csv files similar to those under the results folder and png files similar to those under the plots folder.

Note: All of these files were produced using Google Colab and were manually put into the folders that they are currently in in the repository. When you attempt to reproduce these results, you may end with a different file directory than the base repository. Also, please bear in mind that the paths used to load files (ex. csvs as Pandas DataFrames) may not be consistent with the file directory structure of the base repository.