🌱 AgriMind – Smart Agriculture AI Application

📌 Project Overview

AgriMind is an AI-based Smart Agriculture web application designed to support farmers by providing plant-related information and agricultural assistance. It combines image processing techniques and Google's Gemini AI to provide an interactive agriculture support platform.

The application helps users explore plant disease information, estimate soil moisture and interact with an AI-powered agriculture chatbot.

🎯 Objectives

- To provide an easy-to-use smart agriculture platform.
- To allow users to upload plant leaf images.
- To provide plant disease-related information.
- To estimate soil moisture from uploaded images.
- To provide agriculture-related assistance through an AI chatbot.

✨ Features

- Plant Image Upload: Upload plant leaf images for analysis.
- Camera Capture: Capture plant images directly using the browser camera.
- Plant Disease Information: Display plant disease-related information.
- Soil Moisture Estimation: Provide an estimated soil moisture value.
- AI Agriculture Chatbot: Integrated Google Gemini API for agriculture-related queries.
- User-Friendly Dashboard: Simple and responsive web interface.

🛠️ Technologies Used

Technology| Purpose
Python| Backend programming
Flask| Web application framework
HTML| Web page structure
CSS| Styling and design
NumPy| Image processing
Pillow| Image handling
Google Gemini API| AI chatbot integration

⚙️ Application Workflow

1. User opens the AgriMind web application.
2. User uploads a plant leaf image or captures an image using the camera.
3. The backend processes the uploaded image.
4. Plant-related information and estimated values are displayed.
5. Users can interact with the AI chatbot for agriculture-related queries.

📂 Project Structure

AgriMind/
│
├── app.py
├── index.html
├── style.css
├── requirements.txt
└── README.md

🚀 Installation and Setup

1. Clone the repository:

git clone YOUR_GITHUB_REPOSITORY_URL

2. Open the project folder:

cd AgriMind

3. Install the required dependencies:

pip install -r requirements.txt

4. Configure the Gemini API key as required by the application.

5. Run the Flask application using the startup command configured in "app.py".

🔮 Future Enhancements

- Integration of a trained machine learning model for accurate plant disease classification.
- Improved soil moisture analysis using real sensor data.
- Support for multiple crop varieties.
- Multilingual chatbot support.
- Integration of real-time weather information.
- Improved accuracy through agricultural datasets and model validation.

⚠️ Current Limitations

This project is a prototype. The current image-processing implementation uses basic image heuristics and illustrative disease labels and confidence values. The displayed disease and moisture results should not be treated as scientifically validated agricultural diagnoses or actual soil measurements.

👩‍💻 Developed By

S.P. Kavyanjali

B.Tech – Artificial Intelligence and Machine Learning
Sanskriti University

📧 Contact

Email: spkavyaanjali80@gmail.com

⭐ If you find this project interesting, feel free to explore the repository!
