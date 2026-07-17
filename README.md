# AI-Weather-Agent# 🌦️ AI Weather Agent

An agentic AI weather assistant using Google Gemini, Open-Meteo API, and Gradio.
Ask about the weather in natural language, and the agent extracts the city, fetches live weather data, and responds in a friendly, conversational way.

## Features
- Natural language weather queries (e.g. "What's the weather in Hyderabad?")
- Agentic flow: extracts city → fetches coordinates → fetches live weather → generates friendly response
- Uses real-time weather data from Open-Meteo
- Simple Gradio web interface

## Tech Stack
- Python
- Google Gemini API (gemini-2.5-pro)
- Open-Meteo API (Geocoding + Weather)
- Gradio

## Setup
```bash
pip install -r requirements.txt
export GEMINI_API_KEY="your_api_key_here"
```

## Usage
```bash
python weather_agent.py
```
Type a question about the weather in any city and the agent will respond.

## License
MIT
