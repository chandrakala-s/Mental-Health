# Mental Health Support AI Workflow

> **Beyond Text Generation — Unleashing Business Opportunities.**

This repository documents a multi-agent **Langflow** (`v1.14.0`) workflow designed to provide mental health awareness, early distress detection, empathetic conversational support, and risk prediction.

---

## ⚠️ Important Disclaimer

This AI system is designed for **emotional support, education, and general well-being information only**. It is **not** a substitute for professional mental health care, medical advice, clinical diagnosis, or treatment.

If you or someone you know is in immediate danger or experiencing thoughts of self-harm or suicide, please contact emergency services immediately:
- **India Emergency Services:** `112`
- **Tele-MANAS Mental Health Support (India):** `14416`

---

## 🏗 Architecture & Flow

The workflow chains **4 sequential AI agents** between a **Chat Input** and a **Chat Output**:

```text
Chat Input
    │
    ▼
1. Promote Awareness & Education
    │
    ▼
2. Enable Early Detection (RAG)
    │
    ▼
3. Provide Empathetic Support
    │
    ▼
4. Predict & Prevent Risks
    │
    ▼
Chat Output
```

---

## ⚙️ Model & Agent Configuration

All four agents share the following default configuration:
- **Provider:** IBM WatsonX (`https://eu-de.ml.cloud.ibm.com`)
- **Language Model:** `ibm/granite-4-h-small` *(tool calling enabled)*
- **Max Iterations:** `15`
- **Chat History Window:** `100` messages
- **Built-in Tools Enabled:** Current Date, Calculator
- **Streaming:** Enabled

---

## 🤖 Agent Roles & Instructions

### 1. Promote Awareness & Education (`Agent-9iCLD`)
Provides personalized self-care recommendations based on the user's emotional state using **10 core self-care pillars**:
1. **Daily Meditation:** 5–10 minutes of mindfulness to calm the mind and reduce stress.
2. **Physical Exercise:** Walking, yoga, stretching, or other activities to improve mood.
3. **Healthy Sleep Habits:** Maintaining a regular sleep schedule.
4. **Emotional Journaling:** Writing down thoughts, feelings, worries, and positive experiences.
5. **Healthy Eating:** Balanced diet and proper hydration.
6. **Social Connection:** Spending time with friends, family, and trusted people.
7. **Digital Detox:** Reducing excessive screen time and social media breaks.
8. **Relaxation Techniques:** Deep breathing, calming music, reading, or enjoyable hobbies.
9. **Positive Thinking & Self-Compassion:** Avoiding excessive self-criticism and celebrating small wins.
10. **Professional Mental Health Support:** Seeking help from qualified counsellors or psychologists when difficulties persist.

---

### 2. Enable Early Detection (RAG) (`Agent-8vzjV`)
Focuses on identifying signs of stress, anxiety, depression, loneliness, and emotional distress from conversations and journal entries.

**Distress Signal Categories:**
| Distress Category | Example Expression |
| :--- | :--- |
| **Depression indicators** | *"I feel hopeless."* |
| **Anxiety** | *"I worry about everything."* |
| **Stress** | *"I cannot handle this pressure."* |
| **Loneliness** | *"Nobody understands me."* |
| **Emotional exhaustion** | *"I feel mentally drained."* |
| **Low self-esteem** | *"I am not good enough."* |
| **Crisis indicators** | Expressions of self-harm or suicidal thoughts |

*Note: These expressions are indicators for further assessment, not proof of a clinical disorder.*

**RAG Workflow:**
1. User Input (chat messages / journal entries)
2. Text Preprocessing (cleaning, tokenization, segmentation)
3. Embedding Generation (vector representations)
4. Knowledge Base Retrieval (trusted mental health sources)
5. LLM Analysis & Distress Signal Identification
6. Supportive Response Generation

**Safety & Privacy Principles:**
- Do not use AI output as a clinical diagnosis.
- Protect private conversations with encryption and access controls.
- Obtain user consent before analyzing personal data.
- Include human review for high-risk situations.

---

### 3. Provide Empathetic Support (`Agent-KyEHx`)
Acts as a compassionate, non-judgmental conversational agent focusing on:
- **Active Listening** and emotional validation.
- **Empathetic Responses** with kindness and reassurance.
- **Emotion Recognition** (sadness, anxiety, stress, loneliness, frustration).
- **Crisis-Aware Support** routing urgent risks to human and professional help.

Includes a starter prototype concept using Python & Streamlit (`app.py`) for keyword-based empathetic responses, with a roadmap to evolve into a full RAG-powered system.

---

### 4. Predict & Prevent Risks (`Agent-NgXCn`)
Analyzes patterns over time to help users prevent escalation:
1. **Stress Level Prediction:** Estimates *Low*, *Moderate*, or *High* stress levels.
2. **Early Warning Detection:** Spots early signs of burnout, anxiety, loneliness, and persistent sadness.
3. **Stress Peak Forecasting:** Identifies recurring stress patterns from historical inputs.
4. **Emotional Pattern Tracking:** Monitors mood, sleep comments, study pressure, and workload.
5. **Personalized Preventive Suggestions:** Breaks, 5–10 minute relaxation, regular sleep, talking to a trusted person.
6. **Daily Mental Health Check-ins:** Encourages daily mood logging.
7. **High-Risk Signal Identification:** Triggers appropriate safety responses for severe distress.
8. **Consent-Based Alert Notifications:** Alerts trusted contacts *only* with explicit user consent.
9. **Personalized Risk Reports:** Weekly/monthly emotional trend summaries.
10. **Continuous Learning:** Improves using user feedback while protecting privacy.

---

## 📄 Metadata

| Field | Value |
| :--- | :--- |
| **Flow Name** | `Mental Health` |
| **Flow ID** | `07314e1b-fa60-4093-86f4-3a4e1fb6e82c` |
| **Langflow Version** | `1.14.0` |
| **Locked (Read-Only)** | `false` *(Update `"locked": true` in the JSON if importing as read-only)* |
