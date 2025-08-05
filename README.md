# 🧠 LLaMA Stock Agent (Spring AI + Tool Calling)

A Spring Boot project using Spring AI + Ollama + LLaMA with tool calling capabilities.

## 📦 Features
- Spring AI with Ollama LLaMA
- Tool calling with:
  - 🔢 Math Tool
  - 📈 Live Stock Price Tool (Alpha Vantage)

## 🚀 Requirements
- Java 17+
- Maven
- [Ollama](https://ollama.com/) running locally
- [Alpha Vantage API Key](https://www.alphavantage.co/support/#api-key)

## ▶️ How to Run

```bash
git clone https://github.com/your-username/llama-stock-agent.git
cd llama-stock-agent
mvn spring-boot:run
```

## 🛠 Customize `application.yml`
```yaml
spring:
  ai:
    ollama:
      base-url: http://localhost:11434
      model: llama3
stock:
  api-key: your_alpha_vantage_api_key
```

## 📤 Deploy to GitHub

```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/your-username/llama-stock-agent.git
git push -u origin main
```
