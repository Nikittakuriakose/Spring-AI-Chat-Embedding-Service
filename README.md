# Spring AI Chat & Embedding Service

This project is a **Spring Boot application** that uses **Spring AI** to interact with Large Language Models (LLMs) such as **OpenAI** and **Ollama**.  
It provides REST APIs for:
- Conversational chat
- Movie recommendations using prompt templates
- Generating text embeddings

---

## 🚀 Features

### 1. **Chat with OpenAI**
- Endpoint: `GET /api/{message}`
- Sends a prompt to OpenAI and returns the model’s response.

### 2. **Movie Recommendation**
- Endpoint: `POST /api/recommend`
- Parameters:
  - `type` → Type of movie (e.g., action, comedy, thriller)
  - `year` → Target year (e.g., 2023)
  - `lang` → Language (e.g., English, Hindi)
- Uses a **prompt template** to generate structured movie suggestions:
  1. Movie Name  
  2. Basic Plot  
  3. Cast  
  4. Length  
  5. IMDB Rating  

### 3. **Embeddings**
- Endpoint: `POST /api/embedding`
- Parameter: `text` (string)
- Returns a **float vector** representation of the input text.

### 4. **Ollama Integration**
- Class: `OllamaController`
- Demonstrates how to call an **Ollama model** using `OllamaChatModel`.
- Endpoint can be exposed similarly to OpenAI (`/api/{message}`).

---

## 🛠️ Tech Stack
- **Java 17+**
- **Spring Boot 3.x**
- **Spring AI**
- **OpenAI / Ollama Models**
- **Maven**

---

## ⚙️ Setup & Run

### 1. Clone the repo
```bash
git clone https://github.com/your-username/spring-ai-chat-service.git
cd spring-ai-chat-service
