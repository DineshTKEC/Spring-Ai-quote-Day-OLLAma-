# Historic Quote of the Day (Spring Boot + Spring AI + Ollama)

A tiny Spring Boot app that generates a daily **historic-day relevant** Quote of the Day.

## Features
- Fetches daily context from Wikipedia's date page summary (e.g., `February_3`)
- Generates an original quote using a **local** LLM via **Ollama** (no API key)
- Prints quote on startup and then every day at 08:00 AM
- REST endpoints:
  - `GET /quote/today`
  - `GET /quote/history`

## Requirements
- Java 17+
- Maven
- Ollama installed and running locally

## 1) Start Ollama (free, local)
Ollama runs a local server at `http://localhost:11434`.

Pull a small model:
```bash
ollama pull llama3.2:1b
```

## 2) Run the app
```bash
mvn spring-boot:run
```

## 3) Test
```bash
curl http://localhost:8080/quote/today
```

## Configuration
Edit `src/main/resources/application.yml` to change the model or schedule.

> Tip: Update the User-Agent in `WikipediaOnThisDayService` to your GitHub repo URL.
