## Prerequisites
* Docker
* Docker Compose
* Google Gemini API Key ([Get API Key](https://aistudio.google.com/app/apikey))
* Finnhub API Key (Optional, [Get API Key](https://finnhub.io/register))

## Environment Configuration
* **Root Environment Variables**
```bash
cp .env.example .env
```
```env
GOOGLE_API_KEY=your_gemini_api_key
```
* **Backend Environment Variables**
```bash
cp backend/.env.example backend/.env
# When running with Docker Compose, the default configuration works without additional changes.
```

## Run
```bash
docker compose up -d --build
```
| Service     | URL                                            |
| ----------- | ---------------------------------------------- |
| Frontend    | [http://localhost:3000](http://localhost:3000) |
| Backend API | [http://localhost:8000](http://localhost:8000) |
| MongoDB     | localhost:27017                                |

## Verify Installation

(1) Open the frontend at `http://localhost:3000`

(2) Register a new account or log in

(3) Explore market news, financial learning content, stock simulation, and backtesting features