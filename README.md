<h1><picture><source media="(max-width: 600px)" srcset="assets/masthead-mobile.png"><img src="assets/masthead.png" width="100%" alt="Rahul Kumar · Field engineering and applied AI"></picture></h1>

<p>I take on problems before the answer is clear. I work with the people facing them to decide what needs to change, whether that’s a process, an integration, or something new. I stay until it works in practice.</p>

<h2>Selected work</h2>

<p><a href="https://github.com/RahulKumar-06-08-1999/ticket-classification-api"><picture><source media="(max-width: 600px)" srcset="assets/ticket-mobile.png"><img src="assets/ticket.png" width="100%" alt="Support ticket triage. A Python API turns an Outlook message into a suggested team and priority."></picture></a></p>

<details>
<summary><strong>Inside the ticket classifier</strong></summary>
<p>A support engineer uploads an Outlook message. The FastAPI service reads its subject and body and asks a local Phi-3 model to suggest a department and priority.</p>
<p><a href="https://github.com/RahulKumar-06-08-1999/ticket-classification-api/blob/main/ticketClassification/utils/msg_utils.py">Read the message parser</a> · <a href="https://github.com/RahulKumar-06-08-1999/ticket-classification-api/blob/main/ticketClassification/main.py">Follow the API request</a></p>
</details>

<p><a href="https://github.com/RahulKumar-06-08-1999/resume-ai-evaluator"><picture><source media="(max-width: 600px)" srcset="assets/document-mobile.png"><img src="assets/document.png" width="100%" alt="Document processing. An Amazon SQS worker takes a résumé file and extracts structured fields."></picture></a></p>

<details>
<summary><strong>Inside the document pipeline</strong></summary>
<p>An upload can finish before document processing does. A Python worker picks up the queued job, extracts text from PDF or DOCX, and passes the result through validation.</p>
<p><a href="https://github.com/RahulKumar-06-08-1999/resume-ai-evaluator/blob/main/cvProcessingUsingOpenai/sqs_handler.py">Read the queue consumer</a> · <a href="https://github.com/RahulKumar-06-08-1999/resume-ai-evaluator/blob/main/cvProcessingUsingOpenai/resumePreprocessing.py">Inspect text extraction</a></p>
</details>

<h2>Frontend in production</h2>

<p><strong><a href="https://easy-registration.com/">Easy Registration</a></strong> is a live Next.js site I deployed on Netlify for tax and business registration services. Visitors can explore the services, calculate GST or prepare an invoice in the browser. I built these tools in the frontend without a separate application API.</p>

<p><a href="https://easy-registration.com/tools/gst-calculator">Try the GST calculator</a> · <a href="https://easy-registration.com/tools/invoice-generator">Open the invoice generator</a></p>

<details>
<summary><strong>Another frontend approach · local service business</strong></summary>
<p>My <a href="https://github.com/RahulKumar-06-08-1999/patna-ac-service-frontend">Patna AC service frontend</a> is a source-code showcase for a different task. A visitor can explore a service and get in touch on mobile. The project uses Next.js static export and Tailwind CSS, with business details maintained in one configuration file.</p>
</details>

<h2>Machine learning, language and vision</h2>

<p>I work on classification, regression and clustering, including feature selection, tree ensembles and gradient boosting. I compare models with held-out data and look at class-level errors alongside aggregate scores. These public projects show three parts of that work.</p>

<ul>
<li><strong><a href="https://github.com/RahulKumar-06-08-1999/NLP">NLP text classification</a></strong> — compare TF-IDF, supervised fastText and bidirectional LSTM approaches. <a href="https://github.com/RahulKumar-06-08-1999/NLP/blob/main/NLP%20Assignment2.ipynb">Explore the LSTM notebook</a>.</li>
<li><strong><a href="https://github.com/RahulKumar-06-08-1999/COMPUTER-VISION">Computer vision notebooks</a></strong> — start with a Fashion-MNIST CNN, then explore ResNet50 classification and YOLO detection. <a href="https://github.com/RahulKumar-06-08-1999/COMPUTER-VISION/blob/main/Project_CNN_Fashion_MNIST.ipynb">Explore the CNN notebook</a>.</li>
<li><strong><a href="https://github.com/RahulKumar-06-08-1999/FaceNetProject">FaceNet embeddings</a></strong> — see how a linear SVM uses embeddings from a pretrained TensorFlow graph. The project includes its original examples and overfitting observations. <a href="https://github.com/RahulKumar-06-08-1999/FaceNetProject/blob/master/Facenet_Tensorflow-main/classifier.py">Read the classifier</a>.</li>
</ul>

<h2>Engineering practice</h2>

<p>I write Python services that work with text and documents. I build REST APIs with Django REST Framework, FastAPI and Express on Node.js. I work with Moodle LMS portals and am familiar with Celery for background tasks and Redis for caching.</p>

<p>I generate images with diffusion models and integrate language models through authenticated APIs. My projects include real-time chat with LangGraph and WebSockets, NLP inference and web scraping.</p>

<p><a href="https://github.com/RahulKumar-06-08-1999/Train-Status-and-PNR-Scraper-FastAPI">Railway data scraper</a> · <a href="https://github.com/RahulKumar-06-08-1999/Medical-Insurance-Chatbot">Conversational AI</a> · <a href="https://github.com/RahulKumar-06-08-1999/Nlp_API">NLP inference</a></p>
