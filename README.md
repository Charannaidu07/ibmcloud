Project Title
Power System Fault Detection and Classification

Project Overview
This project focuses on the development of a machine learning model to detect and classify different types of faults in a power distribution system. The model is trained on electrical measurement data, such as voltage and current phasors, to distinguish between normal operating conditions and various fault scenarios. The ultimate goal is to provide a reliable and rapid fault identification system to enhance power grid stability and reliability.

Problem Statement
Power grid faults, if not identified and addressed quickly, can lead to severe damage and widespread outages. This project aims to automate the fault identification process by creating a machine learning model that can accurately classify different types of power system faults from electrical measurement data.

Dataset
Source: Kaggle

Link: https://www.kaggle.com/datasets/ziya07/power-system-faults-dataset

Description: The dataset contains voltage and current phasor data for a variety of power system conditions, including normal operation and several fault types (line-to-ground, line-to-line, etc.).

Technology Stack
Language: Python

Libraries: pandas, numpy, scikit-learn, matplotlib

Cloud Platform: IBM Cloud Lite (Mandatory)

IBM Cloud Services: IBM Watson Studio, IBM Watson Machine Learning, Cloud Object Storage

Project Structure
data/: Directory for storing the dataset.

notebooks/: Jupyter notebooks for data exploration, preprocessing, and model training.

src/: Python scripts for a more structured approach to the project.

models/: Directory to save the trained machine learning models.

README.md: This file.

requirements.txt: Lists all Python library dependencies.

Getting Started
Clone the repository:

Bash

git clone https://github.com/your_username/your_repository.git
cd your_repository
Set up a virtual environment and install the required libraries:

Bash

python -m venv venv
source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
pip install -r requirements.txt
Download the dataset from the Kaggle link and place the files in the data/ directory.

Run the Jupyter notebooks in the notebooks/ folder to explore the data and train the models.

Deployment on IBM Cloud
The final model is deployed using IBM Cloud Lite services. The process is as follows:

Create an IBM Cloud account and provision IBM Watson Studio, IBM Watson Machine Learning, and Cloud Object Storage services.

In Watson Studio, create a new project and upload the dataset.

Use a notebook within Watson Studio to train the model and save it to the project's model repository.

Deploy the saved model through IBM Watson Machine Learning to obtain a public REST API endpoint for fault classification.

Results
The best-performing model, which was identified through a comparative analysis of several algorithms, achieved a high degree of accuracy in classifying power system faults. The performance metrics, including the confusion matrix and F1-score, are detailed in the project's Jupyter notebooks.

Future Work
Integrate deep learning models to potentially improve accuracy.

Build a dashboard to visualize real-time fault detection.

Expand the model to predict the location and severity of faults.

License
This project is licensed under the MIT License.# ibmcloud
