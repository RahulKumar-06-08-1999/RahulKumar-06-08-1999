# Rahul Kumar

I write Python services that work with text and documents. I build REST APIs with Django REST Framework and FastAPI in Python, and with Express in Node.js. I work with Moodle LMS portals and am familiar with Celery for background tasks and Redis for caching.

I generate images with diffusion models and integrate large language models through authenticated APIs. I use those integrations to extract structured data from documents and build real-time chat with LangGraph and WebSockets. Here you’ll also find a document-processing pipeline, a support-ticket classifier that runs a language model locally, and a web scraping API for railway data.

## What I build

| Area | Examples from my repositories |
| --- | --- |
| **Backend REST APIs** | FastAPI endpoints for file processing and Express routes for users, profiles and posts backed by MongoDB. |
| **Web scraping** | Python scrapers that extract train-status and booking information and expose it through FastAPI endpoints. |
| **Applied AI & NLP** | Text classification services, local model inference with Ollama and multi-step conversational workflows with LangGraph. |
| **Document processing** | Python workers that consume Amazon SQS messages and extract text from documents using PDF parsing or Amazon Textract. |

## Inside one project

A support engineer receives an Outlook message and needs to decide which team should handle it. My ticket classification API takes a `.msg` file, reads its subject and body, and asks a local Phi-3 model to suggest the department and priority.

<a href="https://github.com/RahulKumar-06-08-1999/ticket-classification-api/blob/main/ticketClassification/main.py"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/triage-dark.png">
  <img src="assets/triage-light.png" alt="Ticket classification flow. An Outlook message enters the FastAPI service. Ollama runs Phi-3 locally and returns a suggested department and priority.">
</picture></a>

[Read the API implementation](https://github.com/RahulKumar-06-08-1999/ticket-classification-api/blob/main/ticketClassification/main.py) · [Inspect the message parser](https://github.com/RahulKumar-06-08-1999/ticket-classification-api/blob/main/ticketClassification/utils/msg_utils.py)

## More public work

| Project | What you can inspect |
| --- | --- |
| [NodeSocial API](https://github.com/RahulKumar-06-08-1999/NodeSocial-API) | An Express backend with separate routes for users, profiles and posts. [See how the routes fit together](https://github.com/RahulKumar-06-08-1999/NodeSocial-API/blob/main/backend/server.js). |
| [Train status and PNR scraper](https://github.com/RahulKumar-06-08-1999/Train-Status-and-PNR-Scraper-FastAPI) | A FastAPI project for extracting railway data. [Read the train-status scraper](https://github.com/RahulKumar-06-08-1999/Train-Status-and-PNR-Scraper-FastAPI/blob/main/TrainDatascrapping.py) or [inspect the booking-status endpoint](https://github.com/RahulKumar-06-08-1999/Train-Status-and-PNR-Scraper-FastAPI/blob/main/PNR_Status_Scrapping.py). |
| [Document processing for résumé evaluation](https://github.com/RahulKumar-06-08-1999/resume-ai-evaluator) | An SQS consumer and a document extraction pipeline. [Read the Python worker](https://github.com/RahulKumar-06-08-1999/resume-ai-evaluator/blob/main/cvProcessingUsingOpenai/sqs_handler.py). |
| [Insurance chatbot](https://github.com/RahulKumar-06-08-1999/Medical-Insurance-Chatbot) | A FastAPI application that connects a WebSocket conversation to a LangGraph workflow. [Explore the processing graph](https://github.com/RahulKumar-06-08-1999/Medical-Insurance-Chatbot/blob/main/medicalChatbot/medicalChatbot/chatbot/graph.py). |
| [NLP inference API](https://github.com/RahulKumar-06-08-1999/Nlp_API) | A Python prediction endpoint that takes text through validation and sentiment inference. [Inspect the endpoint](https://github.com/RahulKumar-06-08-1999/Nlp_API/blob/master/main.py). |
