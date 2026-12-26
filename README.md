
# NeuroDaily 🧠

### AI-Powered Telegram Assistant for Cognitive Exercises

NeuroDaily is a bilingual Telegram assistant prototype designed to provide users with cognitive exercises and science-based learning experiences. The project explores the use of Large Language Models (LLMs) and workflow automation to create an interactive, personalized experience.

## Project Status

**Prototype — Currently Inactive** ❌️

The Telegram prototype is currently inactive because the n8n trial period has ended. The exported workflow is included in this repository for documentation and review.

## Key Features

- **Bilingual Interaction:** Initial onboarding and language selection for English and Persian.
- **User Onboarding:** Collection of user preferences and cognitive training goals.
- **Personalized Exercises:** Generation of cognitive exercises using an LLM.
- **Exercise Preferences:** Options for online and offline exercises.
- **Interactive Experience:** Telegram-based menus, user selections, and answer feedback.
- **User Data Handling:** Storage and retrieval of user profiles and exercise-related information using n8n Data Tables.

## Workflow Overview

The project uses n8n to connect Telegram, an LLM, and data-handling components into an automated workflow.

The main workflow includes:

1. Receiving Telegram updates and identifying user actions.
2. Handling onboarding, language selection, and user preferences.
3. Retrieving and updating user profile information.
4. Generating cognitive exercises using an LLM.
5. Validating generated exercises before delivery.
6. Managing exercise delivery and interactive user responses.

## Tech Stack

- **Workflow Automation:** n8n
- **Messaging Platform:** Telegram Bot API
- **Language Model:** OpenAI Chat Model
- **Data Handling:** n8n Data Tables
- **Programming:** JavaScript (n8n Code nodes)
- **AI Concepts:** LLMs, Prompt Engineering, AI Agents

## Repository Structure

```text
NeuroDaily/
│
├── README.md
└── NeuroDaily_Telegram_Onboarding_PUBLIC.json
```

## Workflow Notes 📝

The exported workflow is provided as a sanitized reference for review and learning purposes.

To run it in a new n8n environment, the required Telegram and OpenAI credentials must be configured, and the referenced Data Table must be recreated and connected. The workflow has not been packaged as a one-click deployment.

## Development Goals

NeuroDaily was created as a practical learning project to explore:

- Designing AI-powered Telegram interactions.
- Building automated workflows with n8n.
- Using LLMs to generate structured cognitive exercises.
- Managing user preferences and interaction states.
- Experimenting with bilingual AI-assisted experiences.

## Project Preview

The following screenshots demonstrate the Telegram interface
and selected interactions from the NeuroDaily prototype.

> Note: The prototype is currently inactive because the
> n8n trial period has ended.

| Onboarding | User Goals | Cognitive Exercise |
|:---:|:---:|:---:|
| ![Onboarding](https://github.com/user-attachments/assets/38426df6-dac0-4c27-928b-2c9f5d60d363) | ![User Goals](https://github.com/user-attachments/assets/8e78ee65-fa39-4298-a971-159eaf72fd50) | ![Exercise](https://github.com/user-attachments/assets/8bb8a0d6-1be8-479f-a353-b527910d1a58) |



## 🤍 Acknowledgements

This project is part of my learning journey in Artificial Intelligence and Workflow Automation.

💮 Special thanks to [Parnian Institute](https://trainingsitedesign.ir/) for providing the foundation for my learning in Front-end Development and Artificial Intelligence, and to **Parsa Ghorbanian** for his guidance and contribution to my Front-end development an AI journey.

💮 **Developed by:** Reyhaneh Ghalambor  
💮 **Development Period:** November 2026
