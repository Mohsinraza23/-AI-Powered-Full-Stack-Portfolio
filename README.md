# 🤖 AI-Powered Full-Stack Portfolio

A **professional, secure, low-token, AI-enhanced full-stack portfolio** built with modern tools and an AI agent.
This project is designed to be **production-ready**, **YouTube-friendly**, and **easy to understand** for learners.

---

## 🚀 Tech Stack

### ✅ Must Have

* **Next.js + TypeScript** — Frontend
* **FastAPI** — Backend
* **OpenAI Agent SDK** — Agent framework
* **Gemini 2.5 Flash (Free API)** — AI model

### 🟡 Optional (Future-ready)

* SQLite / JSON — Data storage
* Email API — Contact form
* Vercel — Frontend deployment
* Docker — Backend deployment

---

## 🧠 Project Architecture

```
User
 ↓
Next.js (Frontend)
 ↓
FastAPI (Backend)
 ↓
AI Agent (OpenAI Agent SDK)
 ↓
Gemini 2.5 Flash (Free)
```

* **Frontend** handles UI/UX only
* **Backend** manages data, contact form, and AI agent
* **Agent** generates portfolio content and assists users
* **API keys are stored securely in environment variables**

---

## 🔒 Security Note (Important)

* API keys are **never** included in prompts, code, or frontend
* Secrets are stored in **environment variables (.env / Docker / Hosting dashboard)**
* This makes the project **safe for GitHub & public sharing**

---

## 📐 `/sp.constustion`

Defines the **architecture and structure** of the portfolio.

```text
/ sp.constustion
project_name: "AI-Powered Full-Stack Portfolio"

objective:
    Build a clean, fast, professional developer portfolio enhanced with an AI agent.
    Keep generation lightweight, secure, and production-ready.

owner:
    name: Mohsin Raza
    title: Full Stack Developer & AI Engineer
    profile_image: "profile.jpg"
    logo: "logo.svg"

frontend:
    framework: Next.js
    language: TypeScript
    styling: Tailwind CSS
    design:
        style: minimal, modern, professional
        responsiveness: true
        animations: subtle only
        accessibility: standard
        seo: enabled

backend:
    framework: FastAPI
    responsibilities:
        - Serve portfolio data
        - Handle contact form
        - Connect AI agent
    storage: JSON (extensible to SQLite)

agent:
    sdk: OpenAI Agent SDK
    model: Gemini 2.5 Flash
    purpose: content generation and assistance
    reasoning: light
    memory: disabled
    security:
        secrets_from_env: true
        no_keys_in_prompts: true

sections:
    - Hero
    - About
    - Skills
    - Projects
    - Contact
    - Footer

deployment:
    frontend: Vercel
    backend: Docker
```

---

## 🧩 `/sp.specify`

Controls **content quality, behavior, and token usage**.

```text
/ sp.specify
global_guidelines:
    tone: professional and friendly
    language: simple English
    verbosity: low
    token_usage: minimal
    avoid_marketing_fluff: true

section_rules:

    Hero:
        - Show name, role, short tagline
        - Display profile image
        - Use at most one emoji
        - Include one call-to-action button

    About:
        - Maximum 4 lines
        - Explain expertise and focus
        - No storytelling or filler text

    Skills:
        - Group skills into Frontend, Backend, Tools
        - Prefer icons or lists over sentences
        - Keep concise

    Projects:
        - Exactly 3 projects
        - For each project include:
            • title
            • one-line description
            • tech stack
            • link

    Contact:
        - Simple contact form
        - Display email and LinkedIn
        - Short friendly closing line

    Footer:
        - Minimal layout
        - Copyright text only

agent_behavior:
    - Be concise and accurate
    - Do not exaggerate skills
    - Generate clean, readable output
    - Never request or mention API keys
```

---

## ▶️ How It Works

1. Agent reads `/sp.constustion`
2. Agent follows `/sp.specify`
3. `/sp.implement` generates frontend + backend code
4. Portfolio runs with **low tokens, high performance**

---

# 🎥 YouTube Video Script (Short & Clear)

### 🎬 Intro

"In this video, we are building a **professional AI-powered full-stack portfolio** using modern tools and a free AI model."

---

### 🧠 What We’re Building

"This is not a simple website. It includes:

* Next.js frontend
* FastAPI backend
* An AI agent using OpenAI Agent SDK
* Gemini 2.5 Flash — a free and fast AI model"

---

### 🧱 Architecture Explanation

"The frontend talks to FastAPI, FastAPI talks to the AI agent, and the agent uses Gemini — all securely. API keys are stored in environment variables, not in code."

---

### 🤖 Why AI Agent?

"The agent helps generate portfolio content like About, Skills, and Projects, using very few tokens and clean prompts."

---

### 🔐 Security Best Practice

"We never expose API keys in frontend or prompts. Everything is secure and production-ready."

---

### 🚀 Final Result

"At the end, we get a fast, professional, AI-powered portfolio that we can deploy, share on GitHub, and show to recruiters."

---

### ✅ Outro

"If you like this project, don’t forget to like, subscribe, and check the GitHub repository."

---

## ⭐ Author

**Mohsin Raza**
Full Stack Developer & AI Engineer
