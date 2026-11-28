# 🌱 Smart Land Intelligence System

### AI-Powered Crop Recommendation, Profit Estimation & Agricultural Risk Analysis

## 📌 Project Overview

**Smart Land Intelligence System** is an AI-powered agricultural decision-support application designed to help farmers make smarter and more informed farming decisions.

The system uses Machine Learning techniques to analyze soil nutrients and climatic conditions to recommend suitable crops. It also provides estimated profitability and risk-level analysis to support better agricultural planning.

By combining Artificial Intelligence, Machine Learning, and an interactive web interface, this project aims to promote data-driven agriculture and improve farming productivity.

## 🎯 Objectives

- Analyze soil characteristics and environmental conditions.
- Recommend suitable crops based on soil and climate parameters.
- Estimate potential crop profitability.
- Identify agricultural risks associated with crop selection.
- Support farmers in making informed cultivation decisions.
- Promote sustainable and intelligent farming practices.

## ✨ Key Features

### 1. 🌾 AI-Based Crop Recommendation
- Recommends suitable crops using a Machine Learning model.
- Analyzes soil nutrient values and weather conditions.
- Provides crop suggestions based on input parameters.

### 2. 🧪 Soil Analysis
The system considers the following parameters:

- Nitrogen (N)
- Phosphorus (P)
- Potassium (K)
- Soil pH
- Temperature
- Humidity
- Rainfall

### 3. 💰 Profit Estimation
- Provides estimated profitability for recommended crops.
- Helps users compare potential crop returns.
- Supports better crop selection decisions.

### 4. ⚠️ Risk Analysis
- Provides risk-level analysis for crop selection.
- Helps farmers understand potential agricultural risks.
- Supports more informed cultivation planning.

### 5. 🖥️ Interactive Web Application
- Simple and user-friendly interface.
- Easy input of soil and climate parameters.
- Displays crop recommendations and analysis results.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Web application interface |
| Scikit-learn | Machine Learning |
| Pandas | Data processing |
| NumPy | Numerical computations |
| Random Forest | Crop prediction model |

## 🤖 Machine Learning Model

The project uses a **Random Forest Classifier**, a supervised Machine Learning algorithm, for crop recommendation.

**Input Features:**

1. Nitrogen
2. Phosphorus
3. Potassium
4. Temperature
5. Humidity
6. pH
7. Rainfall

**Output:**

- Recommended crop based on the supplied agricultural parameters.

## 📊 Dataset

The project uses a Crop Recommendation Dataset obtained from Kaggle.

The dataset contains soil nutrient values and environmental parameters associated with different crops.

These data are used to train the Machine Learning model to identify suitable crops under different agricultural conditions.

## ⚙️ Installation and Setup

### Prerequisites

Make sure the following are installed:

- Python 3.9 or later
- pip (Python package manager)
- Git

### Step 1: Clone the Repository

```bash
git clone https://github.com/NIHITHATHULASIMUTHU/SMART-CROP-ADVISOR.git
```

### Step 2: Navigate to the Project Folder

```bash
cd SMART-CROP-ADVISOR/smart-land-intelligence-system
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

### Step 4: Activate the Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### Step 5: Install Dependencies

```bash
pip install streamlit pandas numpy scikit-learn
```

If the project includes a `requirements.txt` file, use:

```bash
pip install -r requirements.txt
```

### Step 6: Run the Application

```bash
streamlit run app.py
```

Replace `app.py` with the actual Streamlit entry-point filename if it is different.

The application will be available at:

```text
http://localhost:8501
```

## 📂 Project Structure

```text
SMART-CROP-ADVISOR/
│
└── smart-land-intelligence-system/
    │
    ├── app.py
    ├── requirements.txt
    ├── dataset/
    ├── models/
    ├── README.md
    └── other project files
```

*Note: The structure above is illustrative. Adjust the filenames and folders to match the actual repository.*

## 🔮 Future Enhancements

- Integration of real-time weather APIs.
- Location-based crop recommendations.
- Advanced crop yield prediction.
- Fertilizer recommendation system.
- Crop disease detection using Deep Learning.
- Multilingual support for regional farmers.
- Live agricultural market price integration.
- Mobile application integration.

## 🌍 Project Impact

The Smart Land Intelligence System aims to bridge the gap between traditional farming practices and modern intelligent agricultural technologies.

By providing data-driven crop recommendations, profitability estimates, and risk analysis, the platform can help farmers make better cultivation decisions and encourage sustainable agricultural development.

## 👩‍💻 Author

**Nihitha Thulasimuthu**

GitHub: https://github.com/NIHITHATHULASIMUTHU

## 📜 License

This project is intended for educational and research purposes. Add an appropriate open-source license if you plan to distribute the project publicly.

---

**Smart Land Intelligence System – Making Agriculture Smarter Through Artificial Intelligence.** 🌱
