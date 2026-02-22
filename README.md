📁 Project Overview
This project was developed as part of the Specialist Diploma in Applied Generative AI (SDGAI). It demonstrates the ability to handle high-resolution image data, optimize data pipelines for performance, and evaluate model behavior across multiple visually similar classes.

🔍 Project Structure
.
├── Assignment NathanOngKeeWee.ipynb   # Main notebook with CNN code
├── README.md                          # Project documentation and guide
└── requirements.txt                   # List of Python dependencies

🍴 The Dataset
The model is trained to recognize 10 distinct categories of food:
baby_back_ribs
bibimbap
cup_cakes
dumplings
fried_calamari
garlic_bread
lasagna
pancakes
prime_rib
tiramisu

🚀 Technical Highlights
1. Data Pipeline OptimizationAUTOTUNE: Utilized tf.data.AUTOTUNE to dynamically adjust the number of images processed in parallel.Caching & Prefetching: Implemented .cache() and .prefetch() to eliminate CPU bottlenecks, ensuring the GPU is always fed with data during training.

2. Model ArchitectureSequential API: Built using TensorFlow's Keras Sequential model.Preprocessing Layers: Includes a Rescaling layer to normalize pixel values from [0, 255] to [0, 1] directly within the model.CNN Layers: Features multiple Convolutional and Max-Pooling layers to extract spatial features from the food images.Activation & Loss: Uses ReLU for hidden layers and Softmax for the final output, optimized with SparseCategoricalCrossentropy.

3. Evaluation & InsightsConfusion Analysis: The project dives into "confusing classes"—for example, why the model might mistake prime_rib for baby_back_ribs due to similar textures and color profiles.Performance Metrics: Analysis of precision and recall to ensure the model is reliable for potential real-world applications like diet tracking or allergen warnings.

🛠️ Installation & Setup
1. RequirementsEnsure you have the following installed:
Python 3.10+
TensorFlow 2.x
NumPy
atplotlib

2. Running the ProjectClone this repository:
Bash
git clone https://github.com/Okja88/Food-Image-Recognition-DL.git

Install dependencies:Bashpip install -r requirements.txt

Open Assignment NathanOngKeeWee.ipynb in Jupyter Notebook, VS Code, or Google Colab.

Note on Datasets: This notebook was originally developed on Kaggle. The paths are currently set to /kaggle/input/. If running locally, please download the Food-10 dataset and update the train_dir and val_dir paths in the first code cell.

🔗 Other Projects
Visual Generative AI Applications: WGAN-GP and Object Counting.
NLP Deep Learning Projects: Sentiment Analysis and LSTM Text Generation.

👤 Author
Nathan Ong Kee Wee 
Specialist Diploma in Applied Generative AI