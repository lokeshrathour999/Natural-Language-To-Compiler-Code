# 🚀 Natural Language to Python Code Compiler

**Convert English commands into executable Python code instantly!**  
This project takes natural language (like English sentences) and converts it into Python code that you can **directly execute**.  
It also supports **voice commands** and **AST (Abstract Syntax Tree) visualization** for understanding how the code is structured internally.

---

## 📖 Overview
- Enter a sentence like **"print hello 5 times"**, and this tool will generate the correct Python code automatically.  
- It provides a **web interface** built using Flask.  
- **Voice Input** is supported so you can speak commands instead of typing.  
- Includes **visual representation of the code** using Python's AST module.

---

## ✨ Features
- 🗣️ **Voice Input Support** – Speak commands instead of typing them.  
- 🐍 **Python Code Generation** – Natural language to Python conversion in real time.  
- 📊 **AST Visualization** – See how your code is parsed internally.  
- 💾 **Command History** – Saves and displays your past commands.  
- ⚡ **Instant Execution** – Run generated Python code directly from the interface.  
- 📱 **Responsive Web UI** – Works seamlessly on desktop and mobile.

---

## 📸 Project Visualization

### **Main Interface**
![Main Interface](assets/main_interface.png)

### **Code Generation Example**
![Code Generation](assets/code_generation.png)

### **AST Visualization**
![AST Visualization](assets/ast_visualization.png)

> **Note:**  
> Place your screenshots inside an `assets/` folder in your project root directory.  
> Example: `assets/main_interface.png`

---

## 🛠️ Installation

Follow these steps to run the project locally:

```bash
# 1. Clone the repository
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name

# 2. Create a virtual environment
python -m venv venv

# 3. Activate the virtual environment
venv\Scripts\activate    # For Windows
source venv/bin/activate # For Mac/Linux

# 4. Install required dependencies
pip install -r requirements.txt

# 5. Start the Flask backend
python huma.py

# 6. Open index.html in your browser
# OR visit http://localhost:5000 to use the web app
## 💻 Usage

Once the app is running:

- **Type a command like:**
  - `print hello 5 times`
  - `add 15 and 25`
  - `check if 7 is prime`

- **Use voice input** by clicking the mic button (if supported by your browser).

- View the **generated Python code** and **AST structure** instantly.

---

## 📂 Project Structure
Natural-Language-To-Compiler-Code/
│
├── assets/                    
│   ├── main_interface.png
│   ├── code_generation.png
│   └── ast_visualization.png
│
├── huma.py                      # Flask backend server
├── index.html                    # Frontend interface
├── requirements.txt              # Python dependencies
└── README.md                     # Project documentation

---

## 🧩 Technologies Used

- **Backend:** Python, Flask, AST module  
- **Frontend:** HTML5, CSS3, JavaScript  
- **NLP:** Regex and rule-based parsing  
- **Voice Input:** Web Speech API  
- **Deployment Ready:** GitHub Pages / Flask Hosting

---

## 🤝 Contributing

Contributions are always welcome!  

**Steps to contribute:**
1. Fork the repo  
2. Create a new branch  
   ```bash
   git checkout -b feature-name
3. Commit your changes
git commit -m "Added new feature"
4 . Push to your branch
   git push origin feature-name
 
 📜 License

This project is licensed under the MIT License – you are free to use and modify it with attribution.