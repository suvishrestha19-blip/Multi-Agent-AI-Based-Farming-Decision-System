# 🌱 Multi-Agent AI-Based Smart Farming Decision Support System

## 📌 Project Overview

The **Multi-Agent AI-Based Smart Farming Decision Support System** is an intelligent agriculture solution developed using Artificial Intelligence, Machine Learning, and Deep Learning.

The system aims to support farmers in making informed agricultural decisions by integrating crop recommendation, plant disease detection, weather forecasting, and soil analysis.

It combines multiple intelligent components with an AI-powered chatbot to provide accessible, data-driven farming recommendations and improve agricultural productivity.

## 🎯 Project Objectives

- Develop an AI-based decision support system for smart agriculture.
- Recommend suitable crops based on soil and environmental conditions.
- Detect plant leaf diseases using deep learning techniques.
- Integrate real-time weather information.
- Analyse soil properties to support agricultural decisions.
- Develop an intelligent chatbot for farming assistance.
- Explore multi-agent coordination for integrated farming recommendations.

## 🚀 Key Features

### 🌾 1. Crop Recommendation
- Uses a Machine Learning-based Random Forest Classifier.
- Analyses Nitrogen (N), Phosphorus (P), Potassium (K), temperature, humidity, pH, and rainfall.
- Recommends suitable crops based on environmental and soil conditions.

### 🍃 2. Plant Disease Detection
- Uses MobileNetV2 and transfer learning.
- Analyses uploaded plant leaf images.
- Classifies plant leaf conditions using a trained deep learning model.

### 🌦️ 3. Weather Forecasting
- Integrates the Open-Meteo API.
- Retrieves weather information based on geographical location.
- Provides environmental insights for farming decisions.

### 🌍 4. Soil Analysis
- Integrates SoilGrids API.
- Retrieves soil property information.
- Supports soil-based agricultural recommendations.

### 🤖 5. AI-Powered Farming Chatbot
- Provides interactive farming assistance.
- Answers agriculture-related questions.
- Supports farming decision-making through an interactive interface.

### 🔗 6. Multi-Agent Architecture
- Integrates different intelligent components.
- Coordinates crop recommendation, disease detection, weather information, and soil analysis.
- Aims to provide more comprehensive farming decision support.

## 🛠️ Technologies and Tools

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Development Environment | Google Colab |
| Machine Learning | Scikit-learn |
| Deep Learning | TensorFlow / Keras |
| ML Algorithm | Random Forest |
| Deep Learning Model | MobileNetV2 |
| User Interface | Gradio |
| Weather API | Open-Meteo |
| Soil Data | SoilGrids |
| Dataset Platform | Kaggle |
| Dataset Platform | Hugging Face |

## 📊 Datasets and Data Sources

This project uses publicly available datasets and external APIs.

### 1. Crop Recommendation Dataset
- **Source:** Kaggle
- **Dataset:** Crop Recommendation Dataset
- **Link:** https://www.kaggle.com/datasets/atharvaingle/crop-recommendation-dataset
- **Purpose:** Used to train the crop recommendation model using soil nutrients and environmental parameters.

### 2. Plant Disease Detection Dataset
- **Source:** Hugging Face
- **Dataset:** Beans Dataset
- **Link:** https://huggingface.co/datasets/AI-Lab-Makerere/beans
- **Purpose:** Used for plant leaf disease classification and deep learning model development.

### 3. Weather Data
- **Source:** Open-Meteo API
- **Link:** https://open-meteo.com/
- **Purpose:** Provides weather information for agricultural decision-making.

**Note:** Dataset files are not stored directly in this GitHub repository. They can be accessed or downloaded from their original sources. Weather and soil information are retrieved through their respective APIs.

## 🏗️ System Architecture

The proposed system integrates multiple AI components:

1. User Input: Farmers provide agricultural information or upload plant leaf images.
2. Crop Recommendation Agent: Analyses soil and environmental parameters.
3. Disease Detection Agent: Identifies potential plant diseases from leaf images.
4. Weather Agent: Retrieves weather information using Open-Meteo.
5. Soil Analysis Agent: Retrieves soil information using SoilGrids.
6. Coordinator Agent: Coordinates the different components.
7. AI Chatbot: Provides farming insights and decision support.

## 📂 Project Structure

```text
AI-Smart-Farming-System/
│
├── Smart_Farming_Project.ipynb
│
├── README.md
```

*Note: The datasets, trained models and images folders are optional and can be added when required.*

## ⚙️ Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
```

### Step 2: Open the Project

Open the downloaded project or notebook in Google Colab.

### Step 3: Install Dependencies

```bash
pip install pandas numpy scikit-learn tensorflow gradio requests matplotlib seaborn
```

### Step 4: Run the Notebook

1. Open `Smart_Farming_Project.ipynb`.
2. Connect to a Google Colab runtime.
3. Execute the notebook cells sequentially.
4. Load the required datasets.
5. Explore the crop recommendation, disease detection, weather, soil analysis and chatbot features.

## 🔮 Future Enhancements

- Integration of Large Language Models (LLMs).
- Retrieval-Augmented Generation (RAG) for agricultural knowledge.
- Advanced multi-agent communication and coordination.
- Support for additional crop and plant disease datasets.
- Improved disease detection accuracy.
- Personalised farming recommendations.
- Mobile-friendly farming assistance.
- Integration of IoT-based soil and environmental sensors.

## 🎓 Project Information

**Project Title:** Multi-Agent AI-Based Smart Farming Decision Support System

**Project Domain:** Artificial Intelligence and Smart Agriculture

**Project Type:** Academic MSc Artificial Intelligence Project

**Development Environment:** Google Colab

## 👩‍💻 Author

Developed as part of an MSc Artificial Intelligence academic project.

---

⭐ If you find this project interesting, feel free to explore the repository and share your feedback.

**Building smarter and more sustainable agriculture through Artificial Intelligence! 🌱**
