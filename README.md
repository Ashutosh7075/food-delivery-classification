🍔 Food Delivery Time Prediction
📌 Project Overview

This project focuses on predicting whether a food delivery will be Fast or Delayed using machine learning classification algorithms. The prediction is based on features such as customer location, restaurant location, weather conditions, traffic conditions, and delivery personnel experience.

The goal of this project is to help food delivery platforms improve delivery efficiency, optimize routes, and provide more accurate delivery time estimates to customers.

📂 Dataset Description

The dataset contains information related to food delivery orders including:

Customer Location

Restaurant Location

Distance

Weather Conditions

Traffic Conditions

Delivery Person Experience

Order Priority

Order Time

Vehicle Type

Restaurant Rating

Customer Rating

Delivery Time

Order Cost

Tip Amount

⚙️ Data Preprocessing

Several preprocessing steps were applied to prepare the dataset for machine learning:

Removed unnecessary columns such as Order_ID

Extracted latitude and longitude from location data

Calculated distance using the Haversine formula

Encoded categorical variables using Label Encoding

Normalized features using StandardScaler

Split the dataset into training (80%) and testing (20%) sets

🤖 Machine Learning Models Used

The following classification models were implemented:

1️⃣ Naive Bayes

A probabilistic classifier based on Bayes' theorem that assumes feature independence.

2️⃣ K-Nearest Neighbors (KNN)

A distance-based algorithm that classifies deliveries based on the majority class among the nearest neighbors.

3️⃣ Decision Tree

A tree-based model that creates decision rules from the dataset to classify deliveries.

📊 Model Evaluation

The models were evaluated using the following metrics:

Accuracy

Precision

Recall

F1 Score

Confusion Matrix

Visualization techniques such as confusion matrix heatmaps and model comparison graphs were also used.

🔍 Key Insights

Some important insights obtained from the analysis include:

Distance between restaurant and customer significantly affects delivery time.

Traffic conditions are one of the most important factors influencing delivery delays.

Weather conditions can also impact delivery efficiency.

Delivery personnel experience may improve delivery performance.

💡 Recommendations

Based on the results, the following improvements can help optimize food delivery operations:

Implement route optimization systems using traffic and distance data.

Assign experienced delivery personnel to complex deliveries.

Use machine learning models to estimate delivery times more accurately.

Improve resource allocation during peak hours.

🛠️ Technologies Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Scikit-Learn

Jupyter Notebook

📁 Project Structure
food-delivery-time-prediction
│
├── Food_Delivery_Time_Prediction.ipynb
├── Food_Delivery_Time_Prediction.csv
├── Final_Report.docx
└── README.md
🚀 How to Run the Project

Clone the repository:

git clone https://github.com/your-username/food-delivery-time-prediction.git

Navigate to the project folder:

cd food-delivery-time-prediction

Install required libraries:

pip install pandas numpy matplotlib seaborn scikit-learn

Open the Jupyter Notebook and run all cells.

🏁 Conclusion

This project demonstrates how machine learning models can be used to predict delivery performance. By analyzing factors such as distance, traffic, weather, and delivery personnel experience, food delivery companies can improve logistics and reduce delivery delays.
