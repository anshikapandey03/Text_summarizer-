# 📝 Text Summarizer App

An AI-powered Text Summarizer web application built using **Python, FastAPI, Hugging Face Transformers, T5, and PyTorch**.

The application allows users to enter or paste a large piece of text and generates a concise summary using a trained T5 summarization model.



## 🚀 Features

- 🤖 AI-based text summarization
- 🧠 Uses the T5 Transformer model
- 💾 Uses a locally saved trained model
- ⚡ FastAPI backend
- 🌐 Simple web interface
- ✍️ Supports custom text input
- 📄 Generates concise and meaningful summaries
- 🔒 Model runs locally without requiring an external API


## 🛠️ Technologies Used

- Python
- FastAPI
- Uvicorn
- Hugging Face Transformers
- T5
- PyTorch
- HTML
- CSS
- JavaScript



## How the Application Works

User enters text
       ↓
Frontend sends text to FastAPI
       ↓
FastAPI receives the text
       ↓
Text is cleaned/preprocessed
       ↓
Tokenizer converts text into tokens
       ↓
Saved T5 model processes the tokens
       ↓
Model generates summary
       ↓
Summary is decoded into text
       ↓
Summary is returned to the webpage


# ▶️ How to Run app.py

Follow these steps to run the Text Summarizer application locally.

## 1. Open the Project in VS Code

Open the `Text_summarizerApp` folder in VS Code.

The project structure should look similar to:

 
Text_summarizerApp/
│
├── app.py
├── README.md
├── requirements.txt
├── saved_summary_model/
├── templates/
│   └── index.html
└── static/
    └── style.css


## 2. Open the VS Code Terminal

Go to:

**Terminal → New Terminal**

Make sure the terminal is opened inside the `Text_summarizerApp` folder.

You can check your current location using:

```bash
cd
```

or:

```bash
dir
```

You should be able to see `app.py`.

## 3. Create a Virtual Environment

If you have not created one already, run:

bash
python -m venv venv


## 4. Activate the Virtual Environment

On Windows PowerShell:

bash
venv\Scripts\Activate.ps1


On Windows Command Prompt:

bash
venv\Scripts\activate


After activation, you should see:

```text
(venv)
```

at the beginning of your terminal line.

## 5. Install the Required Libraries

Run:

```bash
pip install -r requirements.txt
```

If you do not have a `requirements.txt` file, install the required packages manually:

```bash
pip install fastapi uvicorn transformers torch sentencepiece
```

## 6. Make Sure the Saved Model Exists

The trained model should be present in:

```text
saved_summary_model/
```

Your `app.py` should load the model from this folder.

For example:

```python
model_path = "./saved_summary_model"

tokenizer = T5Tokenizer.from_pretrained(model_path)
model = T5ForConditionalGeneration.from_pretrained(model_path)
```

Make sure the folder name and path match your actual project.

## 7. Run `app.py`

There are two common ways to start a FastAPI application.

### Start the Application

Run the following command in the VS Code terminal:

```bash
python -m uvicorn app:app --reload
```

This command starts the FastAPI application in development mode. The `--reload` option automatically reloads the server whenever changes are made to the source code.

Here:

* `app` before `:` means the Python file `app.py`
* `app` after `:` means the FastAPI object created inside `app.py`
* `--reload` automatically reloads the server when you make code changes

For example, if your `app.py` contains:

```python
app = FastAPI()
```

then the command is:

```bash
python -m uvicorn app:app --reload
```

### Alternative Method

You can also run:

```bash
uvicorn app:app --reload
```

If `uvicorn` is not recognized, use:

```bash
python -m uvicorn app:app --reload
```

## 8. Open the Application in Your Browser

After running the command, the terminal should show something similar to:

```text
Uvicorn running on http://127.0.0.1:8000
```

Open your browser and visit:

```text
http://127.0.0.1:8000
```

Your Text Summarizer application should now be available.

## 9. Test the Application

Enter or paste some text into the text box and click the **Summarize** button.

The application will:

```text
Enter Text
    ↓
FastAPI receives the text
    ↓
Text preprocessing
    ↓
T5 Tokenizer
    ↓
Saved T5 Model
    ↓
Summary Generation
    ↓
Summary displayed on webpage
```

## 10. Stop the Application

To stop the FastAPI server, return to the terminal and press:

```text
Ctrl + C
```

## 11. Run the Application Again

The next time you want to run the project:

```bash
cd Text_summarizerApp
```

Activate the environment:

```bash
venv\Scripts\activate
```

Start the application:

```bash
python -m uvicorn app:app --reload
```

Then open:

```text
http://127.0.0.1:8000
```

## ⚠️ Important Note About `saved_summary_model`

If `saved_summary_model/` is excluded in `.gitignore`, it will not be uploaded to GitHub.

In that case, after cloning the repository, users must obtain the trained model separately and place it inside:

```text
Text_summarizerApp/
└── saved_summary_model/
```

before running:

```bash
python -m uvicorn app:app --reload
```


# 📂 Project Structure

```text
Text_summarizerApp/
│
├── app.py
│
├── templates/
│   └── index.html
│
├── static/
│   └── style.css
│
├── saved_summary_model/
│   ├── config.json
│   ├── model.safetensors / pytorch_model.bin
│   ├── tokenizer_config.json
│   ├── special_tokens_map.json
│   ├── spiece.model
│   └── ...
│
├── .gitignore
├── requirements.txt
└── README.md
