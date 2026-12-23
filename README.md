# 🥗 AI Nutrition Coach

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![IBM Watsonx](https://img.shields.io/badge/IBM-Watsonx.ai-052FAD?style=for-the-badge)
![Generative AI](https://img.shields.io/badge/Generative-AI-8A2BE2?style=for-the-badge)
![Llama](https://img.shields.io/badge/Llama-4_Maverick-0467DF?style=for-the-badge)

## 📌 Project Overview

AI Nutrition Coach is a multimodal Generative AI web application designed to analyze food images, identify food items, estimate their caloric content, and generate personalized dietary recommendations.

The application leverages the Llama 4 Maverick 17B 128E Instruct FP8 model to combine visual understanding with natural language generation, making nutritional information more accessible and interactive.

## 🎯 Objectives

- Develop an AI-powered food recognition application.
- Integrate multimodal Large Language Models (LLMs).
- Estimate calorie content from food images.
- Generate contextual nutritional recommendations.
- Build an interactive and user-friendly web interface.
- Explore real-world applications of Generative AI.

## 🚀 Key Features

- 📷 Food image upload and analysis
- 🔍 AI-powered food recognition
- ⚡ Automated calorie estimation
- 🥦 Nutritional information generation
- 🤖 Intelligent dietary recommendations
- 🌐 Interactive web interface
- 🧠 Multimodal AI integration

## 🛠️ Proposed Technology Stack

| Technology | Purpose |
|------------|---------|
| Python | Backend Development |
| Flask | Web Application Framework |
| HTML | Frontend Structure |
| CSS | User Interface Styling |
| JavaScript | Client-side Interactivity |
| IBM Watsonx.ai | AI Model Integration |
| Llama 4 Maverick | Multimodal Image Understanding |
| IBM Skills Network Labs | Development Environment |

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[User] --> B[Web Interface]
    B --> C[Food Image Upload]
    C --> D[Flask Backend]
    D --> E[Image Preprocessing]
    E --> F[IBM Watsonx.ai]
    F --> G[Llama 4 Maverick]
    G --> H[Food Recognition]
    H --> I[Portion Estimation]
    I --> J[Nutritional Analysis]
    K[(Nutritional Database)] --> J
    J --> L[Calorie Estimation]
    L --> M[Dietary Recommendations]
    M --> N[Display Results]
    N --> A
```

## ⚙️ Application Workflow

### Step 1 – Image Upload

The user uploads a food image through the web interface.

### Step 2 – Image Preprocessing

The backend prepares the uploaded image for multimodal AI processing.

### Step 3 – Food Recognition

The Llama 4 Maverick model analyzes the image and identifies visible food items.

### Step 4 – Nutritional Analysis

The system estimates portion sizes and retrieves relevant nutritional information.

### Step 5 – Calorie Estimation

The application calculates approximate calorie values based on identified food items and estimated quantities.

### Step 6 – Recommendation Generation

The AI generates contextual dietary suggestions based on the analyzed meal.

### Step 7 – Result Visualization

The application displays the estimated nutritional information and recommendations.

## 🧠 AI Model Information

| Parameter | Details |
|-----------|---------|
| Model | Llama 4 Maverick |
| Model Variant | 17B 128E Instruct FP8 |
| Developer | Meta |
| Architecture | Mixture of Experts (MoE) |
| Model Type | Multimodal Large Language Model |
| Input | Image and Text |
| Output | Text |
| Platform | IBM Watsonx.ai |

## 📂 Suggested Project Structure

```text
AI-Nutrition-Coach/
│
├── app.py
├── requirements.txt
├── README.md
├── .gitignore
├── .env.example
│
├── static/
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── script.js
│
├── templates/
│   └── index.html
│
└── screenshots/
    ├── 01_home_page.png
    ├── 02_image_upload.png
    ├── 03_food_recognition.png
    ├── 04_calorie_estimation.png
    └── 05_dietary_recommendations.png
```

## 📸 Application Screenshots

### 1. Home Page

![Home Page](screenshots/01_home_page.png)

### 2. Food Image Upload

![Image Upload](screenshots/02_image_upload.png)

### 3. AI Food Recognition

![Food Recognition](screenshots/03_food_recognition.png)

### 4. Calorie Estimation

![Calorie Estimation](screenshots/04_calorie_estimation.png)

### 5. Dietary Recommendations

![Dietary Recommendations](screenshots/05_dietary_recommendations.png)

## 💡 Skills Covered

- Generative Artificial Intelligence
- Multimodal Large Language Models
- Computer Vision
- Prompt Engineering
- Image Processing
- REST API Integration
- Python Web Development
- AI Application Development
- IBM Watsonx.ai Integration

## 🌍 Real-World Applications

- Digital nutrition assistants
- Food recognition systems
- Nutrition education platforms
- AI-powered meal analysis
- Personalized wellness applications
- Smart food recommendation systems

## 🔮 Future Enhancements

- Nutritional database expansion
- Multilingual AI assistance
- Voice-based interaction
- Improved portion size estimation
- Multiple food item detection
- Mobile application development
- User-controlled meal history
- Cloud deployment

## ⚠️ Limitations

Image-based nutritional estimates may vary depending on portion size, cooking methods, hidden ingredients, and image quality. The application is intended for educational purposes and does not replace professional nutritional or medical guidance.

## 📚 Acknowledgements

- IBM Skills Network
- IBM Watsonx.ai
- Meta Llama
- Coursera
- Build Advanced Multimodal Applications

This project is based on the IBM Skills Network hands-on lab, "Building Your First GenAI-Powered Image-Based Web Application: AI Nutrition Coach."

## 👨‍💻 Author

Anuksha K
M.tech Data Science 

Interested in Generative AI, Machine Learning, Computer Vision, and AI-powered application development.

---

⭐ If you find this project useful, consider starring the repository.
