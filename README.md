# 🖼️ Instagram Auto Caption Generator (with Gemini 2.5 Flash)

This is a **Streamlit web app** that uses **Google’s Gemini 2.5 Flash** model to generate short, catchy captions for your images — perfect for Instagram!  
You can choose a caption **style** (e.g., *Trendy*, *Poetry*, *Formal*, etc.), upload an image, and get an AI-generated caption in that tone.

---

## 🚀 Features

- 📤 Upload any image (PNG, JPG, JPEG)
- 🧠 Generate attractive Instagram captions using **Gemini 2.5 Flash**
- 🎨 Choose from multiple caption styles:
  - Trendy
  - Formal
  - Poetry
  - Funny
  - Romantic
- 📲 Simple and clean **Streamlit interface**

---

## 🧠 How Caption Styles Work

| Style     | Description                                              |
|-----------|----------------------------------------------------------|
| 🧢 Trendy  | Cool, modern, and Instagram-ready captions              |
| 🏛️ Formal  | Professional and polished language                      |
| 📝 Poetry  | Creative and poetic lines with a touch of art           |
| 😂 Funny   | Humorous captions with a light-hearted tone             |
| ❤️ Romantic | Emotionally expressive and love-themed captions         |

---

## 📁 Project Structure

📦 AutoCaptionGenerator/  
├── app.py → Streamlit app  
├── .env → API key for Gemini (keep this private!)  
├── .gitignore → Ignore .env and other sensitive files  
└── README.md → This documentation  

---

## ⚙️ Setup Instructions

### 1. Clone the repository

git clone https://github.com/yaswanth-badireddi/Auto-Caption-Generator
cd Auto-Caption-Generator

### 2. Install required dependencies
pip install streamlit pillow google-generativeai python-dotenv

### 3. Create a .env file
Create a .env file in the project root and add your Gemini API key:
GEMINI_API_KEY=your_gemini_api_key_here
⚠️ Make sure to add .env to .gitignore so it's not pushed to GitHub.

### ▶️ Run the App
streamlit run app.py

### 🖼️ Example Workflow
Upload an image (PNG, JPG, or JPEG)

Select a caption style (e.g., Poetry, Trendy)

Click Generate Caption

View the generated caption right below the image

## 📷 Screenshots
Add screenshots of the app UI and generated captions here.

Copy code
![App Screenshot](Screenshots/Screenshot1.png)
![App Screenshot](Screenshots/Screenshot2.png)
![App Screenshot](Screenshots/Screenshot3.png)


## 📌 Future Improvements
✨ Add hashtags based on image content

🗂️ Support multiple caption languages (Hindi, Telugu, etc.)

💾 Save caption history or export to file

🤖 Add batch image upload support

🧠 Allow custom prompt input for caption control

## 🛡️ License
This project is released under the MIT License.

## 🙋‍♂️ Author
Created by Badireddi Yaswanth Kumar – feel free to fork or contribute!