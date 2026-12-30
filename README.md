<h1><picture><source media="(max-width: 600px)" srcset="assets/innovation-hub-mobile.png"><img src="assets/innovation-hub.png" width="100%" alt="Rahul Kumar · Innovation Hub · Field engineering and applied AI"></picture></h1>

<p>I’m <strong>Rahul Kumar</strong>. I take on problems before the answer is clear. I work with the people facing them to decide what needs to change, whether that’s a process, an integration, or something new. I stay until it works in practice.</p>

<p><a href="https://rahulkumar-06-08-1999.github.io/"><strong>Explore my portfolio ↗</strong></a> &nbsp;·&nbsp; <a href="#featured-ai-projects">AI projects</a> &nbsp;·&nbsp; <a href="#trace-an-api-request">Trace an API request</a> &nbsp;·&nbsp; <a href="#compare-models">Compare models</a> &nbsp;·&nbsp; <a href="#moodle-plugins">Moodle plugins</a> &nbsp;·&nbsp; <a href="#try-a-live-tool">Try a live tool</a></p>

<h2>Featured AI projects</h2>

<h3><a href="https://github.com/RahulKumar-06-08-1999/resume-ai-evaluator">resume-ai-evaluator</a></h3>
<p>A FastAPI document-processing pipeline for evaluating résumés against a job description. Amazon SQS lets the upload finish while a worker extracts text and prepares structured results. <a href="https://github.com/RahulKumar-06-08-1999/resume-ai-evaluator/blob/main/cvProcessingUsingOpenai/sqs_handler.py">Follow the queue worker</a>.</p>

<h3><a href="https://github.com/RahulKumar-06-08-1999/Medical-Insurance-Chatbot">Medical-Insurance-Chatbot</a></h3>
<p>A real-time insurance chatbot that connects a WebSocket conversation to a LangGraph workflow. <a href="https://github.com/RahulKumar-06-08-1999/Medical-Insurance-Chatbot/blob/main/medicalChatbot/medicalChatbot/chatbot/graph.py">Explore the conversation graph</a>.</p>

<h2>Trace an API request</h2>

<p>Which team should handle an incoming support email? My <a href="https://github.com/RahulKumar-06-08-1999/ticket-classification-api"><strong>FastAPI ticket classifier</strong></a> reads an Outlook message and uses Phi-3 through Ollama to suggest a department and priority.</p>

<p><a href="https://github.com/RahulKumar-06-08-1999/ticket-classification-api/blob/main/ticketClassification/main.py"><picture><source media="(max-width: 600px)" srcset="assets/request-path-mobile.png"><img src="assets/request-path.png" width="100%" alt="Implementation of POST /process-msg-file. FastAPI accepts an Outlook file, the parser extracts its subject and body, and a local model suggests routing."></picture></a></p>

<details><summary><strong>Send a request on a local setup</strong></summary>
<p>With the API running at <code>127.0.0.1:8000</code> and its local model configured, replace <code>example.msg</code> with a synthetic test message:</p>
<pre><code>curl -F "file=@example.msg" http://127.0.0.1:8000/process-msg-file</code></pre>
<p><a href="https://github.com/RahulKumar-06-08-1999/ticket-classification-api/blob/main/ticketClassification/utils/msg_utils.py">Read the message parser</a> · <a href="https://github.com/RahulKumar-06-08-1999/ticket-classification-api/blob/main/ticketClassification/main.py">Inspect the endpoint</a></p>
</details>

<h2>Inside three projects</h2>

<h3>Résumé evaluation across a queue boundary</h3>
<p>How do you score a scanned résumé against a job description when the upload request has already ended? A worker reads the candidate and job details from Amazon SQS. It extracts text directly from digital PDFs and Word files, and sends scanned PDFs to Amazon Textract for OCR. The evaluation step asks an OpenAI model for a score and justification across criteria such as skills alignment and relevant experience. The worker sends the structured result to an output queue so the next service can consume it.</p>
<p><a href="https://github.com/RahulKumar-06-08-1999/resume-ai-evaluator/blob/main/cvProcessingUsingOpenai/sqs_handler.py">Receive the job</a> · <a href="https://github.com/RahulKumar-06-08-1999/resume-ai-evaluator/blob/main/cvProcessingUsingOpenai/resumePreprocessing.py">Choose the extraction path</a> · <a href="https://github.com/RahulKumar-06-08-1999/resume-ai-evaluator/blob/main/cvProcessingUsingOpenai/openai_handler.py">Inspect the evaluation fields</a> · <a href="https://github.com/RahulKumar-06-08-1999/resume-ai-evaluator/blob/main/cvProcessingUsingOpenai/candidate_processor.py">Publish the result</a></p>

<h3>A chat that can look up an insurance premium</h3>
<p>A premium question can take several turns to answer. The WebSocket handler assigns a thread ID to each connection. LangGraph keeps the conversation state and routes between the model and a Python lookup tool. When the model calls the tool, it filters the premium data using inputs such as age and coverage option, then returns the result to the model for the reply. The lookup is a good place to see which decisions belong to Python and which belong to the model.</p>
<p><a href="https://github.com/RahulKumar-06-08-1999/Medical-Insurance-Chatbot/blob/main/medicalChatbot/medicalChatbot/chatbot/websocket.py">Follow a WebSocket message</a> · <a href="https://github.com/RahulKumar-06-08-1999/Medical-Insurance-Chatbot/blob/main/medicalChatbot/medicalChatbot/chatbot/graph.py">Trace the model and tool loop</a> · <a href="https://github.com/RahulKumar-06-08-1999/Medical-Insurance-Chatbot/blob/main/medicalChatbot/medicalChatbot/chatbot/tools.py">Inspect the premium lookup</a></p>

<h3>Railway status from two kinds of web page</h3>
<p>A train-running-status request and a passenger booking enquiry need different extraction paths. The train endpoint fetches an HTML page with Requests and parses it with Beautiful Soup. The PNR endpoint opens the page in a browser, then reads the passenger-status table after it renders. Both expose the result through FastAPI as JSON. Together they show how I turn data built for a screen into data another application can use.</p>
<p><a href="https://github.com/RahulKumar-06-08-1999/Train-Status-and-PNR-Scraper-FastAPI/blob/main/TrainDatascrapping.py">Trace the train-status endpoint</a> · <a href="https://github.com/RahulKumar-06-08-1999/Train-Status-and-PNR-Scraper-FastAPI/blob/main/PNR_Status_Scrapping.py">Read the PNR and passenger-status parser</a></p>

<h2>Compare models</h2>

<p>My machine learning work spans classification, regression and clustering. I use held-out data, compare tree ensembles and boosting methods, and inspect class-level errors. Here are three public experiments you can explore.</p>

<ul>
<li><strong>Classify text.</strong> Compare TF-IDF, supervised fastText and bidirectional LSTMs in the <a href="https://github.com/RahulKumar-06-08-1999/NLP">NLP notebook collection</a>. <a href="https://github.com/RahulKumar-06-08-1999/NLP/blob/main/NLP%20Assignment2.ipynb">Explore the text classification assignment</a> or inspect the separate <a href="https://github.com/RahulKumar-06-08-1999/Nlp_API">text inference API</a>.</li>
<li><strong>Classify or locate an object.</strong> Start with the <a href="https://github.com/RahulKumar-06-08-1999/COMPUTER-VISION/blob/main/Project_CNN_Fashion_MNIST.ipynb">Fashion-MNIST CNN</a>, then explore ResNet50 and YOLO in the <a href="https://github.com/RahulKumar-06-08-1999/COMPUTER-VISION">computer vision notebooks</a>.</li>
<li><strong>Classify embeddings.</strong> The <a href="https://github.com/RahulKumar-06-08-1999/FaceNetProject">FaceNet experiment</a> includes examples and observations about overfitting. <a href="https://github.com/RahulKumar-06-08-1999/FaceNetProject/blob/master/Facenet_Tensorflow-main/classifier.py">Inspect the linear SVM</a>.</li>
</ul>

<h2>Moodle plugins</h2>

<p>I created and maintain two open-source Moodle plugins. Try the browser demos with fictional data, then follow the installation guides on your own test site.</p>

<table>
<thead><tr><th align="left">Project</th><th align="left">Try it in your browser</th><th align="left">Setup</th></tr></thead>
<tbody>
<tr><td><a href="https://github.com/RahulKumar-06-08-1999/moodle-mod_xapitrail"><strong>xAPI Trail</strong></a></td><td><a href="https://rahulkumar-06-08-1999.github.io/moodle/xapi-trail/#demo">Filter a training group and export a sample CSV</a></td><td><a href="https://rahulkumar-06-08-1999.github.io/moodle/xapi-trail/#install">Install the activity</a></td></tr>
<tr><td><a href="https://github.com/RahulKumar-06-08-1999/moodle-theme_taalfolio"><strong>Taalfolio</strong></a></td><td><a href="https://rahulkumar-06-08-1999.github.io/moodle/taalfolio/#demo">Adjust course text, spacing and dark mode</a></td><td><a href="https://rahulkumar-06-08-1999.github.io/moodle/taalfolio/#install">Set up the theme</a></td></tr>
</tbody></table>

<p>Both projects are in beta. <a href="https://rahulkumar-06-08-1999.github.io/moodle/">View compatibility and review status</a> · <a href="https://rahulkumar-06-08-1999.github.io/moodle/#roadmap">Explore the roadmap</a></p>

<h2>Try a live tool</h2>

<p>I built <a href="https://easy-registration.com/"><strong>Easy Registration</strong></a> in Next.js and deployed it on Netlify. Two tasks visitors can finish directly in the browser:</p>

<table>
<thead><tr><th align="left">Task</th><th align="left">Open the tool</th></tr></thead>
<tbody>
<tr><td>Split the tax from an inclusive amount or add it to a base price.</td><td><a href="https://easy-registration.com/tools/gst-calculator">GST calculator</a></td></tr>
<tr><td>Prepare a custom sale bill.</td><td><a href="https://easy-registration.com/tools/invoice-generator">Invoice generator</a></td></tr>
</tbody></table>

<p>For an inspectable frontend, see my <a href="https://github.com/RahulKumar-06-08-1999/patna-ac-service-frontend">Next.js local-service site</a>. Its service pages and mobile contact flow come from a static export.</p>

<details><summary><strong>Engineering practice</strong></summary>
<p>I write Python services that work with text and documents. I build REST APIs with Django REST Framework and FastAPI in Python, and with Express in Node.js. I work with Moodle LMS portals and am familiar with Celery for background tasks and Redis for caching.</p>
<p>I generate images with diffusion models and integrate language models through authenticated APIs. My work includes document processing, NLP inference, web scraping and real-time chat with LangGraph and WebSockets.</p>
</details>
