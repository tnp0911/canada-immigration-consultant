# Canadian Immigration Consultant Chatbot 🍁🤖

## Table of Contents
- [Canadian Immigration Consultant Chatbot 🍁🤖](#canadian-immigration-consultant-chatbot-)
  - [Table of Contents](#table-of-contents)
    - [Project Description](#project-description)
    - [Demo](#demo)
    - [Installation](#installation)
    - [Usage](#usage)
    - [Contributors](#contributors)
    - [License](#license)

***NOTICE:***

This repository is an enhanced version of my original capstone project, which was initially built by a team of six. I independently improved the project after the capstone was completed. You can find the original project and its contributing team members here: [Immigration Consultant Capstone](https://github.com/tnp0911/immigration-consultant-capstone).

Additionally, for current deployment constraints and model availability, see [Deployment Limitations](#deployment-limitations).
### Project Description

<p align="center">
  <img src="https://github.com/user-attachments/assets/def87a39-ee15-4681-8d68-2c6a364823b4" alt="Image description" width="250"/>
</p>

**IRIS (Immigration Resources for International Students)** is a full-stack AI chatbot that delivers real-time immigration guidance using a Retrieval-Augmented Generation (RAG) system. It enables users to navigate complex IRCC (Immigration, Refugees and Citizenship Canada) policies through a conversational interface backed by a dynamic, searchable knowledge base.

International students often struggle to navigate legal documents, frequent policy updates, and long support wait times. IRIS addresses this gap by offering a reliable, user-friendly solution available 24/7.

**🔍 Key Features**
- **Large Language Model Integration (LLMs):** Delivers conversational, human-like responses to help users understand complex immigration terms and scenarios.
- **Retrieval-Augmented Generation (RAG):** Ensures answers are grounded in the most up-to-date IRCC policy documents stored in a custom, searchable vector database.
- **Multi-Agent System with LangGraph:** Applies agentic AI principles to autonomously manage tasks such as document retrieval, question answering, and dialogue flow—minimizing human intervention.
- **Dynamic Admin Panel:** Enables authorized staff to update policies and documentation in real time, ensuring accuracy and compliance as IRCC guidelines evolve.

**🛠️ Tech Stack**
- 🖥️ Streamlit – Frontend interface for chatbot and admin panel
- ⚡ FastAPI – High-performance backend API framework
- 🧲 Pinecone – Vector similarity search for document retrieval (RAG)
- 🍃 MongoDB – NoSQL database for storing user queries, sessions, and logs
- 🤗 Hugging Face – Pretrained LLMs for natural language understanding and response generation

### Demo

Live Demo: https://iris-canada.streamlit.app/

<img width="1919" height="1016" alt="Screenshot 2026-05-01 170403" src="https://github.com/user-attachments/assets/0dac7d7a-46e2-4369-9bec-5d213a04bb2e" />


#### ⚠️ Live Demo Limitations

The application is currently deployed, and most features remain accessible. However, the main AI chat functionality is temporarily unavailable.

The project originally relied on Hugging Face's free serverless Inference API for text generation. Due to changes in inference pricing and free-tier availability, maintaining hosted LLM inference now requires paid credits. Please visit [Klymentiev's blog](https://klymentiev.com/blog/huggingface-inference-api) for more information.

As this is a personal non-profit project, I currently don't have a budget for paid inference services.

The source code remains available for anyone interested in exploring or running the project locally with a compatible inference provider or locally hosted LLM. Thank you for your understanding.

### Installation
<b><i>1. Clone the repository: </i></b>

```
git clone https://github.com/Curry091104/immigration-consultant-capstone.git
```

<b><i>2. Install dependencies: </i></b>

> - Python version must be 3.11.
> - To prevent dependency conflicts, it's recommended that separate virtual environment folders for both the frontend and backend be created.
> - To leverage GPU, after running ```pip install -r requirements.txt```, please run a command to reinstall PyTorch. Check this [link](https://pytorch.org/get-started/locally/) for the installation command.

Frontend
```
cd frontend
pip install -r requirements.txt
```

Backend
```
cd backend
pip install -r requirements.txt
```

### Usage
Please note the following before running the project:
> - Ensure that your environment is activated before running the command.
> - Verify that you have a .env file with all required keys.
> - Run the backend (server) first and let it finish loading, then run the frontend (client).

To run the project, use the following command:

<b>Backend</b>

By default, the command below will run on port 8000.
```
cd backend
uvicorn app:app
```
---
Alternatively, if you want to run the backend on a different port. Please follow the steps below:

1. Open the main.py file
2. Uncomment the code
3. Change the port number (default is 8000).
4. Run the command below to start the backend server.
```
cd backend
uvicorn main:app
```

<b>Frontend</b>
```
cd frontend
streamlit run Home.py
```

### Contributors
- Tuong Nguyen Pham - [@tnp0911](https://github.com/tnp0911)
- Ngoc Quynh Nhu Nguyen - [@NhuNhuNguyen](https://github.com/NhuNhuNguyen)
- Kwok Wing Tang - [@Patrickccca](https://github.com/Patrickccca)
- Joan Suaverdez - [@jsuaverd](https://github.com/jsuaverd)
- Huaye Zhan - [@howardzhan12](https://github.com/howardzhan12)
- Dongheun Yang - [@DongheunDanielYang](https://github.com/DongheunDanielYang)

### License
This project is licensed under the [Creative Commons Attribution-NonCommercial 4.0 International License](LICENSE)
