# ✍️ AI-Powered Autocorrect Tool

## 📌 Overview
This project is an **AI-driven autocorrect and grammar correction web application** built as part of my internship at **Pinnacle Labs**.  
The application detects and corrects spelling, grammar, and punctuation errors to improve text accuracy and fluency.

It is uniquely designed to run entirely inside **Google Colab**, with a live web interface powered by **Flask** and exposed using **ngrok**.

---

## 🎯 Objective
To design and implement an AI-driven autocorrect tool that enhances text accuracy and fluency by detecting and correcting grammatical, spelling, and punctuation errors, thereby improving communication efficiency.

---

## 🚀 Features
- 📝 Grammar and spelling correction using **LanguageTool**
- 🌐 Live web interface using **Flask**
- 🔗 Public access via **ngrok tunneling**
- 🎨 Clean and responsive UI with modern styling
- ☁️ Runs fully in **Google Colab** (no local setup required)

---

## 🛠️ Tech Stack
- **Python**
- **Flask**
- **language_tool_python (LanguageTool)**
- **ngrok / pyngrok**
- **HTML & CSS**
- **Google Colab**

---

## ⚙️ How It Works
1. Install dependencies (`Flask`, `pyngrok`, `language_tool_python`)
2. Initialize LanguageTool for grammar correction
3. Start a Flask server inside Colab
4. Use ngrok to expose the local server to a public URL
5. Access the app via the generated link and input text for correction

---

## 📂 Project Structure
├── app.py # Flask backend
├── templates/
│ └── index.html # Frontend UI
├── notebook.ipynb # Colab notebook (optional)
└── README.md


---

## ▶️ Usage (Google Colab)
1. Open the `.ipynb` file in **Google Colab**
2. Run all cells
3. Click the **ngrok public URL**
4. Enter text and get corrected output instantly

---

## 🧪 Example
**Input:**
I am goin to teh park.

**Output:**
I am going to the park.


---

## 📸 Demo
*(Add screenshot of your UI here for better presentation)*

---

## 📚 Learning Outcomes
- Understanding of **NLP-based text correction**
- Building **Flask web apps inside Colab**
- Using **ngrok for quick deployment**
- Integrating backend logic with frontend UI

---

## 🔮 Future Improvements
- Real-time correction (live typing suggestions)
- Highlighting errors and suggested fixes
- Multi-language support
- Transformer-based correction models (BERT, GPT)

---

## 👨‍💻 Author
**Aditya**  
AI Intern @ Pinnacle Labs  

---

## 📌 License
This project is for educational purposes.
