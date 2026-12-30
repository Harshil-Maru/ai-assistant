# AI Web Assistant

**Live demo:** https://ai-assistant-beryl-ten.vercel.app

A Flask web app that sends your text to Google's Gemini (`gemini-3.8-flash`) and shows the reply. Pick one of three tasks:

- **Question**: get an answer
- **Summarise**: get a short summary of pasted text
- **Creative**: get a short creative piece on a topic

It is set up to deploy on Vercel (`vercel.json` routes every request to `app.py`).

## Run locally
Requires Python 3.9+ and a Gemini API key from [Google AI Studio](https://aistudio.google.com/).

```bash
git clone https://github.com/Harshil-Maru/ai-assistant.git
cd ai-assistant
pip install -r requirements.txt
export GOOGLE_API_KEY="your-key-here"     # Windows: set GOOGLE_API_KEY=your-key-here
python app.py
# open http://127.0.0.1:5000
```

## Deploy on Vercel
1. Import the repo in Vercel.
2. In Project Settings > Environment Variables, add `GOOGLE_API_KEY`. To use another model, also set `GEMINI_MODEL`.
3. Deploy.

## Built with
Python · Flask · google-genai · Vercel
