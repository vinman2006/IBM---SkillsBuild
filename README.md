# AI-Powered Study Agent 📚🤖

An intelligent, multi-agent academic assistant built with **IBM watsonx.ai**, **IBM Granite Models**, **Langflow**, and **Retrieval-Augmented Generation (RAG)**. The Study Agent acts as a proactive digital tutor—delivering personalized study plans, real-time progress tracking, and exam-readiness guidance.

---

## 🎯 Problem Statement

### The Challenge
Consistent learning is the foundation of academic success, but students often struggle with **study planning, time management, and tracking concept mastery**. Information about syllabi, exam-specific preparation, and reliable study materials is scattered across too many sources. Without **personalized, real-time guidance**, many fail to maintain balanced study schedules or effectively close their knowledge gaps.

### The Objective
Build an **AI-powered Study Agent** that delivers **personalized learning insights and academic guidance** for students, study groups, and educators through a modular, multi-agent architecture.

---

## 💡 Proposed Solution

Rather than relying on a static chatbot, the Study Agent uses a **multi-agent Agentic AI approach** combined with a **RAG pipeline** to retrieve verified academic data (official syllabi, textbooks, and past exam papers) stored in a vector database.

### Multi-Agent Architecture
The system coordinates four specialized agents working collaboratively:

| Agent | Responsibility |
| :--- | :--- |
| **Knowledge Retrieval Agent** | Fetches and summarizes verified syllabus topics, notes, formulas, and reference materials using RAG. |
| **Study Planner Agent** | Generates personalized timetables based on academic year, subjects, exam dates, learning pace, and target scores. |
| **Academic Advisory Agent** | Provides exam readiness suggestions and targeted revision strategies (e.g., unit-test prep, viva practice, backlog-clearing plans). |
| **Progress Log & Feedback Agent** | Allows users to log completed topics via text, voice, or images and delivers instant mastery analysis with actionable feedback. |

---

## ✨ Key Features & Novelty

* **Multi-Agent Intelligence** – Specialized agents collaborate for accurate, context-aware academic guidance.
* **RAG-Based Accuracy** – Fetches real data first before generating answers, minimizing hallucinations and ensuring trustworthy study material.
* **Hyper-Personalization** – Adapts study schedules to each student's academic year, subjects, learning pace, and target scores.
* **Real-Time Feedback Loop** – Continuously updates recommendations based on daily study logs and quiz results.
* **Multi-Modal Input** – Supports text, voice, and image-based topic tracking for effortless usability.
* **Visualization Dashboard** – Tracks daily/weekly study hours, highlights topic deficiencies, and displays progress toward academic goals (built with Streamlit or React).
* **Enterprise-Ready & Scalable** – Powered by IBM watsonx.ai and Granite models for reliable deployment and AI governance.

---

## 🛠️ Technology Stack

* **Orchestration:** Watsonx Orchestrate / IBM Bob / Langflow
* **Foundation Models:** IBM Granite Models (e.g., `ibm-granite-3-2-8b`) for reasoning, summarization, and personalization
* **AI Platform & Governance:** IBM watsonx.ai (model deployment, embeddings, and AI governance)
* **Cloud Infrastructure:** IBM Cloud (reliable, secure, and scalable deployment environment)
* **Data Retrieval:** Retrieval-Augmented Generation (RAG) with a Vector Database
* **Frontend Dashboard:** Streamlit / React

---

## 🚀 Getting Started

### Prerequisites
* An **IBM Cloud** account with access to **IBM watsonx.ai** and **Granite Models**
* **Python 3.10+** (for backend/Streamlit) or **Node.js 18+** (for React dashboard)
* **Langflow** or **watsonx Orchestrate** environment

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/study-agent.git
   cd study-agent
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure environment variables**
   Create a `.env` file in the root directory and add your credentials:
   ```env
   WATSONX_APIKEY=your_ibm_cloud_api_key
   WATSONX_PROJECT_ID=your_watsonx_project_id
   WATSONX_URL=https://us-south.ml.cloud.ibm.com
   MODEL_ID=ibm/granite-3-2-8b-instruct
   ```

4. **Run the application**
   ```bash
   streamlit run app.py
   ```

---

## 📈 Roadmap

- [ ] Integrate calendar syncing (Google Calendar / Outlook) for automated study reminders
- [ ] Add collaborative study-group mode for peer progress tracking
- [ ] Expand multi-modal support for handwritten note OCR and automatic flashcard generation
- [ ] Deploy live analytics dashboard on IBM Cloud Code Engine

---

## 👤 Author

**Vineet Ravi Mandhalkar**  
Computer Science & Engineering, K.D.K. College of Engineering  
📧 vineet.mandhalkar@gmail.com

---

## 📄 License

This project is licensed under the MIT License. See the `LICENSE` file for details.
