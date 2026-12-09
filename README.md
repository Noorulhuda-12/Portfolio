Noor ul Huda — Portfolio
A personal portfolio showcasing my work in computer vision, machine learning, and software engineering. The site highlights selected projects, professional experience, technical skills, education, and ways to get in touch.
I build computer vision systems that run in real time and hold up in production.

Live portfolio: Add your deployed website URL here
GitHub: Noorulhuda-12
LinkedIn: noorulhuda001
About
I am a Computer Vision graduate of Government College University Faisalabad. My interests sit at the intersection of machine learning models and production software: building vision models and developing the APIs, queues, dashboards, and deployment setup needed to run them reliably.

My main areas of interest include:
- Real-time computer vision and object detection
- Machine learning systems and backend development
- Model compression for edge deployment, including pruning, quantization, and knowledge distillation
- AI-powered products and practical software solutions
I am open to ML Engineer and Software Engineer (ML) opportunities, research collaboration, and postgraduate study opportunities.
Featured Projects
1. SheShield — Real-Time AI Women's Safety Surveillance
A real-time surveillance system combining multiple computer vision components into a threat-scoring and alert-review pipeline.
- Combines YOLOv8 person and weapon detection, MediaPipe pose analysis, and DeepFace recognition.
- Runs at approximately 30 FPS on a standard laptop CPU, according to project testing.
- Uses temporal score smoothing to reduce alerts caused by noisy individual frames.
- Backend uses FastAPI, Celery, Redis, PostgreSQL, and Nginx, with Docker Compose for containerization.
- Sends incidents for human review before SMS or email alerts are issued.
Tech: Python, YOLOv8, MediaPipe, DeepFace, FastAPI, Celery, Redis, PostgreSQL, Nginx, Docker, React
Links: Source code · Live demo
2. AI Invoice Compliance Pipeline and Assistant
A document-processing and compliance tool for extracting invoice information, identifying unusual transactions, and answering questions about vendor records.
- Extracts invoice fields using PaddleOCR and layout heuristics, with Claude 3.5 Sonnet as a fallback when OCR confidence is low.
- Uses a SQLite-backed z-score anomaly engine to flag unusual or potentially non-compliant line items.
- Includes a streaming conversational assistant with vendor memory and transaction history.
- The portfolio project reports a 70% reduction in manual audit review effort.
Tech: Python, Flask, React, PaddleOCR, Claude API, SQLite, Docker
Link: Source code
3. Real-Time Object Detection and SORT Tracking Dashboard
A browser-based computer vision dashboard that detects and tracks objects in webcam streams or uploaded videos.
- Uses COCO-SSD (MobileNetV2) with a custom SORT tracking engine to maintain object IDs across frames.
- Runs directly in the browser using TensorFlow.js and WebGL/WebGPU acceleration.
- Does not require a separate server or local installation to use the detection interface.
Tech: JavaScript, TensorFlow.js, COCO-SSD, SORT, WebGL, WebGPU
Link: Source code
4. ClinicWave
A landing website for a healthcare platform that turns clinic waiting time into surveys, health content, and local advertising.

Tech: HTML, CSS, JavaScript
Link: Source code
5. Patient Waitroom Platform
A healthcare-focused backend providing clinic accounts, authentication, campaigns, surveys, feedback, and audio announcement features.

Tech: FastAPI, MongoDB, JWT, Pytest
Link: Source code
6. SlayFAQ
An FAQ chatbot that matches questions to relevant answers using text processing and similarity scoring.
- Uses TF-IDF and cosine similarity across 60+ question-and-answer pairs.
- Includes NLTK preprocessing and can run in the browser or with an optional Flask backend.
Tech: Python, Flask, NLTK, TF-IDF
Link: Source code
Portfolio Features
- Responsive layout for desktop, tablet, and mobile screens
- Animated computer-vision-inspired hero scene built with HTML Canvas
- Scroll progress indicator and navigation styling on scroll
- Animated experience timeline and project presentation cards
- Sections for About, Experience, Projects, Skills, Education, and Contact
- Reduced-motion support for visitors who prefer less animation
- No frontend framework or build process required
Technologies
Area	Technologies
Structure and styling	HTML5, CSS3
Interactivity	Vanilla JavaScript, Canvas API
Typography	Google Fonts — Bricolage Grotesque, IBM Plex Sans, IBM Plex Mono
Deployment-ready	Static website; compatible with GitHub Pages, Vercel, and other static hosts


Run Locally
This is a static website. There is no package installation, build step, or backend server required.
1. Clone the repository:
   git clone https://github.com/Noorulhuda-12/portfolio.git
2. Open the project folder:
   cd portfolio
3. Open portfolio-v2.html in your browser.
   Alternatively, use the VS Code Live Server extension and open the HTML file through Live Server.
If you rename the HTML file (for example, to index.html), update the filename in these instructions accordingly. Static hosting services commonly use index.html as the default entry point.

Deployment
You can deploy this portfolio using any static-site hosting provider, including:
- GitHub Pages — publish the repository from its Settings → Pages section.
- Vercel — import the GitHub repository and configure it as a static site.
For the simplest hosting setup, rename the main page to index.html and place it in the repository root before deploying.
Contact
I would be happy to connect about machine learning engineering, computer vision, research, or postgraduate opportunities.
- Email: nulhuda000@gmail.com
- GitHub: github.com/Noorulhuda-12
- LinkedIn: linkedin.com/in/noorulhuda001
- Location: Faisalabad, Pakistan
