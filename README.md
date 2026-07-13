# Gemini API Python Example

A simple Python project demonstrating how to use Google's Gemini API with the official `google-genai` SDK and environment variables.

## Features

- 🔐 Secure API key management using `.env`
- 🤖 Google Gemini API integration
- ⚡ Simple and beginner-friendly
- 🐍 Python 3.10+

---

## Project Structure

```text
mcq/
│── test_gemini.py
│── .env
│── .gitignore
│── README.md
```

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/your-repository.git
cd your-repository
```

### 2. Create a virtual environment (Recommended)

macOS/Linux

```bash
python3 -m venv venv
source venv/bin/activate
```

Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install google-genai python-dotenv
```

---

## Get a Gemini API Key

1. Visit:
   https://aistudio.google.com/app/apikey

2. Create a new API key.

3. Copy the key.

---

## Configure Environment Variables

Create a file named `.env` in the project root.

```env
GEMINI_API_KEY=YOUR_API_KEY_HERE
```

Example

```env
GEMINI_API_KEY=AIzaSyXXXXXXXXXXXXXXXXXXXXXXXXXXXX
```

---

## Example Code

```python
import os
from dotenv import load_dotenv
from google import genai

load_dotenv()

client = genai.Client(
    api_key=os.getenv("GEMINI_API_KEY")
)

response = client.models.generate_content(
    model="gemini-2.5-flash",
    contents="Hello Gemini!"
)

print(response.text)
```

---

## Run the Project

```bash
python test_gemini.py
```

---

## Common Errors

### No API key was provided

Ensure your `.env` file exists and contains:

```env
GEMINI_API_KEY=YOUR_API_KEY
```

Verify it is loaded:

```python
print(os.getenv("GEMINI_API_KEY"))
```

---

### ModuleNotFoundError: No module named 'dotenv'

Install:

```bash
pip install python-dotenv
```

---

### ImportError: cannot import name 'genai'

Install the latest SDK:

```bash
pip install -U google-genai
```

---

## Dependencies

- Python 3.10+
- google-genai
- python-dotenv

---

## License

This project is released under the MIT License.

---

## Author

**Ashish Mewada**

- AI Engineer
- Agentic AI Developer
- Full Stack Developer
