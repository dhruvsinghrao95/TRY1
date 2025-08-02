# 📱 AskMobile — AI-Powered Smartphone Recommender

AskMobile is a GenAI-powered assistant that helps users find the best smartphones based on their specific needs — budget, usage type (camera, gaming, battery life), and more. The AI chatbot understands natural language and provides real-time, curated smartphone suggestions with buying links.

## 🔍 Features

- 🤖 Chat interface powered by OpenAI (ChatGPT)
- 📊 Mobile phone database with specs, pricing, and links
- 📈 Personalized recommendations (e.g., "Best phone under ₹20,000 for gaming")
- 🔗 Plans to connect with Amazon Product Advertising API for live pricing and affiliate linking
- ☁️ Built using Python, Streamlit, and OpenAI API

## 🧠 How It Works

1. Users visit the web app and type a natural language query  
2. The OpenAI model interprets the request  
3. The backend filters smartphones from the database  
4. AI replies with the best-matching phones and links to buy

## 🛠 Tech Stack

- [Streamlit](https://streamlit.io/) – for front-end UI
- [OpenAI API](https://platform.openai.com/) – for AI chat
- [Pandas](https://pandas.pydata.org/) – for data handling
- Amazon Affiliate API (coming soon)

## 📦 Local Setup

```bash
git clone https://github.com/dhruvsinghrao95/genai-smartphone-recommender.git
cd genai-smartphone-recommender
pip install -r requirements.txt
streamlit run app.py
