🏀 March Madness Predictor

A machine learning project that analyzes NCAA basketball data to predict game outcomes and simulate tournament matchups, including Final Four scenarios.

🚀 Project Overview

This project explores how machine learning can be applied to sports analytics, specifically NCAA March Madness. By using historical team performance data, the model attempts to predict game outcomes and identify which teams have the strongest chance of advancing in the tournament.

The goal was to move from a basic prediction model to a more refined approach that better captures team performance trends and improves prediction accuracy.

🧠 Key Features
📊 Data-Driven Predictions
Uses team statistics to predict game outcomes
Evaluates matchups based on performance metrics
🏀 Tournament Simulation
Simulates matchups such as:
Final Four
High-seed vs high-seed games
Helps visualize how teams perform against each other
🤖 Multiple Models
Logistic Regression (baseline model)
Decision Tree (improved model)
Comparison between models to evaluate performance
🔍 Model Comparison
Identifies disagreements between models
Helps understand where predictions differ and why
🛠️ Technologies Used
Python
Pandas / NumPy
Scikit-learn
Logistic Regression
Decision Tree
Jupyter Notebook
📁 Project Structure
├── ncaaai.ipynb                  # Initial model
├── ncaamarchmadnessAI.ipynb      # Improved model & analysis
├── Untitled.ipynb                # Testing / experimentation
├── README.md                     # Project documentation
▶️ How to Run
1. Clone the repository
git clone https://github.com/Jefferyhood/MarchMadness-Predictor.git
cd MarchMadness-Predictor
2. Install dependencies
pip install pandas numpy scikit-learn jupyter
3. Run Jupyter Notebook
jupyter notebook

Open the notebooks and run the cells step-by-step.

📊 Example Use Case

The model can be used to simulate matchups such as:

Illinois vs UConn
Michigan vs Arizona

Based on team statistics, the model predicts:

Which team is more likely to win
How confident the prediction is
Where models disagree
⚠️ Challenges & Improvements

This project went through multiple iterations and improvements:

Started with a basic model and expanded to include more features
Ran into issues with:
dataset alignment
missing values
model accuracy
Improved the model by:
adding more relevant features
comparing multiple algorithms
analyzing prediction disagreements

One key takeaway was that data quality and feature selection have a major impact on prediction accuracy.

🔮 Future Improvements
Add more datasets (coaching stats, player data, etc.)
Improve model accuracy with advanced algorithms
Build a web interface similar to the HVAC dashboard
Automate full tournament bracket predictions
👨‍💻 Author

Jeffery Hood
Master’s in Software Engineering
