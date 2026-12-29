# Rahul Kumar

**Senior Software Engineer · Python backend engineering & applied AI**

I work as a Senior Software Engineer on an enterprise platform for a client, with responsibilities spanning platform engineering, AI and generative AI. I’m interested in senior Python developer and AI engineer roles where I can build the service around a model as well as the model integration itself.

## What I build

| Area | What I can deliver |
| --- | --- |
| **Python APIs** | FastAPI endpoints with validated inputs, file handling and responses other applications can consume. |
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
| [Document processing for résumé evaluation](https://github.com/RahulKumar-06-08-1999/resume-ai-evaluator) | An SQS consumer and a document extraction pipeline. [Read the Python worker](https://github.com/RahulKumar-06-08-1999/resume-ai-evaluator/blob/main/cvProcessingUsingOpenai/sqs_handler.py). |
| [Insurance chatbot](https://github.com/RahulKumar-06-08-1999/Medical-Insurance-Chatbot) | A FastAPI application that connects a WebSocket conversation to a LangGraph workflow. [Explore the processing graph](https://github.com/RahulKumar-06-08-1999/Medical-Insurance-Chatbot/blob/main/medicalChatbot/medicalChatbot/chatbot/graph.py). |
| [NLP inference API](https://github.com/RahulKumar-06-08-1999/Nlp_API) | A Python prediction endpoint that takes text through validation and sentiment inference. [Inspect the endpoint](https://github.com/RahulKumar-06-08-1999/Nlp_API/blob/master/main.py). |
