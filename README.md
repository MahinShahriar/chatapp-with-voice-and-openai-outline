# ChatApp with Voice and OpenAI Outline

Welcome to **ChatApp with Voice and OpenAI Outline** — an intelligent, voice-driven assistant application that leverages state-of-the-art AI technologies and modern web development for a seamless conversational experience. This project combines speech recognition, natural language understanding, and interactive web design to deliver a compelling assistant similar to leading voice-based platforms.

---

## 🚀 Features

- **Speech-to-Text Integration**  
  Speak naturally! Your voice is converted to text in real-time via advanced speech recognition.

- **GPT-3 Powered Natural Language Processing**  
  Messages are processed by OpenAI's GPT-3, enabling smart, context-aware, and human-like responses.

- **Text-to-Speech Output**  
  The assistant replies not only on-screen but also reads out responses, enhancing accessibility and engagement.

- **Intuitive User Interface**  
  Designed with HTML, CSS, and JavaScript. Enhanced with Bootstrap for responsive layouts, Font Awesome for icons, and JQuery for dynamic actions. The UI feels familiar to users of modern voice assistants.

- **Simple Configuration**  
  No database required! Just provide your OpenAI API key to get started.

- **Dockerized Deployment**  
  Easily containerize and run the app anywhere with Docker.

---

## 🛠️ Technologies Used

- **Backend:** Python, Flask
- **Frontend:** HTML, CSS, JavaScript, Bootstrap, JQuery, Font Awesome, Shell
- **AI/ML:** OpenAI GPT-3 (via API), Speech-to-Text, Text-to-Speech
- **Deployment:** Docker

---

## ⚙️ Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/MahinShahriar/chatapp-with-voice-and-openai-outline.git
cd chatapp-with-voice-and-openai-outline
```

### 3. Configuration

Set your OpenAI API Key in DockerFile:

```bash
ENV OPENAI_API_KEY=your_openapi_key
```



### 5. Rebuild the DockerFile & Run the app with Docker

```bash
docker build . -t voice-chatapp-powered-by-openai
docker run -p 8000:8000 voice-chatapp-powered-by-openai
```

---

## 💡 How It Works

1. **Speech Input:**  
   The user speaks into the microphone. The frontend captures audio and sends it to the backend for speech-to-text conversion.

2. **AI Processing:**  
   The transcribed text is sent to OpenAI's GPT-3 API. GPT-3 interprets the message and generates a coherent response.

3. **Voice Output:**  
   The response is both displayed on the UI and converted back to speech for playback.

4. **Web Interface:**  
   The interface is simple, elegant, and interactive — feeling natural for both casual chats and productivity tasks.

---
## Live Demo 
  Note: This demo project is not mine. My api requests was limited , and the limitation has over. That's why I'm sharing another demo version of this project.
  [Click to experiance the project](https://ai-personal-assistant.xs6r134s1i6.us-east.codeengine.appdomain.cloud/)

---

## 🎨 UI Highlights


- Responsive design for desktops and mobile
- Voice input/output controls
- Modern icons and styling for an engaging experience

---

## 📦 Project Structure

```
chatapp-with-voice-and-openai-outline/
├── app.py               # Flask backend
├── static/
│   ├── css/
│   ├── js/
│   └── icons/
├── templates/
│   └── index.html
├── Dockerfile
├── requirements.txt
└── README.md
```

---

## 📚 Learn More

- [OpenAI GPT-3 Documentation](https://platform.openai.com/docs/)
- [Flask Documentation](https://flask.palletsprojects.com/)
- [Bootstrap Documentation](https://getbootstrap.com/)

---


## 👤 Author

Developed and maintained by [Mahin Shahriar](https://github.com/MahinShahriar) by the help of [IBM Skills Network](https://skills.network/)

---

*Ready to build your own voice-enabled AI assistant? Start exploring and customizing today!*
