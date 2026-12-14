<h1 align="center">Hi there, I'm Richa Padhariya! 👋</h1>

<h2 align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Poppins&weight=700&size=35&pause=1000&color=6366F1&center=true&vCenter=true&repeat=true&random=false&width=700&height=70&lines=%F0%9F%92%BB+Software+Developer;%F0%9F%9A%80+Full+Stack+Engineer;%F0%9F%A7%A9+Problem+Solver;%E2%9C%A8+Coding+the+Future" alt="Typing SVG" />
</h2>

## 👩‍💻 About Me

🎓 **MS in Information Systems @ Northeastern University**

I'm a Software Development Engineer who loves building applications that make life simpler, smarter, and more enjoyable. With 3+ years of industry experience, I've built and maintained production applications, developed cloud solutions on AWS, and collaborated with cross-functional teams to deliver reliable products.

I enjoy turning ideas into practical, user-friendly solutions. Currently, I'm building AI agent systems, LLM-powered applications, and real-time data pipelines, learning how technology, data, and business come together to solve real-world problems.

🌱 **When I'm not coding:** Traveling to new places, hiking, or getting lost in anime worlds!

🌐 **Portfolio:** [richa-padhariya.netlify.app](https://richa-padhariya.netlify.app)

---

## 💼 Work Experience

### Software Developer
**Kody Technolab Pvt. Ltd., Ahmedabad, India** | *April 2021 – May 2024*
**Tech Stack:** Python | Java | Django | MySQL | JavaScript | AWS EC2 | AWS S3 | REST APIs | Docker | Git | OpenCV

- Engineered a Whisper AI transcription pipeline using Django REST API and AWS S3 to automate **1000+ hours** of audio/video transcription, reducing manual transcription costs by **85%** while achieving **95%** accuracy post-deployment
- Migrated a monolithic service to a horizontally scalable distributed architecture behind a load balancer, enabling the system to handle a **3x** increase in concurrent users without added latency
- Built an automated CI/CD pipeline from scratch for a previously manually deployed service, reducing deployment time from **3 hours to 20 minutes**
- Automated an OpenCV based defect detection system for production-line quality monitoring with **92%** detection accuracy, while designing MySQL database schemas and REST APIs for defect tracking that reduced manual inspection time by **70%**
- Developed an OpenCV-based virtual eyeglasses try-on application, deployed on AWS EC2 with a Dockerized CI/CD pipeline, achieving **90%+** accuracy, **<2s** response time, and enhancing the online shopping experience for customers

#### 👥 Leadership & Mentorship
- Conducted technical interviews for candidate hiring
- Mentored **2 interns** through onboarding, guiding them on codebase structure, project workflows, and Agile development practices to enable independent contribution

---

### Software Engineer Intern
**Kody Technolab Pvt. Ltd., Ahmedabad, India** | *January 2021 – April 2021*

- Added structured logging, distributed tracing, and alerting to a previously opaque service, cutting mean time to detect (MTTD) production issues by **70%**
- Built a regression test suite covering previously untested critical paths, catching **~20 bugs** before they reached production in the first month

---

## 🚀 Featured Projects

### ⌚ Pulse - Real-Time Reliable Pipeline for Wearable Telemetry
**Tech Stack:** Python | Apache Kafka | Apache Flink | TimescaleDB | PostgreSQL | Grafana | Prometheus | Docker
🔗 [GitHub Repo](https://github.com/Richa-04/Pulse)

🚀 A fault-tolerant streaming pipeline that processes live data from 200 smartwatches and guarantees every event is accounted for: stored, quarantined with a reason, or recorded as a known gap. Nothing goes missing silently. Built as a 6-person team project at Northeastern with an industry mentor from Meta; I owned the storage and serving layer.

**Key Features:**
- 🗄️ Time-Series Storage: TimescaleDB schema with hypertables, continuous aggregates and retention policies, using idempotent keys so replays and restarts write zero duplicates
- 📊 Live Dashboards as Code: 3 Grafana views (live, history, trust and health) with fail-safe states, so unverified data never shows as healthy
- 🔍 Zero Silent Data Loss: 0 unexplained events out of 292,400 in a 30-minute run, verified by reconciling every event against the source's record
- ⚡ Low Latency: 0.31 s p95 from device to database, with corrupt data detected in ~2 s and processor crashes in ~5 s
- 🚀 Query Optimization: a latest-state table that answers live-view queries ~300× faster than scanning 4.7M readings

---

### 🎤 NUMockBuddy - AI Interview Platform
**Tech Stack:** Python | LangChain | ChromaDB | Anthropic Claude API | OpenAI Embeddings | AssemblyAI
🏆 **Hackathon Winner**
🔗 [GitHub Repo](https://github.com/Richa-04/NUMockBuddy)

🚀 An AI-powered mock interview platform that helps students practice interviews and get instant, detailed feedback. It listens to how you answer, watches how you present yourself, and coaches you on what to improve, from your resume to your confidence on camera. Built for Northeastern students and used by 2,400+ of them.

**Key Features:**
- 🧠 Multi-Dimensional Evaluation: parallel Claude Sonnet 4 calls score communication, technical depth, behavioral framing, confidence and overall performance
- 🎙️ Real-Time Transcription: AssemblyAI live transcription with filler-word detection ("um", "like") for speaking feedback
- 👀 Body Language Analysis: Claude Vision reviews posture and presence during the interview
- 📚 RAG Career Assistant: LangChain + ChromaDB with OpenAI text-embedding-3-small for personalized career coaching
- 📄 Resume Feedback & ATS Scoring: checks resumes against job descriptions and suggests improvements

---

### 🤖 LLM Agent Harness Evaluation
**Tech Stack:** Python | AsyncIO | Anthropic Claude API | Pydantic | SQLite | pandas | MCP
🔗 [GitHub Repo](https://github.com/Richa-04/agent-evaluation-framework)

🚀 An evaluation framework that measures how well tool-using LLM agents actually perform, not just whether they produce an answer. The harness runs multi-step agents against versioned task suites, records every step of their reasoning and tool use, and scores them across multiple signals, making agent behavior measurable, comparable and reproducible.

**Key Features:**
- ⚡ Async Execution Harness: runs multi-step, tool-using agents (Claude Opus 4.8) concurrently with AsyncIO, capturing full execution trajectories
- 📋 Versioned Task Suites: Pydantic-validated task definitions, so results stay reproducible and comparable across runs
- 📊 Multi-Signal Scoring: rates goal completion, tool-selection accuracy, and token and cost efficiency
- 🔌 MCP & Claude Skills Integration: connects MCP tool servers and custom Claude Skills, extending agents' access to external tools and improving tool-selection accuracy
- 🗄️ Results Analysis: stores runs in SQLite and analyzes them with pandas to compare agents and configurations

---

### 📂 Mini Google Drive - AI-Powered Document Management System
**Tech Stack:** Java | Spring Boot | React | MongoDB | AWS S3 | Spring Security | OpenAI API | Apache Tika | Kafka | Eureka | Maven
🔗 [GitHub Repo](https://github.com/Richa-04/Mini-Google-Drive)

🚀 An intelligent cloud document management platform that doesn't just store files but understands them. Using advanced NLP and AI, the system automatically extracts keywords, generates summaries, and enables semantic search across documents. Built with enterprise-grade security, event-driven microservices architecture, and modern cloud infrastructure.

**Key Features:**
- 🤖 AI-Powered NLP Pipeline: Automated text extraction, keyword generation, and document summarization using OpenAI GPT-3.5
- 🔍 Semantic Search: Natural language queries with vector embeddings (1536 dimensions, 78% precision threshold)
- 🔐 Enterprise Security: AES-256 encryption, JWT authentication, BCrypt password hashing via Spring Security
- 🏗️ Microservices Architecture: Event-driven design using Kafka and Eureka service discovery across 3 independent services
- ☁️ Cloud Architecture: AWS S3 storage with 15GB limit enforcement and MongoDB Atlas

---

### 🌆 HeyCity!
**Tech Stack:** React 18 | OpenAI GPT-3.5 | JavaScript | CSS3 | Recharts | Node.js | Geolocation API
🔗 [GitHub Repo](https://github.com/Richa-04/HeyCity)

🚀 AI-powered smart city platform bridging residents and municipal services. Features include intelligent service request predictions using OpenAI, 24/7 conversational chatbot, real-time tracking, location-based insights, and analytics dashboard for city operations. Hackathon project focused on urban transparency.

**Key Features:**
- 🔮 AI predictions: Smart resolution time estimates using NLP and historical patterns
- 💬 24/7 Chatbot: Interactive assistant with quick actions and department routing
- 🗺️ Location intelligence: Area-based request visualization and neighborhood insights
- 🌍 Multilingual support with mobile-first responsive design

---

### 🖼️ Image Database System
**Tech Stack:** Python | Scikit-Learn | NumPy | OpenCV | Matplotlib
🔗 [GitHub Repo](https://github.com/Richa-04/Image-Database-System)

🚀 An advanced image classification and retrieval system using feature descriptors (Color Moments, Extended Local Binary Patterns, HOG), dimensionality reduction via SVD, and multiple indexing techniques including LSH and VA-File for efficient similarity search.

**Key Features:**
- 📊 LSH and VA-File indexing for fast similarity search across 500+ images
- 🤖 Multiple classifiers: Decision Tree, PPR, SVM achieving 88% accuracy
- 🔍 SVD-based dimensionality reduction for latent semantics
- 👤 Person identification from query images using machine learning

---

## 🛠️ Technical Skills

### Languages
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)

### Frameworks
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=spring-security&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apache-kafka&logoColor=white)
![Flink](https://img.shields.io/badge/Apache_Flink-E6526F?style=for-the-badge&logo=apacheflink&logoColor=white)
![Eureka](https://img.shields.io/badge/Eureka-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![REST APIs](https://img.shields.io/badge/REST_APIs-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![Microservices](https://img.shields.io/badge/Microservices-0078D4?style=for-the-badge&logo=azure-devops&logoColor=white)

### AI & LLM
![Claude API](https://img.shields.io/badge/Claude_API-D97757?style=for-the-badge&logo=claude&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=chainlink&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6446?style=for-the-badge&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=for-the-badge&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white)

### Developer Tools
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apache-maven&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![Packer](https://img.shields.io/badge/Packer-02A8EF?style=for-the-badge&logo=packer&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)

### Cloud & Database
![AWS S3](https://img.shields.io/badge/AWS_S3-569A31?style=for-the-badge&logo=amazon-s3&logoColor=white)
![AWS EC2](https://img.shields.io/badge/AWS_EC2-FF9900?style=for-the-badge&logo=amazon-ec2&logoColor=white)
![API Gateway](https://img.shields.io/badge/API_Gateway-FF4F8B?style=for-the-badge&logo=amazon-api-gateway&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=google-cloud&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-005C84?style=for-the-badge&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![TimescaleDB](https://img.shields.io/badge/TimescaleDB-FDB515?style=for-the-badge&logo=timescale&logoColor=black)
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

### Data & ML Libraries
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Scikit Learn](https://img.shields.io/badge/Scikit_Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white)

### Operating Systems
![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![macOS](https://img.shields.io/badge/macOS-000000?style=for-the-badge&logo=apple&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

---

## 🎓 Education

### Master of Science in Information Systems
**Northeastern University** | *September 2025 - Expected April 2027*

**Coursework:**
- Network Structure and Cloud Computing
- Data Science Engineering Methods and Tools
- Theory and Practical Applications of AI Generative Modeling
- Database Management and Database Design
- Program Structure and Algorithms
- Application Engineering and Development
- Web Design and User Experience Engineering

---

## 📜 Certifications

- **AWS Certified Developer Associate** | 2026

- **Prompt Engineering Specialization, Coursera** | 2025
  - [View Certificate](https://www.coursera.org/account/accomplishments/specialization/R4SCB2WBVFCW)

- **IBM Data Science Professional Certificate** | 2023
  - [View Certificate](https://www.coursera.org/account/accomplishments/specialization/4YZXSX74HGR2)

---

## 🤝 Connect With Me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/richa-padhariya)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:padhariya.r@northeastern.edu)

---

💡 **Currently seeking:** Full-time Software Engineering roles starting in 2027

⭐ If you like my work, consider giving a ⭐ to my repositories!

🚀 Let's build something amazing together!
