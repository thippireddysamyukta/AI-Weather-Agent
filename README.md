# 🌦️ AI Weather Agent

An agentic AI weather assistant built with **Google Gemini (`gemini-2.5-pro`)**, the **Open-Meteo API**, and **Gradio**. Ask about the weather in natural language—the agent extracts the city name, resolves its coordinates, fetches live weather metrics, and replies with a friendly weather summary.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Agentic Pipeline](#agentic-pipeline)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation & Setup](#installation--setup)
- [Usage](#usage)
- [Notes Before Running](#notes-before-running)
- [Future Enhancements](#future-enhancements)

---

## Overview

**AI Weather Agent** combines LLM-based natural language understanding with real-time external API calls. Instead of forcing users to type a rigid city name or parse raw JSON weather metrics, it orchestrates a multi-step pipeline to turn any conversational weather question into an easy-to-read report.

## Features

- **Natural Language Queries:** Accepts questions like *"What's the weather in Hyderabad?"* and isolates the city name automatically.
- **Geocoding Integration:** Uses the Open-Meteo Geocoding API to convert the extracted city name into latitude and longitude coordinates.
- **Live Weather Data:** Fetches current conditions from the Open-Meteo Forecast API:
  - Temperature (`temperature_2m`, °C)
  - Relative Humidity (`relative_humidity_2m`, %)
  - Wind Speed (`wind_speed_10m`, km/h)
  - Weather Code (`weather_code`)
- **Friendly Response Generation:** Passes live telemetry back to `gemini-2.5-pro` to produce a natural, conversational weather report.
- **Graceful Lookup Handling:** Returns `"City not found."` if the geocoding API finds no matching location.
- **Interactive Gradio Interface:** Simple web UI with a prompt textbox and report output box.

## Agentic Pipeline

```text
User Query (Natural Language)
        │
        ▼
Step 1: City Extraction (Gemini 2.5 Pro)
        │
        ▼
Step 2: Geocoding Lookup (Open-Meteo Geocoding API)
        │  └── No match → "City not found."
        ▼
Step 3: Live Weather Fetch (Open-Meteo Forecast API)
        │  (temperature_2m, relative_humidity_2m, wind_speed_10m, weather_code)
        ▼
Step 4: Conversational Summary (Gemini 2.5 Pro)
        │
        ▼
Gradio Weather Report Output
```

## Tech Stack

| Component | Technology |
| --- | --- |
| Language | Python |
| LLM / SDK | Google Gemini API (`google-genai`, `gemini-2.5-pro`) |
| Geocoding & Weather Data | Open-Meteo API (`geocoding-api.open-meteo.com`, `api.open-meteo.com`) |
| HTTP Client | `requests` (10-second timeout) |
| Web UI | Gradio (`gr.Interface`) |

## Project Structure

```text
AI-Weather-Agent/
├── README.md          # Project documentation
└── weather_agent.py   # Agent pipeline, Open-Meteo API helpers, and Gradio UI
```

## Prerequisites

- Python 3.9+
- A **Google Gemini API key**
- Internet access (to call Gemini and Open-Meteo APIs; Open-Meteo requires no API key)

## Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/thippireddysamyukta/AI-Weather-Agent.git
   cd AI-Weather-Agent
   ```

2. **Install dependencies:**
   ```bash
   pip install gradio google-genai requests
   ```

3. **Configure your Gemini API key:**
   Update the client initialization in `weather_agent.py` to pass your API key explicitly:
   ```python
   client = genai.Client(api_key="YOUR_GEMINI_API_KEY")
   ```
   *(Recommended: use `os.getenv("GEMINI_API_KEY")` via environment variables instead of hardcoding secrets.)*

## Usage

After removing any notebook-only lines (see [Notes Before Running](#notes-before-running)), launch the app:

```bash
python weather_agent.py
```

Open the local Gradio URL shown in the terminal, enter a weather question (e.g., `"What's the weather in Hyderabad?"`), and submit to view the live weather report.

## Notes Before Running

`weather_agent.py` was exported from a notebook environment and contains a few items to be aware of before running it as a standalone Python script:

- Line 1 contains a notebook shell command (`!pip install -q gradio google-genai requests`), which is valid in Jupyter/Colab but not standard Python syntax.
- `genai.Client("api_key")` passes a positional placeholder string instead of the keyword argument `api_key=...`.
- The last line has trailing text after `demo.launch(debug=True)`.
- A `requirements.txt` file is not included in the repository; install `gradio`, `google-genai`, and `requests` directly with `pip`.

## Future Enhancements

- Add multi-day weather forecasts and hourly breakdowns.
- Map numeric WMO `weather_code` values directly to human-readable condition labels and icons.
- Support unit conversion (Celsius / Fahrenheit).
- Add structured error handling for HTTP/network failures and missing API keys.
