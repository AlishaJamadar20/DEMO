# AI Agent 
This is my first Git Repo




# IBM-AI-AGENT


# 🥗 NutriAI — AI Nutrition Agent

> An AI-powered nutrition assistant designed to provide personalized nutrition guidance, meal recommendations, healthy recipes, hydration guidance, and wellness insights.

## 📌 Overview

**NutriAI** is an AI Nutrition Agent developed as part of an IBM AI Agent project.

The application combines an interactive web interface with an AI-powered conversational agent to help users explore nutrition-related information and receive personalized recommendations based on their goals and preferences.

The project demonstrates how AI agents can be integrated into a modern web experience to provide interactive and intelligent assistance.

---

## ✨ Features

### 🥦 Smart Meal Recommendations
Provides personalized meal suggestions based on the user's nutritional goals and preferences.

### 🔥 Calorie & Nutrition Guidance
Helps users understand calorie intake and basic nutritional requirements.

### 💧 Hydration Guidance
Provides recommendations and reminders to encourage healthy hydration habits.

### 📊 Nutrition Insights
Presents nutrition-related information through a simple and intuitive dashboard-style interface.

### 🤖 AI Nutrition Assistant
Users can interact with the embedded AI agent to ask nutrition-related questions and receive AI-generated responses.

### 🍽️ Healthy Recipe Suggestions
Helps users discover meal and recipe ideas aligned with their dietary preferences.

### 📱 Responsive Design
The interface is designed to work across desktop, tablet, and mobile screen sizes.

---

## 🧠 AI Agent

The project integrates an AI agent using **IBM watsonx Orchestrate**.

The AI agent is embedded directly into the NutriAI website, allowing users to interact with the assistant without leaving the application.

### Agent Capabilities

The NutriAI agent can be designed to assist users with:

- Nutrition-related questions
- Meal recommendations
- Healthy food suggestions
- Dietary preferences
- Calorie-related guidance
- Hydration suggestions
- Healthy recipe ideas
- General wellness information

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Website structure |
| CSS3 | Styling and responsive design |
| JavaScript | Interactive functionality and AI agent integration |
| IBM watsonx Orchestrate | AI agent platform |
| IBM Cloud | Cloud-based AI agent deployment |
| Google Fonts | Typography |

---

## 🏗️ Project Architecture

```text
                    ┌─────────────────────┐
                    │      User           │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │   NutriAI Website   │
                    │   HTML + CSS + JS    │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  IBM AI Agent       │
                    │ watsonx Orchestrate │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │ AI-generated        │
                    │ Nutrition Guidance  │
                    └─────────────────────┘

