# SmartMail-Assistant

# 📧 Email Reply Generator – Chrome Extension

The **Email Reply Generator** is an intelligent **Chrome Extension** built with **Spring Boot** and powered by **Google Gemini AI**. It automatically generates smart, context-aware email responses to help users reply faster and more professionally — right from their browser.

---
<img width="1280" height="800" alt="Image" src="https://github.com/user-attachments/assets/f474bfbf-d025-4561-b234-da5cc723bb06" />
## 🚀 Features

* ✉️ **AI-Powered Replies:** Generates accurate and context-relevant responses using Gemini API.
* 🧠 **Natural Language Understanding:** Understands tone, intent, and sentiment of incoming emails.
* ⚡ **One-Click Suggestions:** Quickly generate replies from your browser without switching tabs.
* 🎨 **Clean & Lightweight UI:** Simple Chrome extension popup for fast use.
* 🌐 **RESTful Backend:** Spring Boot server powers the AI response generation.

---

## 🛠️ Tech Stack

* **Backend:** Spring Boot (Java)
* **AI Integration:** Google Gemini API
* **Frontend:** HTML, CSS, JavaScript (Manifest V3 for Chrome Extension)
* **Build Tool:** Maven / Gradle
* **Version Control:** Git & GitHub

---


### 2️⃣ Chrome Extension Setup

1. Open **chrome://extensions/** in your browser.
2. Enable **Developer Mode** (top-right).
3. Click **Load unpacked** and select your `extension/` folder.
4. The extension icon will appear in your toolbar.

---

## 🧩 API Endpoint Example

**POST** `/api/generate-reply`

**Request:**

```json
{
  "emailContent": "Hi, could you please share the project update?"
}
```

**Response:**

```json
{
  "generatedReply": "Sure! Here's the latest update on the project..."
}
```

---

## 🔮 Future Enhancements

* Add tone options (formal, friendly, concise).
* Multi-language reply support.
* Gmail API integration for direct automatic replies.

---

## 👨‍💻 Author

**Prajakt Ingole**
Full Stack Java Developer | AI Enthusiast
[LinkedIn](https://www.linkedin.com/in/prajakt-ingole-034614252/)

---

