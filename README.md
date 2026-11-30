
# VaaniSeva 🌾

### A Voice-First AI Assistant for Farmers

VaaniSeva helps farmers access agricultural information
through simple voice-based interaction.

## Features
- Hindi voice input prototype
- Speech-to-text using Whisper
- Mandi price information using an external API
- Government scheme information
- Hindi voice responses using gTTS
- FastAPI backend

## Technology Stack
- Python
- FastAPI
- OpenAI Whisper
- Google Text-to-Speech (gTTS)
- Pandas
- Docker

## Project Structure
- app/ - Backend application
- data/ - Data files
- voice/ - Voice processing
- calling/ - Future phone integration
- tests/ - Testing files

## How to Run

1. Install dependencies:
   pip install -r requirements.txt

2. Start the application:
   uvicorn app.main:app --host 0.0.0.0 --port 8000

3. Open API documentation:
   http://localhost:8000/docs

## Current Status
This is a working prototype. Actual incoming phone-call
integration is a future development step.

## Team
- Prakruti Pal
- Samarth Rai
- Shruti Gour
- Somya Kothari
