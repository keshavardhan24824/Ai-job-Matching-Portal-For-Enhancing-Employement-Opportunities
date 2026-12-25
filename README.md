[index.html](https://github.com/user-attachments/files/36846944/index.html)
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SkillBridge AI — Job Matching & Skill Gap Portal</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap');
    body { font-family: 'Inter', sans-serif; background: #f8fafc; }
    .fade-in { animation: fadeIn 0.22s ease-in-out; }
    @keyframes fadeIn { from { opacity: 0; transform: translateY(6px); } to { opacity: 1; transform: translateY(0); } }
  </style>
</head>
<body class="text-slate-800 antialiased min-h-screen flex flex-col">

  <!-- Navbar -->
  <nav class="bg-white border-b border-slate-200 sticky top-0 z-40">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between">
      <div class="flex items-center gap-3 cursor-pointer" onclick="app.navigateHome()">
        <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-indigo-600 to-blue-500 text-white flex items-center justify-center shadow">
          <i class="fa-solid fa-brain text-lg"></i>
        </div>
        <div>
          <span class="font-bold text-lg text-slate-900">SkillBridge <span class="text-indigo-600">AI</span></span>
          <p class="text-[11px] text-slate-500 -mt-1">AI Job Matching Portal for Unemployment</p>
        </div>
      </div>
      <div id="nav-actions" class="flex items-center gap-2 sm:gap-3"></div>
    </div>
  </nav>

  <!-- Main View -->
  <main id="app-root" class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 py-6 pb-24"></main>

  <!-- Modal -->
  <div id="modal-backdrop" class="hidden fixed inset-0 bg-slate-900/60 backdrop-blur-sm z-50 flex items-center justify-center p-4">
    <div id="modal-content" class="bg-white rounded-2xl shadow-2xl max-w-2xl w-full max-h-[90vh] overflow-y-auto p-6 fade-in"></div>
  </div>

  <!-- Top-Right Toast Alerts -->
  <div id="toast-container" class="fixed top-20 right-5 z-50 flex flex-col gap-2 max-w-sm"></div>

  <!-- Floating AI Assistant Pop-up -->
  <div id="ai-assistant-wrapper" class="fixed bottom-5 right-5 z-40 flex flex-col items-end">
    <div id="ai-chat-box" class="hidden mb-3 w-80 sm:w-[420px] bg-white rounded-2xl shadow-2xl border border-slate-200 overflow-hidden flex flex-col fade-in" style="max-height: 560px;">
      <div class="bg-gradient-to-r from-indigo-600 to-blue-600 text-white px-4 py-3 flex items-center justify-between">
        <div class="flex items-center gap-2.5">
          <div class="w-8 h-8 rounded-lg bg-white/20 flex items-center justify-center"><i class="fa-solid fa-robot"></i></div>
          <div>
            <p class="text-sm font-bold leading-none">SkillBridge AI Assistant</p>
            <p id="ai-mode-label" class="text-[10px] text-indigo-100 mt-0.5">Smart Context Engine Ready</p>
          </div>
        </div>
        <div class="flex items-center gap-2">
          <button onclick="openAISettingsModal()" title="Connect Optional Gemini / OpenAI / Groq API Key" class="text-white/80 hover:text-white text-xs p-1"><i class="fa-solid fa-gear"></i></button>
          <button onclick="clearAIChat()" title="Clear Chat" class="text-white/80 hover:text-white text-xs p-1"><i class="fa-solid fa-trash-can"></i></button>
          <button onclick="toggleAIChat()" class="text-white/80 hover:text-white p-1"><i class="fa-solid fa-xmark"></i></button>
        </div>
      </div>
      <div id="ai-chat-messages" class="p-3.5 space-y-3 overflow-y-auto flex-1 bg-slate-50 text-xs" style="min-height: 270px; max-height: 360px;"></div>
      <div id="ai-quick-chips" class="px-3 py-2 bg-white border-t border-slate-100 flex flex-wrap gap-1.5"></div>
      <form onsubmit="handleAIChatSubmit(event)" class="p-2.5 bg-white border-t border-slate-200 flex gap-2">
        <input id="ai-chat-input" type="text" placeholder="Ask anything (jobs, salaries, skills, roadmap, interview Q&A...)" autocomplete="off"
          class="flex-1 px-3 py-2 text-xs border border-slate-300 rounded-xl outline-none focus:ring-2 focus:ring-indigo-500" />
        <button type="submit" class="px-3.5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-bold">
          <i class="fa-solid fa-paper-plane"></i>
        </button>
      </form>
    </div>

    <button onclick="toggleAIChat()" class="px-4 py-3 rounded-full bg-gradient-to-r from-indigo-600 to-blue-600 hover:from-indigo-700 hover:to-blue-700 text-white shadow-xl flex items-center gap-2 font-bold text-xs transition transform hover:scale-105">
      <i class="fa-solid fa-robot text-base"></i>
      <span>Ask AI Assistant</span>
    </button>
  </div>

  <script>
    const PDF_WORKER_CDN = 'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';
    if (window.pdfjsLib) {
      pdfjsLib.GlobalWorkerOptions.workerSrc = PDF_WORKER_CDN;
    }

    const DB_KEY = 'skillbridge_ai_portal_v6';

    const SKILL_ALIASES = {
      'python': 'Python', 'py': 'Python', 'javascript': 'JavaScript', 'js': 'JavaScript',
      'typescript': 'TypeScript', 'ts': 'TypeScript', 'react': 'React', 'reactjs': 'React',
      'next.js': 'Next.js', 'nextjs': 'Next.js', 'angular': 'Angular', 'vue': 'Vue.js', 'vuejs': 'Vue.js',
      'redux': 'Redux', 'graphql': 'GraphQL', 'bootstrap': 'Bootstrap',
      'node': 'Node.js', 'nodejs': 'Node.js', 'node.js': 'Node.js', 'express': 'Express.js', 'express.js': 'Express.js',
      'html': 'HTML5', 'html5': 'HTML5', 'css': 'CSS3', 'css3': 'CSS3',
      'tailwind': 'Tailwind CSS', 'tailwindcss': 'Tailwind CSS', 'java': 'Java',
      'spring': 'Spring Boot', 'spring boot': 'Spring Boot', 'c++': 'C++', 'c#': 'C#', '.net': '.NET', 'asp.net': '.NET',
      'php': 'PHP', 'laravel': 'Laravel', 'golang': 'Go', 'kotlin': 'Kotlin', 'swift': 'Swift',
      'flutter': 'Flutter', 'react native': 'React Native',
      'sql': 'SQL', 'mysql': 'SQL', 'postgresql': 'PostgreSQL', 'mongodb': 'MongoDB', 'redis': 'Redis', 'firebase': 'Firebase',
      'aws': 'AWS', 'azure': 'Azure', 'gcp': 'GCP', 'google cloud': 'GCP',
      'docker': 'Docker', 'kubernetes': 'Kubernetes', 'terraform': 'Terraform', 'jenkins': 'Jenkins',
      'git': 'Git', 'github': 'Git', 'machine learning': 'Machine Learning', 'ml': 'Machine Learning',
      'tensorflow': 'TensorFlow', 'pytorch': 'PyTorch', 'scikit-learn': 'Scikit-learn', 'sklearn': 'Scikit-learn', 'nlp': 'NLP',
      'data analysis': 'Data Analysis', 'pandas': 'Pandas', 'numpy': 'NumPy', 'excel': 'Excel',
      'power bi': 'Power BI', 'powerbi': 'Power BI', 'tableau': 'Tableau',
      'figma': 'Figma', 'ui/ux': 'UI/UX Design', 'rest api': 'REST APIs', 'rest apis': 'REST APIs',
      'linux': 'Linux', 'ci/cd': 'CI/CD', 'devops': 'DevOps', 'django': 'Django', 'flask': 'Flask',
      'data structures': 'Data Structures', 'dsa': 'Data Structures', 'oop': 'OOP', 'oops': 'OOP'
    };

    const SKILL_KNOWLEDGE = {
      'Python': {
        summary: 'High-level, versatile language widely used in backend APIs, automation, data analytics, and Machine Learning.',
        interviewQ: 'What is the difference between a list and a tuple in Python, and how do decorators work?',
        interviewA: 'Lists are mutable (can be modified) while tuples are immutable (faster, hashable). Decorators are wrapper functions that modify or extend another function’s behavior without altering its source code.'
      },
      'JavaScript': {
        summary: 'The core programming language of the web, powering interactive frontends and Node.js backend servers.',
        interviewQ: 'Explain closures and the event loop in JavaScript.',
        interviewA: 'A closure lets an inner function retain access to its outer function’s scope even after the outer function finishes. The event loop moves callbacks from the task/microtask queue into the call stack once the stack is empty.'
      },
      'TypeScript': {
        summary: 'A statically typed superset of JavaScript that catches bugs at compile time and improves large-scale React/Node codebases.',
        interviewQ: 'What is the difference between interface and type in TypeScript?',
        interviewA: 'Both define shapes of objects, but interfaces support declaration merging and are ideal for object contracts, whereas type aliases can also represent unions, primitives, and tuples.'
      },
      'React': {
        summary: 'Component-based frontend library by Meta using a Virtual DOM and hooks for fast, reusable user interfaces.',
        interviewQ: 'What is the difference between state and props, and when does useEffect run?',
        interviewA: 'Props are read-only inputs passed from parent to child, while state is mutable data managed inside a component. useEffect runs after render and re-runs whenever values in its dependency array change.'
      },
      'Node.js': {
        summary: 'JavaScript runtime built on Chrome’s V8 engine for building scalable, non-blocking backend APIs.',
        interviewQ: 'Why is Node.js single-threaded yet good at handling concurrent requests?',
        interviewA: 'Node.js uses an asynchronous, non-blocking I/O model via libuv and the event loop, offloading heavy I/O tasks to the OS/thread pool without blocking incoming requests.'
      },
      'Express.js': {
        summary: 'Minimal and fast Node.js web framework used to structure REST APIs and middleware.',
        interviewQ: 'What is middleware in Express.js?',
        interviewA: 'Middleware functions execute during the request-response cycle with access to req, res, and next()—commonly used for authentication, logging, validation, and error handling.'
      },
      'HTML5': {
        summary: 'Standard markup language defining semantic structure, accessibility, and media elements on web pages.',
        interviewQ: 'Why are semantic HTML tags important?',
        interviewA: 'Tags like header, main, article, and nav improve SEO, screen-reader accessibility, and code readability compared to generic div tags.'
      },
      'CSS3': {
        summary: 'Styling language responsible for layouts (Flexbox, Grid), animations, and responsive design across devices.',
        interviewQ: 'When would you use Flexbox vs CSS Grid?',
        interviewA: 'Flexbox is best for 1-dimensional layouts (rows or columns), while CSS Grid excels at 2-dimensional layouts controlling rows and columns simultaneously.'
      },
      'Tailwind CSS': {
        summary: 'Utility-first CSS framework enabling rapid, consistent UI development directly inside HTML/JSX.',
        interviewQ: 'What are the benefits of Tailwind CSS over traditional CSS?',
        interviewA: 'Tailwind eliminates naming overhead, enforces consistent design tokens, and purges unused styles in production for tiny CSS bundles.'
      },
      'Java': {
        summary: 'Object-oriented, platform-independent language widely used in enterprise backends, banking systems, and Android.',
        interviewQ: 'Explain the difference between an abstract class and an interface in Java.',
        interviewA: 'An abstract class can hold state (fields) and constructors, while an interface defines a contract of methods (a class can implement multiple interfaces but extend only one class).'
      },
      'Spring Boot': {
        summary: 'Java framework that simplifies building production microservices with auto-configuration and embedded servers.',
        interviewQ: 'What does @SpringBootApplication do?',
        interviewA: 'It combines @Configuration, @EnableAutoConfiguration, and @ComponentScan to bootstrap and auto-wire a Spring application.'
      },
      'SQL': {
        summary: 'Structured Query Language used to store, filter, join, and aggregate data in relational databases.',
        interviewQ: 'What is the difference between INNER JOIN and LEFT JOIN, and WHERE vs HAVING?',
        interviewA: 'INNER JOIN returns only matching rows from both tables; LEFT JOIN keeps all rows from the left table. WHERE filters rows before grouping, while HAVING filters groups after GROUP BY.'
      },
      'PostgreSQL': {
        summary: 'Advanced open-source relational database known for ACID compliance, JSONB support, and scalability.',
        interviewQ: 'What are indexes in PostgreSQL and when should you avoid over-indexing?',
        interviewA: 'Indexes speed up SELECT queries using B-Tree/GIN structures, but too many indexes slow down INSERT/UPDATE/DELETE operations and consume extra disk space.'
      },
      'MongoDB': {
        summary: 'NoSQL document database storing flexible JSON-like BSON documents for fast iteration.',
        interviewQ: 'When should you embed documents vs reference them in MongoDB?',
        interviewA: 'Embed tightly coupled data read together frequently; reference data when documents grow unbounded or have many-to-many relationships.'
      },
      'AWS': {
        summary: 'Amazon Web Services—leading cloud platform offering compute (EC2), storage (S3), serverless (Lambda), and databases (RDS).',
        interviewQ: 'Explain the difference between S3, EC2, and Lambda.',
        interviewA: 'EC2 provides virtual servers, S3 offers scalable object storage, and Lambda runs serverless code on demand without managing servers.'
      },
      'Azure': {
        summary: 'Microsoft’s cloud platform heavily used by enterprises for cloud hosting, Active Directory, and DevOps.',
        interviewQ: 'What is Azure App Service used for?',
        interviewA: 'It is a fully managed Platform-as-a-Service (PaaS) for deploying web apps and APIs without managing OS patches or infrastructure.'
      },
      'Docker': {
        summary: 'Containerization tool that packages apps and dependencies so they run identically across dev, test, and production.',
        interviewQ: 'What is the difference between a Docker Image and a Docker Container?',
        interviewA: 'A Docker Image is a read-only blueprint/template, while a Container is a live, runnable instance created from that image.'
      },
      'Kubernetes': {
        summary: 'Container orchestration platform that automates scaling, healing, and deployment of Docker containers.',
        interviewQ: 'What is a Pod in Kubernetes?',
        interviewA: 'A Pod is the smallest deployable unit in Kubernetes, encapsulating one or more tightly coupled containers sharing network and storage.'
      },
      'Git': {
        summary: 'Distributed version control system used by software teams to track code changes, branch, and merge safely.',
        interviewQ: 'What is the difference between git merge and git rebase?',
        interviewA: 'git merge preserves full branch history with a merge commit; git rebase replays commits on top of another branch for a cleaner linear history.'
      },
      'Machine Learning': {
        summary: 'Field of AI where algorithms learn patterns from historical data to make predictions or classifications.',
        interviewQ: 'What is overfitting and how do you prevent it?',
        interviewA: 'Overfitting occurs when a model memorizes training noise and fails on unseen data. Prevent it using cross-validation, regularization (L1/L2), dropout, or more training data.'
      },
      'Data Analysis': {
        summary: 'Process of cleaning, transforming, and visualizing datasets to extract actionable business decisions.',
        interviewQ: 'How do you handle missing values in a dataset?',
        interviewA: 'Depending on context: drop rows if sparse and random, impute with mean/median/mode for numeric/categorical data, or flag missingness as a separate feature.'
      },
      'Pandas': {
        summary: 'Python library providing DataFrames for fast tabular data cleaning, filtering, grouping, and merging.',
        interviewQ: 'What is the difference between loc and iloc in Pandas?',
        interviewA: 'loc selects rows/columns by label names, whereas iloc selects by integer index positions.'
      },
      'Excel': {
        summary: 'Spreadsheet tool used globally for pivot tables, XLOOKUP/VLOOKUP, financial modeling, and reporting.',
        interviewQ: 'Why is XLOOKUP preferred over VLOOKUP?',
        interviewA: 'XLOOKUP can search in any direction (left or right), defaults to exact match, and does not break if columns are inserted.'
      },
      'Power BI': {
        summary: 'Microsoft Business Intelligence platform for turning raw spreadsheets and SQL tables into interactive dashboards.',
        interviewQ: 'What is DAX in Power BI?',
        interviewA: 'Data Analysis Expressions (DAX) is a formula language used to create custom calculated columns and dynamic measures inside Power BI.'
      },
      'Tableau': {
        summary: 'Popular visual analytics tool for building executive dashboards and interactive data stories.',
        interviewQ: 'What is the difference between discrete and continuous fields in Tableau?',
        interviewA: 'Discrete fields (blue) create distinct headers/categories, while continuous fields (green) form unbroken numeric or date axes.'
      },
      'Figma': {
        summary: 'Collaborative cloud UI/UX design tool used to create wireframes, prototypes, and design systems.',
        interviewQ: 'What are Auto Layout and Components in Figma?',
        interviewA: 'Components are reusable UI elements synced across screens, while Auto Layout makes frames dynamically resize like CSS Flexbox.'
      },
      'UI/UX Design': {
        summary: 'Crafting intuitive user journeys (UX) and visually clear, accessible interfaces (UI).',
        interviewQ: 'What is the difference between UI and UX?',
        interviewA: 'UX focuses on overall user flow, research, and usability, while UI focuses on visual layout, typography, colors, and interactive elements.'
      },
      'REST APIs': {
        summary: 'Standard HTTP architecture (GET, POST, PUT, DELETE) allowing frontends and apps to communicate with backends.',
        interviewQ: 'What is the difference between PUT and PATCH, and common HTTP status codes?',
        interviewA: 'PUT replaces an entire resource while PATCH applies partial updates. Key codes: 200 OK, 201 Created, 400 Bad Request, 401 Unauthorized, 404 Not Found, 500 Server Error.'
      },
      'Linux': {
        summary: 'Open-source operating system powering most cloud servers, containers, and DevOps pipelines.',
        interviewQ: 'What do chmod, grep, and ps commands do in Linux?',
        interviewA: 'chmod changes file permissions, grep searches text patterns inside files, and ps displays currently running processes.'
      },
      'CI/CD': {
        summary: 'Continuous Integration and Continuous Deployment—automating code testing, builds, and production releases.',
        interviewQ: 'Why do engineering teams use CI/CD pipelines?',
        interviewA: 'CI/CD catches integration bugs early via automated tests and ships reliable releases rapidly without manual deployment errors.'
      },
      'DevOps': {
        summary: 'Culture and practices uniting software development and IT operations via automation, cloud, and monitoring.',
        interviewQ: 'What tools form a typical DevOps stack?',
        interviewA: 'Git for version control, GitHub Actions/Jenkins for CI/CD, Docker/Kubernetes for containers, Terraform for IaC, and AWS/Azure for cloud.'
      },
      'Django': {
        summary: 'Batteries-included Python web framework with built-in ORM, authentication, and admin dashboard.',
        interviewQ: 'What is Django’s MVT architecture?',
        interviewA: 'Model handles database schema, View processes business logic/requests, and Template renders the HTML response.'
      },
      'Flask': {
        summary: 'Lightweight Python micro-framework ideal for small APIs, ML model serving, and microservices.',
        interviewQ: 'When choose Flask over Django?',
        interviewA: 'Choose Flask for lightweight APIs or custom architectures; choose Django when you want built-in ORM, admin panel, and auth out of the box.'
      },
      'C++': {
        summary: 'High-performance systems language used in competitive programming, game engines, and embedded software.',
        interviewQ: 'What is the difference between pointers and references in C++?',
        interviewA: 'A pointer stores a memory address and can be null or reassigned, whereas a reference is an alias to an existing variable and cannot be null.'
      }
    };

    const YOUTUBE_CATALOG = {
      'Python': { hours: '4h 26m', level: 'Beginner', channel: 'freeCodeCamp.org', title: 'Learn Python - Full Course for Beginners', url: 'https://www.youtube.com/watch?v=rfscVS0vtbw', reason: 'Core language for backend, automation, and AI/Data roles.' },
      'JavaScript': { hours: '3h 26m', level: 'Beginner', channel: 'freeCodeCamp.org', title: 'Learn JavaScript - Full Course for Beginners', url: 'https://www.youtube.com/watch?v=PkZNo7MFNFg', reason: 'Essential for modern web frontend and full-stack roles.' },
      'TypeScript': { hours: '4h 46m', level: 'Intermediate', channel: 'freeCodeCamp.org', title: 'Programming in TypeScript – Full Course', url: 'https://www.youtube.com/watch?v=30LWjhZzg50', reason: 'Typed JS strongly preferred by enterprise React/Node teams.' },
      'React': { hours: '15 hrs', level: 'Beginner–Int.', channel: 'freeCodeCamp.org', title: 'Learn React JS - Full Course for Beginners', url: 'https://youtu.be/x4rFhThSX04', reason: 'Most requested frontend library across startups & MNCs.' },
      'Node.js': { hours: '8h 16m', level: 'Intermediate', channel: 'freeCodeCamp.org', title: 'Node.js and Express.js - Full Course', url: 'https://www.youtube.com/watch?v=Oe421EPjeBE', reason: 'Enables building scalable REST APIs and microservices.' },
      'SQL': { hours: '4h 20m', level: 'Beginner', channel: 'freeCodeCamp.org', title: 'SQL Tutorial - Full Database Course for Beginners', url: 'https://www.youtube.com/watch?v=HXV3zeQKqGY', reason: 'Mandatory for data analytics, engineering, and backend jobs.' },
      'AWS': { hours: '14 hrs', level: 'Intermediate', channel: 'freeCodeCamp / ExamPro', title: 'AWS Certified Cloud Practitioner Full Course', url: 'https://youtu.be/7HKot-brXFE', reason: 'Cloud skill with high placement demand and salary boost.' },
      'Docker': { hours: '2h 10m', level: 'Intermediate', channel: 'freeCodeCamp.org', title: 'Docker Tutorial for Beginners - Full DevOps Course', url: 'https://www.youtube.com/watch?v=fqMOX6JJhGo', reason: 'Key containerization skill bridging dev and deployment.' },
      'Machine Learning': { hours: '9h 52m', level: 'Intermediate', channel: 'freeCodeCamp.org', title: 'Machine Learning Course for Beginners', url: 'https://www.youtube.com/watch?v=NWONeJKn6kc', reason: 'Unlocks AI/ML Engineer and Data Science career tracks.' },
      'Data Analysis': { hours: '4h 22m', level: 'Beginner', channel: 'freeCodeCamp.org', title: 'Data Analysis with Python - Full Course (Pandas, NumPy)', url: 'https://www.youtube.com/watch?v=r-uOLxNrNk8', reason: 'Transforms raw business data into actionable insights.' },
      'Power BI': { hours: '2 hrs', level: 'Beginner', channel: 'Kevin Stratvert', title: 'Power BI Tutorial for Beginners', url: 'https://www.youtube.com/watch?v=waG_JhBgUpM', reason: 'Popular BI dashboard tool for analyst and operations roles.' },
      'Spring Boot': { hours: '2 hrs', level: 'Intermediate', channel: 'freeCodeCamp.org', title: 'Spring Boot Tutorial for Beginners (Java Framework)', url: 'https://www.youtube.com/watch?v=vtPkZShrvXQ', reason: 'Enterprise Java backend framework used in FinTech & MNCs.' },
      'Git': { hours: '1h 08m', level: 'Beginner', channel: 'freeCodeCamp.org', title: 'Git and GitHub for Beginners - Crash Course', url: 'https://www.youtube.com/watch?v=RGOj5yH7evk', reason: 'Required collaboration workflow in every tech team.' },
      'Linux': { hours: '6h 07m', level: 'Beginner', channel: 'freeCodeCamp.org', title: 'Introduction to Linux – Full Course for Beginners', url: 'https://www.youtube.com/watch?v=sWbUDq4S6Y8', reason: 'Foundation for cloud servers, Docker, and DevOps.' },
      'HTML5': { hours: '11 hrs', level: 'Beginner', channel: 'freeCodeCamp.org', title: 'Learn HTML5 and CSS3 From Scratch - Full Course', url: 'https://www.youtube.com/watch?v=mU6anWqZJcc', reason: 'Core building block for every web developer.' },
      'CSS3': { hours: '11 hrs', level: 'Beginner', channel: 'freeCodeCamp.org', title: 'Learn HTML5 and CSS3 From Scratch - Full Course', url: 'https://www.youtube.com/watch?v=mU6anWqZJcc', reason: 'Essential for responsive UI styling.' },
      'Java': { hours: '9 hrs', level: 'Beginner–Int.', channel: 'freeCodeCamp.org', title: 'Learn Java Full Course for Beginners', url: 'https://www.youtube.com/watch?v=grEKMHGYyns', reason: 'Widely used in enterprise backend & Android development.' },
      'Tailwind CSS': { hours: '3 hrs', level: 'Beginner', channel: 'Traversy Media', title: 'Tailwind CSS Crash Course', url: 'https://www.youtube.com/watch?v=dFgzHOX84xQ', reason: 'Rapid modern UI styling used in React & frontend jobs.' },
      'Figma': { hours: '2h 30m', level: 'Beginner', channel: 'freeCodeCamp.org', title: 'Figma UI Design Tutorial for Beginners', url: 'https://www.youtube.com/watch?v=jwCmIBJ8Jtc', reason: 'Industry-standard UI prototyping and design handoff tool.' },
      'CI/CD': { hours: '2 hrs', level: 'Intermediate', channel: 'TechWorld with Nana', title: 'CI/CD Pipeline Explained & GitHub Actions Tutorial', url: 'https://www.youtube.com/watch?v=scEDHsr3APg', reason: 'Automates testing and cloud deployments in DevOps.' }
    };

    function getSeedData() {
      return {
        currentUserId: null,
        aiConfig: { provider: 'local', apiKey: '' },
        users: [
          {
            id: 'stu-1', role: 'student', name: 'Aarav Sharma', email: 'student.aarav@example.com', password: '123456',
            phone: '+91 98112 23344', location: 'Bengaluru, India', qualification: 'B.Tech', branch: 'Computer Science',
            gradYear: '2025', experienceLevel: 'Fresher', portfolioUrl: 'https://github.com/aaravsharma',
            status: 'Job Seeker', resume: null
          },
          {
            id: 'stu-2', role: 'student', name: 'Priya Nair', email: 'priya.nair@example.com', password: '123456',
            phone: '+91 98765 43210', location: 'Hyderabad, India', qualification: 'B.Tech', branch: 'Data Science',
            gradYear: '2025', experienceLevel: '0–1 Years', portfolioUrl: 'https://github.com/priyanair',
            status: 'Job Seeker',
            resume: {
              fileName: 'Priya_Nair_Resume.txt', uploadedAt: new Date(Date.now() - 86400000 * 3).toISOString(),
              text: 'Priya Nair | priya.nair@example.com | +91-9876543210 | github.com/priyanair\nSkills: Python, SQL, Data Analysis, Pandas, Excel, Power BI.\nExperience: Data Intern (6 months) - automated reporting dashboards saving 18% time.\nEducation: B.Tech CSE 2025.',
              skills: ['Python', 'SQL', 'Data Analysis', 'Pandas', 'Excel', 'Power BI'],
              score: 82, breakdown: { contact: 15, skills: 24, experience: 18, projects: 12, education: 13 },
              feedback: ['Add cloud skills like AWS or Docker for higher seniority match.']
            }
          },
          {
            id: 'stu-3', role: 'student', name: 'Rohan Verma', email: 'rohan.verma@example.com', password: '123456',
            phone: '+91 91234 56789', location: 'Pune, India', qualification: 'BCA', branch: 'Web Engineering',
            gradYear: '2025', experienceLevel: 'Fresher', portfolioUrl: 'https://github.com/rohanverma',
            status: 'Job Seeker',
            resume: {
              fileName: 'Rohan_Resume.txt', uploadedAt: new Date(Date.now() - 86400000 * 2).toISOString(),
              text: 'Rohan Verma | rohan.verma@example.com | Full Stack Developer\nSkills: HTML5, CSS3, JavaScript, React, Node.js, Git, MongoDB, REST APIs\nProjects: Built E-commerce store with React and Node.js.\nEducation: BCA Graduate 2025.',
              skills: ['HTML5', 'CSS3', 'JavaScript', 'React', 'Node.js', 'Git', 'MongoDB', 'REST APIs'],
              score: 76, breakdown: { contact: 10, skills: 26, experience: 12, projects: 15, education: 13 },
              feedback: ['Include quantified metrics in projects.', 'Add TypeScript or Docker to stand out.']
            }
          },
          {
            id: 'comp-1', role: 'company', name: 'TechNova Solutions', hrName: 'Ananya Rao',
            email: 'hr@technova.com', password: '123456', phone: '+91 80 4455 6677',
            location: 'Bengaluru, India', industry: 'IT & Cloud Services', companySize: 'Mid-Size (51–500)',
            website: 'https://technova.example.com', about: 'Enterprise cloud and modern web product engineering firm.'
          },
          {
            id: 'comp-2', role: 'company', name: 'FinPulse Systems', hrName: 'Vikram Mehta',
            email: 'careers@finpulse.com', password: '123456', phone: '+91 22 3344 5566',
            location: 'Mumbai, India', industry: 'FinTech', companySize: 'Enterprise (500+)',
            website: 'https://finpulse.example.com', about: 'Digital banking and payment microservice solutions.'
          },
          {
            id: 'comp-3', role: 'company', name: 'GreenGrid Analytics', hrName: 'Meera Iyer',
            email: 'talent@greengrid.in', password: '123456', phone: '+91 40 2233 4455',
            location: 'Remote / Hyderabad', industry: 'AI & Data Science', companySize: 'Startup (1–50)',
            website: 'https://greengrid.example.in', about: 'AI analytics for workforce, energy, and climate intelligence.'
          },
          { id: 'adm-1', role: 'admin', name: 'Portal Administrator', email: 'admin@skillbridge.ai', password: 'admin123' }
        ],
        jobs: [
          {
            id: 'job-1', companyId: 'comp-1', companyName: 'TechNova Solutions', title: 'Junior Full-Stack Developer',
            location: 'Bengaluru (Hybrid)', salary: '₹6 – 9 LPA', experience: '0–2 Years',
            skills: ['JavaScript', 'React', 'Node.js', 'SQL', 'Git', 'Docker'],
            description: 'Build scalable web apps to modernize enterprise workflows. Fresh graduates encouraged to apply.',
            createdAt: new Date(Date.now() - 86400000 * 5).toISOString(), status: 'Active'
          },
          {
            id: 'job-2', companyId: 'comp-3', companyName: 'GreenGrid Analytics', title: 'Associate Data & AI Analyst',
            location: 'Remote', salary: '₹5.5 – 8 LPA', experience: '0–1 Years',
            skills: ['Python', 'SQL', 'Data Analysis', 'Pandas', 'Power BI', 'Machine Learning'],
            description: 'Analyze labor & sustainability datasets, build predictive dashboards, and support ML pipelines.',
            createdAt: new Date(Date.now() - 86400000 * 4).toISOString(), status: 'Active'
          },
          {
            id: 'job-3', companyId: 'comp-2', companyName: 'FinPulse Systems', title: 'Backend Java & Cloud Engineer',
            location: 'Mumbai', salary: '₹8 – 12 LPA', experience: '1–3 Years',
            skills: ['Java', 'Spring Boot', 'SQL', 'REST APIs', 'AWS', 'Docker'],
            description: 'Develop high-throughput payment microservices and deploy containerized APIs on AWS.',
            createdAt: new Date(Date.now() - 86400000 * 2).toISOString(), status: 'Active'
          },
          {
            id: 'job-4', companyId: 'comp-1', companyName: 'TechNova Solutions', title: 'Frontend UI Engineer',
            location: 'Bengaluru', salary: '₹5 – 7.5 LPA', experience: '0–2 Years',
            skills: ['HTML5', 'CSS3', 'JavaScript', 'React', 'TypeScript', 'Tailwind CSS', 'Figma'],
            description: 'Craft accessible, responsive interfaces in React & TypeScript with product designers.',
            createdAt: new Date(Date.now() - 86400000).toISOString(), status: 'Active'
          },
          {
            id: 'job-5', companyId: 'comp-3', companyName: 'GreenGrid Analytics', title: 'Cloud & DevOps Trainee',
            location: 'Hyderabad', salary: '₹4.5 – 6.5 LPA', experience: 'Fresher',
            skills: ['Linux', 'Git', 'Docker', 'AWS', 'CI/CD', 'Python'],
            description: 'Entry-level role to learn production CI/CD pipelines, cloud automation, and containers.',
            createdAt: new Date().toISOString(), status: 'Active'
          }
        ],
        applications: [
          { id: 'app-1', jobId: 'job-2', studentId: 'stu-2', appliedAt: new Date(Date.now() - 86400000).toISOString(), status: 'Shortlisted' }
        ],
        notifications: [
          {
            id: 'not-1', userId: 'stu-2', type: 'shortlisted', read: false,
            title: 'You were Shortlisted!',
            message: 'GreenGrid Analytics shortlisted your application for Associate Data & AI Analyst.',
            createdAt: new Date(Date.now() - 3600000 * 5).toISOString()
          }
        ]
      };
    }

    let db = loadDB();
    let uiState = {
      authRole: 'student', authMode: 'login', studentTab: 'matches',
      companyTab: 'jobs', adminTab: 'overview', searchQuery: '', minMatchFilter: 0, charts: {},
      chatOpen: false, chatHistory: [],
      aiContext: { lastJobId: null, lastCompanyId: null, lastSkill: null, lastStudentId: null, lastTopic: null }
    };

    function loadDB() {
      try {
        const raw = localStorage.getItem(DB_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          if (!parsed.notifications) parsed.notifications = [];
          if (!parsed.aiConfig) parsed.aiConfig = { provider: 'local', apiKey: '' };
          return parsed;
        }
      } catch (e) {}
      const seed = getSeedData();
      localStorage.setItem(DB_KEY, JSON.stringify(seed));
      return seed;
    }

    function saveDB() { localStorage.setItem(DB_KEY, JSON.stringify(db)); }
    function getCurrentUser() { return db.users.find(u => u.id === db.currentUserId) || null; }

    function escapeHtml(str) {
      if (str === null || str === undefined) return '';
      return String(str).replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;').replace(/'/g, '&#039;');
    }

    function showToast(msg, type = 'success') {
      const c = document.getElementById('toast-container');
      const colors = { success: 'bg-emerald-600', error: 'bg-rose-600', info: 'bg-indigo-600', warning: 'bg-amber-500' };
      const icons = { success: 'fa-circle-check', error: 'fa-circle-exclamation', info: 'fa-bell', warning: 'fa-triangle-exclamation' };
      const el = document.createElement('div');
      el.className = `${colors[type]} text-white px-4 py-3 rounded-xl shadow-xl text-xs sm:text-sm font-medium fade-in flex items-center gap-2.5`;
      el.innerHTML = `<i class="fa-solid ${icons[type]}"></i><span>${escapeHtml(msg)}</span>`;
      c.appendChild(el);
      setTimeout(() => el.remove(), 4500);
    }

    function openModal(html) {
      document.getElementById('modal-content').innerHTML = html;
      document.getElementById('modal-backdrop').classList.remove('hidden');
    }
    function closeModal() {
      document.getElementById('modal-backdrop').classList.add('hidden');
      document.getElementById('modal-content').innerHTML = '';
    }
    document.getElementById('modal-backdrop').addEventListener('click', e => { if (e.target.id === 'modal-backdrop') closeModal(); });

    function destroyCharts() {
      Object.values(uiState.charts).forEach(c => c && c.destroy && c.destroy());
      uiState.charts = {};
    }

    // ==================== IN-APP NOTIFICATION ENGINE ====================

    function pushNotification(userId, title, message, type = 'info') {
      db.notifications.unshift({
        id: 'not-' + Date.now() + Math.random().toString(36).slice(2, 5),
        userId, title, message, type, read: false, createdAt: new Date().toISOString()
      });
      saveDB();
    }

    function openNotificationsModal() {
      const user = getCurrentUser();
      if (!user) return;
      const myNotes = db.notifications.filter(n => n.userId === user.id);
      const badgeStyles = {
        shortlisted: 'bg-indigo-100 text-indigo-700 border-indigo-200',
        hired: 'bg-emerald-100 text-emerald-700 border-emerald-200',
        rejected: 'bg-rose-100 text-rose-700 border-rose-200',
        applied: 'bg-blue-100 text-blue-700 border-blue-200',
        info: 'bg-slate-100 text-slate-700 border-slate-200'
      };
      openModal(`
        <div class="space-y-4">
          <div class="flex items-center justify-between">
            <div>
              <h3 class="text-lg font-bold text-slate-900"><i class="fa-solid fa-bell text-indigo-600 mr-2"></i>Notification Alerts</h3>
              <p class="text-xs text-slate-500">Live updates for Shortlisted, Hired, Rejected & Applications</p>
            </div>
            <button onclick="closeModal()" class="text-slate-400 hover:text-slate-700 p-1"><i class="fa-solid fa-xmark text-lg"></i></button>
          </div>
          <div class="space-y-2.5 max-h-96 overflow-y-auto">
            ${myNotes.length ? myNotes.map(n => `
              <div class="p-3.5 rounded-xl border ${n.read ? 'bg-white border-slate-200' : 'bg-indigo-50/60 border-indigo-200'}">
                <div class="flex justify-between items-start gap-2">
                  <div class="flex items-center gap-2">
                    <span class="px-2 py-0.5 rounded-md text-[10px] font-bold uppercase border ${badgeStyles[n.type] || badgeStyles.info}">${escapeHtml(n.type)}</span>
                    <h4 class="font-bold text-sm text-slate-900">${escapeHtml(n.title)}</h4>
                  </div>
                  <span class="text-[10px] text-slate-400 whitespace-nowrap">${new Date(n.createdAt).toLocaleString()}</span>
                </div>
                <p class="text-xs text-slate-600 mt-1.5">${escapeHtml(n.message)}</p>
              </div>
            `).join('') : `<p class="p-8 text-center text-xs text-slate-500">No notifications yet.</p>`}
          </div>
        </div>
      `);
      myNotes.forEach(n => n.read = true);
      saveDB();
      renderNavbar(user);
    }

    // ==================== ROBUST PDF EXTRACTION & RESUME ENGINE ====================

    let _pdfWorkerBlobUrl = null;
    async function ensurePdfJsWorker() {
      if (!window.pdfjsLib) return false;
      if (_pdfWorkerBlobUrl) {
        pdfjsLib.GlobalWorkerOptions.workerSrc = _pdfWorkerBlobUrl;
        return true;
      }
      try {
        const res = await fetch(PDF_WORKER_CDN);
        if (res.ok) {
          const code = await res.text();
          _pdfWorkerBlobUrl = URL.createObjectURL(new Blob([code], { type: 'application/javascript' }));
          pdfjsLib.GlobalWorkerOptions.workerSrc = _pdfWorkerBlobUrl;
          return true;
        }
      } catch (err) {
        // Ignore and fall back to CDN string
      }
      pdfjsLib.GlobalWorkerOptions.workerSrc = PDF_WORKER_CDN;
      return true;
    }

    function reconstructPdfPageLines(items) {
      if (!items || !items.length) return '';
      const positioned = items
        .filter(it => it && typeof it.str === 'string')
        .map(it => {
          const tr = it.transform || [1, 0, 0, 1, 0, 0];
          const fontSize = Math.hypot(tr[0], tr[1]) || Math.abs(tr[3]) || 10;
          return {
            str: it.str,
            x: tr[4] || 0,
            y: tr[5] || 0,
            width: it.width || 0,
            fontSize
          };
        });

      positioned.sort((a, b) => b.y - a.y || a.x - b.x);
      const lines = [];
      for (const item of positioned) {
        const tol = Math.max(3, item.fontSize * 0.45);
        let line = lines.find(l => Math.abs(l.y - item.y) <= tol);
        if (!line) {
          line = { y: item.y, items: [] };
          lines.push(line);
        }
        line.items.push(item);
      }

      return lines
        .sort((a, b) => b.y - a.y)
        .map(line => {
          line.items.sort((a, b) => a.x - b.x);
          let out = '';
          let prevEndX = null;
          for (const it of line.items) {
            if (!it.str) continue;
            if (prevEndX !== null && out && !out.endsWith(' ') && !it.str.startsWith(' ')) {
              const gap = it.x - prevEndX;
              if (gap > Math.max(1.5, it.fontSize * 0.18)) {
                out += ' ';
              }
            }
            out += it.str;
            const estWidth = it.width > 0 ? it.width : it.str.length * it.fontSize * 0.45;
            prevEndX = it.x + estWidth;
          }
          return out.trim();
        })
        .filter(Boolean)
        .join('\n');
    }

    async function extractTextFallbackPdf(uint8) {
      const latin = new TextDecoder('latin1').decode(uint8);
      const chunks = [];
      const streamRegex = /stream\r?\n([\s\S]*?)\r?\nendstream/g;
      let match;
      while ((match = streamRegex.exec(latin)) !== null) {
        const rawStr = match[1];
        const rawBytes = new Uint8Array(rawStr.length);
        for (let i = 0; i < rawStr.length; i++) rawBytes[i] = rawStr.charCodeAt(i) & 0xff;
        let decoded = rawStr;
        if (typeof DecompressionStream !== 'undefined' && rawBytes.length > 2 && rawBytes[0] === 0x78) {
          try {
            const ds = new DecompressionStream('deflate');
            const writer = ds.writable.getWriter();
            writer.write(rawBytes);
            writer.close();
            const buf = await new Response(ds.readable).arrayBuffer();
            decoded = new TextDecoder('latin1').decode(buf);
          } catch (e) {}
        }
        const tjBlocks = decoded.match(/\(([^()\\]*(?:\\.[^()\\]*)*)\)\s*Tj|\[([^\]]*)\]\s*TJ/g);
        if (tjBlocks) {
          for (const block of tjBlocks) {
            const inner = block.match(/\(([^()\\]*(?:\\.[^()\\]*)*)\)/g);
            if (inner) {
              chunks.push(inner.map(s => s.slice(1, -1).replace(/\\([()\\])/g, '$1')).join(''));
            }
          }
        }
      }
      return chunks.join(' ').replace(/\s+/g, ' ').trim();
    }

    async function extractTextFromPdfFile(file) {
      const arrayBuffer = await file.arrayBuffer();
      const uint8 = new Uint8Array(arrayBuffer);

      if (window.pdfjsLib) {
        await ensurePdfJsWorker();
        try {
          const pdf = await pdfjsLib.getDocument({
            data: uint8.slice(),
            useWorkerFetch: false,
            isEvalSupported: false
          }).promise;
          const pages = [];
          for (let i = 1; i <= pdf.numPages; i++) {
            const page = await pdf.getPage(i);
            const content = await page.getTextContent();
            const pageText = reconstructPdfPageLines(content.items);
            if (pageText) pages.push(pageText);
          }
          const combined = pages.join('\n').trim();
          if (combined.length > 0) return combined;
        } catch (err) {
          console.warn('PDF.js extraction fallback triggered:', err);
        }
      }

      return await extractTextFallbackPdf(uint8);
    }

    function extractSkillsFromText(text) {
      if (!text) return [];
      const lower = text.toLowerCase();
      const found = new Set();
      const keys = Object.keys(SKILL_ALIASES).sort((a, b) => b.length - a.length);
      for (const key of keys) {
        const escaped = key.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
        const regex = new RegExp(`(?:^|[^a-z0-9])${escaped}(?:$|[^a-z0-9])`, 'i');
        if (regex.test(lower)) found.add(SKILL_ALIASES[key]);
      }
      return Array.from(found);
    }

    function analyzeResumeText(text, fileName = 'Resume.txt') {
      const skills = extractSkillsFromText(text);
      const lower = text.toLowerCase();
      let contact = 0;
      if (/[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,}/i.test(text)) contact += 6;
      if (/(\+?\d[\d\s-]{8,}\d)/.test(text)) contact += 5;
      if (/(linkedin|github|portfolio|leetcode)/i.test(lower)) contact += 4;

      const skillsScore = Math.min(30, skills.length * 4 + (skills.length >= 5 ? 6 : 0));

      let experience = 0;
      const expWords = ['experience', 'intern', 'internship', 'worked', 'developer', 'engineer', 'analyst', 'built', 'developed', 'designed'];
      experience += Math.min(15, expWords.filter(w => lower.includes(w)).length * 3);
      if (/(\d+%|\d+\s*(months?|years?|projects))/i.test(text)) experience += 10;
      else if (text.length > 350) experience += 4;

      let projects = 0;
      if (/(project|capstone|built|created|application|system|dashboard|website)/i.test(lower)) projects += 10;
      if (text.length > 500) projects += 5;

      let education = 0;
      if (/(b\.?tech|b\.?e|bca|mca|b\.?sc|bachelor|master|degree|university|college|graduate)/i.test(lower)) education += 10;
      if (/(certif|aws|google|coursera|udemy|nptel|bootcamp)/i.test(lower)) education += 5;

      const score = Math.min(100, Math.max(18, contact + skillsScore + experience + projects + education));
      const feedback = [];
      if (contact < 12) feedback.push('Include complete contact details (email, phone, GitHub/LinkedIn).');
      if (skills.length < 5) feedback.push('Add more verifiable technical skills to pass ATS filters.');
      if (experience < 18) feedback.push('Use action verbs and quantified impact (e.g., "Reduced load time by 25%").');
      if (projects < 12) feedback.push('Highlight 2–3 hands-on projects with tech stack details.');
      if (education < 12) feedback.push('Mention your degree, graduation year, and certifications.');
      if (!feedback.length) feedback.push('Strong resume! Keep tailoring keywords to each target job.');

      return { fileName, uploadedAt: new Date().toISOString(), text, skills, score, breakdown: { contact, skills: skillsScore, experience, projects, education }, feedback };
    }

    function computeJobMatch(studentSkills = [], jobSkills = []) {
      if (!jobSkills.length) return { matchPercent: 100, matchedSkills: [], missingSkills: [] };
      const set = new Set(studentSkills.map(s => s.toLowerCase()));
      const matchedSkills = [], missingSkills = [];
      for (const req of jobSkills) (set.has(req.toLowerCase()) ? matchedSkills : missingSkills).push(req);
      return { matchPercent: Math.round((matchedSkills.length / jobSkills.length) * 100), matchedSkills, missingSkills };
    }

    function computeMarketSkillGap(jobSkills = []) {
      const studentsWithResume = db.users.filter(u => u.role === 'student' && u.resume);
      const total = studentsWithResume.length;
      if (!total || !jobSkills.length) {
        return { totalCandidates: total, avgReadiness: 0, readyCount: 0, nearReadyCount: 0, skillSupply: jobSkills.map(s => ({ skill: s, coveragePercent: 0, gapSeverity: 'Critical Gap' })) };
      }
      let sumMatch = 0, readyCount = 0, nearReadyCount = 0;
      const skillCounts = {};
      jobSkills.forEach(s => skillCounts[s] = 0);

      for (const stu of studentsWithResume) {
        const { matchPercent, matchedSkills } = computeJobMatch(stu.resume.skills, jobSkills);
        sumMatch += matchPercent;
        if (matchPercent >= 70) readyCount++;
        else if (matchPercent >= 40) nearReadyCount++;
        matchedSkills.forEach(ms => { if (skillCounts[ms] !== undefined) skillCounts[ms]++; });
      }

      const skillSupply = jobSkills.map(skill => {
        const coveragePercent = Math.round((skillCounts[skill] / total) * 100);
        const gapSeverity = coveragePercent < 35 ? 'Critical Gap' : coveragePercent < 65 ? 'Moderate Gap' : 'Well Supplied';
        return { skill, coveragePercent, gapSeverity };
      });
      return { totalCandidates: total, avgReadiness: Math.round(sumMatch / total), readyCount, nearReadyCount, skillSupply };
    }

    function getSkillYouTubeResource(skill) {
      if (YOUTUBE_CATALOG[skill]) return YOUTUBE_CATALOG[skill];
      return {
        hours: '2–6 hrs', level: 'Beginner–Int.',
        channel: 'YouTube Tutorials',
        title: `${skill} Full Course Tutorial for Beginners`,
        url: `https://www.youtube.com/results?search_query=${encodeURIComponent(skill + ' full course tutorial')}`,
        reason: `Requested directly by active employers to bridge role-specific skill gaps.`
      };
    }

    function getStudentLaggingSkillsAnalysis(student) {
      const mySkills = student.resume ? student.resume.skills : [];
      const activeJobs = db.jobs.filter(j => j.status === 'Active');
      const freq = {};
      activeJobs.forEach(job => {
        computeJobMatch(mySkills, job.skills).missingSkills.forEach(ms => freq[ms] = (freq[ms] || 0) + 1);
      });
      return Object.entries(freq).map(([skill, jobCount]) => ({
        skill, jobCount,
        boostPercent: Math.round((jobCount / Math.max(1, activeJobs.length)) * 100),
        youtube: getSkillYouTubeResource(skill)
      })).sort((a, b) => b.jobCount - a.jobCount);
    }

    // ==================== INTELLIGENT CONTEXT-AWARE AI ASSISTANT ====================

    function toggleAIChat() {
      uiState.chatOpen = !uiState.chatOpen;
      const box = document.getElementById('ai-chat-box');
      if (uiState.chatOpen) {
        box.classList.remove('hidden');
        if (!uiState.chatHistory.length) initAIChatGreeting();
        updateAIModeLabel();
        renderAIChatMessages();
      } else {
        box.classList.add('hidden');
      }
    }

    function clearAIChat() {
      uiState.chatHistory = [];
      uiState.aiContext = { lastJobId: null, lastCompanyId: null, lastSkill: null, lastStudentId: null, lastTopic: null };
      initAIChatGreeting();
      renderAIChatMessages();
    }

    function updateAIModeLabel() {
      const lbl = document.getElementById('ai-mode-label');
      if (!lbl) return;
      const cfg = db.aiConfig || { provider: 'local', apiKey: '' };
      lbl.textContent = cfg.apiKey && cfg.provider !== 'local'
        ? `Live ${cfg.provider.toUpperCase()} Connected`
        : 'Smart Context Engine (Answers Any Question)';
    }

    function openAISettingsModal() {
      const cfg = db.aiConfig || { provider: 'local', apiKey: '' };
      openModal(`
        <div class="space-y-4">
          <div class="flex justify-between items-start">
            <div>
              <h3 class="text-lg font-bold text-slate-900"><i class="fa-solid fa-robot text-indigo-600 mr-2"></i>AI Assistant Settings</h3>
              <p class="text-xs text-slate-500 mt-1">Built-in Smart Context AI handles live portal data, roadmaps, interview prep, skill explanations, and career advice automatically. Optionally add a Gemini, OpenAI, or Groq API key.</p>
            </div>
            <button onclick="closeModal()" class="text-slate-400 hover:text-slate-700"><i class="fa-solid fa-xmark"></i></button>
          </div>
          <form onsubmit="saveAIConfig(event)" class="space-y-3">
            <select id="ai-provider-select" class="w-full px-3 py-2 text-sm border rounded-xl bg-white">
              <option value="local" ${cfg.provider==='local'?'selected':''}>Built-in Smart Portal AI (Free, Instant)</option>
              <option value="gemini" ${cfg.provider==='gemini'?'selected':''}>Google Gemini API</option>
              <option value="openai" ${cfg.provider==='openai'?'selected':''}>OpenAI GPT API</option>
              <option value="groq" ${cfg.provider==='groq'?'selected':''}>Groq Llama API</option>
            </select>
            <input id="ai-api-key" type="password" value="${escapeHtml(cfg.apiKey)}" placeholder="Optional API Key (leave blank for Built-in Smart AI)" class="w-full px-3 py-2 text-sm border rounded-xl" />
            <div class="flex justify-end gap-2">
              <button type="button" onclick="closeModal()" class="px-3 py-2 text-xs text-slate-600">Cancel</button>
              <button type="submit" class="px-4 py-2 rounded-xl bg-indigo-600 text-white text-xs font-bold">Save Mode</button>
            </div>
          </form>
        </div>
      `);
    }

    function saveAIConfig(e) {
      e.preventDefault();
      db.aiConfig = { provider: document.getElementById('ai-provider-select').value, apiKey: document.getElementById('ai-api-key').value.trim() };
      saveDB(); updateAIModeLabel(); closeModal(); showToast('AI Assistant mode updated!');
    }

    function initAIChatGreeting() {
      const user = getCurrentUser();
      const greet = !user
        ? `Hello! I'm <strong>SkillBridge AI</strong>. Ask me anything—specific jobs, salaries, tech skills, YouTube courses, resume scoring rules, interview prep, or demo accounts!`
        : user.role === 'student'
        ? `Hi <strong>${escapeHtml(user.name)}</strong>! Ask me anything: e.g., <em>"Which job pays the most?"</em>, <em>"Give me a 2-week learning roadmap"</em>, <em>"Interview questions for React"</em>, or <em>"Am I eligible for FinPulse?"</em>.`
        : user.role === 'company'
        ? `Hi <strong>${escapeHtml(user.name)}</strong>! Ask me anything: e.g., <em>"Who is the best candidate for Junior Full-Stack?"</em>, <em>"Compare Priya and Rohan"</em>, <em>"Which skills are scarce?"</em>, or <em>"Interview questions for Priya"</em>.`
        : `Hi <strong>Admin</strong>! Ask me about placement rates, highest paying jobs, skill demand vs supply, student profiles, or application pipelines.`;
      uiState.chatHistory = [{ sender: 'ai', html: greet }];
    }

    function renderAIChatMessages() {
      const user = getCurrentUser();
      const msgDiv = document.getElementById('ai-chat-messages');
      const chipsDiv = document.getElementById('ai-quick-chips');
      if (!msgDiv) return;

      msgDiv.innerHTML = uiState.chatHistory.map(m => `
        <div class="flex ${m.sender === 'user' ? 'justify-end' : 'justify-start'}">
          <div class="max-w-[90%] px-3 py-2 rounded-xl leading-relaxed ${m.sender === 'user' ? 'bg-indigo-600 text-white rounded-br-none' : 'bg-white border border-slate-200 text-slate-700 rounded-bl-none shadow-sm'}">
            ${m.html}
          </div>
        </div>
      `).join('');
      msgDiv.scrollTop = msgDiv.scrollHeight;

      const chips = !user
        ? ['Highest paying job?', 'Show remote & fresher jobs', 'How is resume scored?', 'Demo login details']
        : user.role === 'student'
        ? ['Best jobs for me', 'My study roadmap', 'How to reach 90+ resume score?', 'Project ideas for me']
        : user.role === 'company'
        ? ['Rank top candidates', 'Compare Priya and Rohan', 'Scarce skills report', 'Interview questions']
        : ['Placement rate?', 'Top skill shortages?', 'All active jobs & salaries', 'Application summary'];

      chipsDiv.innerHTML = chips.map(c => `
        <button type="button" onclick="askAIQuick('${c.replace(/'/g, "\\'")}')"
          class="text-[10px] font-semibold px-2 py-1 rounded-full bg-indigo-50 text-indigo-700 hover:bg-indigo-100 border border-indigo-200">
          ${c}
        </button>
      `).join('');
    }

    function askAIQuick(question) {
      document.getElementById('ai-chat-input').value = question;
      handleAIChatSubmit(new Event('submit'));
    }

    async function handleAIChatSubmit(e) {
      e.preventDefault();
      const input = document.getElementById('ai-chat-input');
      const q = input.value.trim();
      if (!q) return;
      input.value = '';
      uiState.chatHistory.push({ sender: 'user', html: escapeHtml(q) });

      const cfg = db.aiConfig || { provider: 'local', apiKey: '' };
      if (cfg.apiKey && cfg.provider !== 'local') {
        uiState.chatHistory.push({ sender: 'ai', html: '<i class="fa-solid fa-spinner fa-spin mr-1"></i> Thinking...' });
        renderAIChatMessages();
        const llmReply = await callExternalLLM(q, getCurrentUser(), cfg);
        uiState.chatHistory.pop();
        uiState.chatHistory.push({ sender: 'ai', html: llmReply || generateSmartLocalAIReply(q, getCurrentUser()) });
      } else {
        uiState.chatHistory.push({ sender: 'ai', html: generateSmartLocalAIReply(q, getCurrentUser()) });
      }
      renderAIChatMessages();
    }

    function buildContextSummaryForLLM(user) {
      const jobsSummary = db.jobs.map(j => `${j.title} at ${j.companyName} (${j.location}, ${j.salary}, exp: ${j.experience}, skills: ${j.skills.join(', ')})`).join(' | ');
      if (!user) return `Guest user. Available jobs: ${jobsSummary}`;
      if (user.role === 'student') return `Student: ${user.name}, Email: ${user.email}, Qual: ${user.qualification} ${user.branch}, Resume Score: ${user.resume ? user.resume.score + '/100' : 'None'}, Skills: ${user.resume ? user.resume.skills.join(', ') : 'None'}. Jobs: ${jobsSummary}`;
      if (user.role === 'company') {
        const seekers = db.users.filter(u => u.role === 'student' && u.resume).map(s => `${s.name} (Score ${s.resume.score}, Skills: ${s.resume.skills.join(', ')})`).join(' | ');
        return `Company: ${user.name} (${user.industry}). Candidates: ${seekers}. Jobs: ${jobsSummary}`;
      }
      return `Admin. Jobs: ${db.jobs.length}, Students: ${db.users.filter(u=>u.role==='student').length}, Companies: ${db.users.filter(u=>u.role==='company').length}`;
    }

    async function callExternalLLM(query, user, cfg) {
      const sysPrompt = `You are SkillBridge AI, an accurate career & hiring assistant. Answer every question directly and concisely in simple HTML (<strong>, <br>, •). Live Context: ${buildContextSummaryForLLM(user)}`;
      try {
        if (cfg.provider === 'gemini') {
          const res = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent?key=${encodeURIComponent(cfg.apiKey)}`, {
            method: 'POST', headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ contents: [{ parts: [{ text: `${sysPrompt}\n\nQuestion: ${query}` }] }] })
          });
          const txt = (await res.json())?.candidates?.[0]?.content?.parts?.[0]?.text;
          if (txt) return escapeHtml(txt).replace(/\n/g, '<br>');
        } else {
          const url = cfg.provider === 'groq' ? 'https://api.groq.com/openai/v1/chat/completions' : 'https://api.openai.com/v1/chat/completions';
          const model = cfg.provider === 'groq' ? 'llama-3.1-8b-instant' : 'gpt-4o-mini';
          const res = await fetch(url, {
            method: 'POST', headers: { 'Content-Type': 'application/json', 'Authorization': `Bearer ${cfg.apiKey}` },
            body: JSON.stringify({ model, messages: [{ role: 'system', content: sysPrompt }, { role: 'user', content: query }] })
          });
          const txt = (await res.json())?.choices?.[0]?.message?.content;
          if (txt) return escapeHtml(txt).replace(/\n/g, '<br>');
        }
      } catch (e) {}
      return null;
    }

    function parseSalaryRange(salaryStr = '') {
      const nums = (salaryStr.match(/\d+(?:\.\d+)?/g) || []).map(Number);
      if (!nums.length) return { min: 0, max: 0, avg: 0 };
      const min = nums[0];
      const max = nums.length > 1 ? nums[1] : nums[0];
      return { min, max, avg: (min + max) / 2 };
    }

    function findBestMatchingJobsFromQuery(q) {
      const stop = new Set(['what', 'which', 'about', 'tell', 'give', 'show', 'jobs', 'job', 'role', 'roles', 'for', 'the', 'and', 'with', 'are', 'is', 'can', 'how', 'much', 'does', 'pay', 'salary', 'details', 'eligible', 'eligibility', 'apply', 'need', 'needed', 'skills', 'required', 'at', 'in', 'to', 'me', 'my', 'i', 'am']);
      const tokens = q.toLowerCase().replace(/[^a-z0-9\s]/g, ' ').split(/\s+/).filter(w => w.length > 2 && !stop.has(w));
      const scored = db.jobs.map(j => {
        const titleL = j.title.toLowerCase();
        const compL = j.companyName.toLowerCase();
        let score = 0;
        if (q.includes(titleL)) score += 100;
        for (const t of tokens) {
          if (titleL.includes(t)) score += 15;
          if (compL.includes(t)) score += 8;
          if (j.location.toLowerCase().includes(t)) score += 6;
          if (j.skills.some(s => s.toLowerCase() === t)) score += 5;
        }
        return { job: j, score };
      }).filter(x => x.score >= 12).sort((a, b) => b.score - a.score);
      return scored.map(x => x.job);
    }

    function findStudentsInQuery(q) {
      return db.users.filter(u => u.role === 'student').filter(s => {
        const full = s.name.toLowerCase();
        const parts = full.split(/\s+/);
        return q.includes(full) || parts.some(p => p.length > 2 && new RegExp(`\\b${p}\\b`, 'i').test(q));
      });
    }

    function findCompaniesInQuery(q) {
      return db.users.filter(u => u.role === 'company').filter(c => {
        const full = c.name.toLowerCase();
        const first = full.split(/\s+/)[0];
        return q.includes(full) || (first.length > 3 && q.includes(first));
      });
    }

    function tryEvaluateSimpleMath(rawQuery) {
      const cleaned = rawQuery.toLowerCase().replace(/^(what is|calculate|calc|solve|evaluate|=)\s*/i, '').replace(/\?+$/, '').trim();
      if (!/^[0-9+\-*/().%\s]+$/.test(cleaned) || !/[+\-*/%]/.test(cleaned)) return null;
      try {
        const val = Function(`"use strict"; return (${cleaned})`)();
        if (typeof val === 'number' && Number.isFinite(val)) return { expr: cleaned, result: Number(val.toFixed(4)) };
      } catch (e) {}
      return null;
    }

    function generateSmartLocalAIReply(query, user) {
      const q = query.toLowerCase().trim();
      const allStudents = db.users.filter(u => u.role === 'student');
      const allCompanies = db.users.filter(u => u.role === 'company');
      const activeJobs = db.jobs.filter(j => j.status === 'Active');

      const mathRes = tryEvaluateSimpleMath(query);
      if (mathRes) return `<strong>Calculation:</strong> <code>${escapeHtml(mathRes.expr)}</code> = <strong>${mathRes.result}</strong>`;

      if (/^(hi|hello|hey|good morning|good afternoon|good evening|namaste|yo)\b[!. ]*$/i.test(q) || q.includes('who are you') || q.includes('what can you do')) {
        return `Hello${user ? ' <strong>' + escapeHtml(user.name) + '</strong>' : ''}! I can give exact, real-time answers on anything in SkillBridge AI:<br>• <strong>Jobs & Filters:</strong> salaries, highest-paying, remote, fresher, location, eligibility<br>• <strong>Skills & Courses:</strong> explanations, demand vs supply, YouTube tutorials, multi-week roadmaps<br>• <strong>Resumes & Projects:</strong> exact 100-pt rubric, your score gaps, custom project ideas, cover letters<br>• <strong>Hiring & Analytics:</strong> candidate rankings, comparisons, interview Q&A, placement stats`;
      }
      if (/^(thanks|thank you|thx|awesome|great|cool|ok|okay)\b[!. ]*$/i.test(q)) {
        return `You're welcome${user ? ', <strong>' + escapeHtml(user.name) + '</strong>' : ''}! Feel free to ask any follow-up question anytime.`;
      }

      const isFollowUp = /\b(it|that|this role|this job|this company|him|her|them|more details|elaborate)\b/.test(q) && q.split(/\s+/).length <= 9;
      if (isFollowUp && uiState.aiContext.lastJobId) {
        const j = db.jobs.find(x => x.id === uiState.aiContext.lastJobId);
        if (j) {
          if (q.includes('salary') || q.includes('pay') || q.includes('package')) {
            return `<strong>${escapeHtml(j.title)}</strong> at ${escapeHtml(j.companyName)} pays <strong>${escapeHtml(j.salary)}</strong> (${escapeHtml(j.location)}, ${escapeHtml(j.experience)}).`;
          }
          if (q.includes('skill') || q.includes('youtube') || q.includes('learn') || q.includes('missing')) {
            const links = j.skills.map(sk => {
              const yt = getSkillYouTubeResource(sk);
              return `• <strong>${escapeHtml(sk)}</strong>: <a href="${yt.url}" target="_blank" rel="noopener" class="text-rose-600 underline">${escapeHtml(yt.title)}</a> (${yt.hours})`;
            }).join('<br>');
            return `<strong>Required Skills & YouTube Links for ${escapeHtml(j.title)}:</strong><br>${links}`;
          }
          if (q.includes('who') || q.includes('candidate') || q.includes('applicant')) {
            const ranked = allStudents.filter(s => s.resume).map(s => ({ s, ...computeJobMatch(s.resume.skills, j.skills) })).sort((a, b) => b.matchPercent - a.matchPercent);
            return `<strong>Candidate Fit for ${escapeHtml(j.title)}:</strong><br>${ranked.map((r, i) => `${i+1}. <strong>${escapeHtml(r.s.name)}</strong> — ${r.matchPercent}% match (Missing: ${escapeHtml(r.missingSkills.join(', ') || 'None')})`).join('<br>')}`;
          }
        }
      }

      if (q.includes('demo') || q.includes('password') || (q.includes('login') && !q.includes('after'))) {
        return `<strong>Demo Accounts:</strong><br>• <strong>Student:</strong> <code>student.aarav@example.com</code> / <code>123456</code> (or <code>priya.nair@example.com</code>, <code>rohan.verma@example.com</code>)<br>• <strong>Company:</strong> <code>hr@technova.com</code> / <code>123456</code> (or <code>careers@finpulse.com</code>, <code>talent@greengrid.in</code>)<br>• <strong>Admin:</strong> <code>admin@skillbridge.ai</code> / <code>admin123</code>`;
      }

      if (q.includes('how') && (q.includes('upload') || q.includes('resume work') || q.includes('score calculated') || q.includes('scoring') || q.includes('rubric'))) {
        const myBreakdown = user && user.role === 'student' && user.resume
          ? `<br><br><strong>Your Current Breakdown (${user.resume.score}/100):</strong><br>• Contact & Links: ${user.resume.breakdown.contact}/15<br>• Technical Skills: ${user.resume.breakdown.skills}/30<br>• Experience & Impact: ${user.resume.breakdown.experience}/25<br>• Projects: ${user.resume.breakdown.projects}/15<br>• Education & Certs: ${user.resume.breakdown.education}/15`
          : '';
        return `<strong>How AI Resume Scoring (0–100) Works:</strong><br>• <strong>Contact & Links (15 pts):</strong> Email (+6), phone (+5), GitHub/LinkedIn (+4)<br>• <strong>Technical Skills (30 pts):</strong> Up to 30 pts based on verified skills detected<br>• <strong>Experience & Impact (25 pts):</strong> Action verbs (+15 max) + quantified %/months/years (+10)<br>• <strong>Projects (15 pts):</strong> Project keywords (+10) + depth (+5)<br>• <strong>Education & Certs (15 pts):</strong> Degree (+10) + certifications (+5)${myBreakdown}`;
      }

      if (q.includes('how') && (q.includes('match') || q.includes('skill gap') || q.includes('apply') || q.includes('notification') || q.includes('alert'))) {
        return `<strong>How SkillBridge AI Works:</strong><br>• <strong>Job Match %:</strong> <code>(Matched Skills / Total Job Skills) × 100</code>.<br>• <strong>Skill Gap Severity:</strong> Skills known by &lt;35% of seekers = <em>Critical Gap</em>; 35–64% = <em>Moderate Gap</em>; ≥65% = <em>Well Supplied</em>.<br>• <strong>Alerts:</strong> Applying or changing status (Shortlisted/Hired/Rejected) creates instant in-app Notification Alerts under the <i class="fa-solid fa-bell"></i> bell icon.`;
      }

      const mentionedStudents = findStudentsInQuery(q);
      const mentionedCompanies = findCompaniesInQuery(q);

      if ((q.includes('compare') || q.includes(' vs ') || q.includes('better')) && mentionedStudents.length >= 2) {
        const [a, b] = mentionedStudents;
        return `<strong>Candidate Comparison: ${escapeHtml(a.name)} vs ${escapeHtml(b.name)}</strong><br>
          • <strong>${escapeHtml(a.name)}:</strong> ${escapeHtml(a.qualification || '')} ${escapeHtml(a.branch || '')} | Resume: <strong>${a.resume ? a.resume.score + '/100' : 'None'}</strong> | Skills (${a.resume ? a.resume.skills.length : 0}): ${escapeHtml(a.resume ? a.resume.skills.join(', ') : 'None')}<br>
          • <strong>${escapeHtml(b.name)}:</strong> ${escapeHtml(b.qualification || '')} ${escapeHtml(b.branch || '')} | Resume: <strong>${b.resume ? b.resume.score + '/100' : 'None'}</strong> | Skills (${b.resume ? b.resume.skills.length : 0}): ${escapeHtml(b.resume ? b.resume.skills.join(', ') : 'None')}`;
      }

      if ((q.includes('compare') || q.includes(' vs ')) && mentionedCompanies.length >= 2) {
        const [c1, c2] = mentionedCompanies;
        const j1 = db.jobs.filter(j => j.companyId === c1.id);
        const j2 = db.jobs.filter(j => j.companyId === c2.id);
        return `<strong>Company Comparison:</strong><br>
          • <strong>${escapeHtml(c1.name)}</strong> (${escapeHtml(c1.industry)}, ${escapeHtml(c1.companySize)}, ${escapeHtml(c1.location)}): ${j1.length} job(s) — ${j1.map(j => `${escapeHtml(j.title)} (${escapeHtml(j.salary)})`).join(', ')}<br>
          • <strong>${escapeHtml(c2.name)}</strong> (${escapeHtml(c2.industry)}, ${escapeHtml(c2.companySize)}, ${escapeHtml(c2.location)}): ${j2.length} job(s) — ${j2.map(j => `${escapeHtml(j.title)} (${escapeHtml(j.salary)})`).join(', ')}`;
      }

      if (mentionedStudents.length === 1 && (user?.role === 'company' || user?.role === 'admin' || mentionedStudents[0].id === user?.id)) {
        const stu = mentionedStudents[0];
        uiState.aiContext.lastStudentId = stu.id;
        const stuApps = db.applications.filter(a => a.studentId === stu.id).map(a => {
          const j = db.jobs.find(x => x.id === a.jobId);
          return j ? `${j.title} (${a.status})` : a.status;
        });

        if (q.includes('interview') || q.includes('question')) {
          const skills = stu.resume ? stu.resume.skills.slice(0, 3) : ['Python', 'SQL'];
          return `<strong>Tailored Interview Questions for ${escapeHtml(stu.name)}:</strong><br>${skills.map((sk, idx) => {
            const info = SKILL_KNOWLEDGE[sk];
            return `${idx+1}. <strong>[${escapeHtml(sk)}]</strong> ${escapeHtml(info ? info.interviewQ : `Walk me through a project where you applied ${sk}.`)}`;
          }).join('<br>')}`;
        }

        return `<strong>Candidate Profile — ${escapeHtml(stu.name)}</strong> (${escapeHtml(stu.status)})<br>
          • Contact: ${escapeHtml(stu.email)} | ${escapeHtml(stu.phone || 'N/A')} | ${escapeHtml(stu.location || '')}<br>
          • Education: ${escapeHtml(stu.qualification || '')} ${escapeHtml(stu.branch || '')} (${escapeHtml(stu.gradYear || '')}) • Exp: ${escapeHtml(stu.experienceLevel || 'Fresher')}<br>
          • Resume Score: <strong>${stu.resume ? stu.resume.score + '/100' : 'Not uploaded'}</strong><br>
          • Skills: ${escapeHtml(stu.resume ? stu.resume.skills.join(', ') : 'None')}<br>
          • Applications: ${escapeHtml(stuApps.join(', ') || 'None yet')}`;
      }

      const matchedJobsFromQ = findBestMatchingJobsFromQuery(q);
      if (matchedJobsFromQ.length && !q.includes('compare') && !q.includes('highest') && !q.includes('lowest') && !q.includes('all jobs')) {
        const job = matchedJobsFromQ[0];
        uiState.aiContext.lastJobId = job.id;
        uiState.aiContext.lastCompanyId = job.companyId;
        const comp = db.users.find(u => u.id === job.companyId);

        if (user && user.role === 'student') {
          const mySkills = user.resume ? user.resume.skills : [];
          const { matchPercent, matchedSkills, missingSkills } = computeJobMatch(mySkills, job.skills);
          const ytTip = missingSkills.length
            ? `<br>• <strong>Bridge Gaps on YouTube:</strong> ${missingSkills.slice(0, 3).map(s => `<a href="${getSkillYouTubeResource(s).url}" target="_blank" rel="noopener" class="text-rose-600 underline">${escapeHtml(s)}</a>`).join(', ')}`
            : '';
          return `<strong>${escapeHtml(job.title)}</strong> at ${escapeHtml(job.companyName)}<br>
            • Location: ${escapeHtml(job.location)} | Salary: <strong>${escapeHtml(job.salary)}</strong> | Exp: ${escapeHtml(job.experience)}<br>
            • Your AI Match: <strong class="${matchPercent>=70?'text-emerald-600':matchPercent>=40?'text-amber-600':'text-rose-600'}">${user.resume ? matchPercent + '%' : 'Upload resume to calculate'}</strong><br>
            • Matched Skills: ${escapeHtml(matchedSkills.join(', ') || 'None')}<br>
            • Missing Skills: <span class="text-rose-600">${escapeHtml(missingSkills.join(', ') || 'None — You meet 100% of skills!')}</span>${ytTip}`;
        }

        const gap = computeMarketSkillGap(job.skills);
        const ranked = allStudents.filter(s => s.resume).map(s => ({ name: s.name, score: s.resume.score, ...computeJobMatch(s.resume.skills, job.skills) })).sort((a, b) => b.matchPercent - a.matchPercent);
        return `<strong>${escapeHtml(job.title)}</strong> — ${escapeHtml(job.companyName)} (${escapeHtml(job.salary)}, ${escapeHtml(job.location)})<br>
          • Required Skills: ${escapeHtml(job.skills.join(', '))}<br>
          • Pool Readiness: <strong>${gap.avgReadiness}%</strong> avg (${gap.readyCount} ready ≥70%, ${gap.nearReadyCount} near-ready)<br>
          • Top Candidate Matches: ${ranked.slice(0, 3).map(r => `${escapeHtml(r.name)} (<strong>${r.matchPercent}%</strong>)`).join(', ') || 'None'}<br>
          • HR Contact: ${escapeHtml(comp?.hrName || 'HR')} (${escapeHtml(comp?.email || '')})`;
      }

      if (mentionedCompanies.length === 1) {
        const comp = mentionedCompanies[0];
        uiState.aiContext.lastCompanyId = comp.id;
        const compJobs = db.jobs.filter(j => j.companyId === comp.id);
        return `<strong>${escapeHtml(comp.name)}</strong> — ${escapeHtml(comp.industry || 'Tech')} (${escapeHtml(comp.companySize || '')})<br>
          • HQ: ${escapeHtml(comp.location)} | HR: ${escapeHtml(comp.hrName || '')} (${escapeHtml(comp.email)})<br>
          • About: ${escapeHtml(comp.about || '')}<br>
          • Open Roles (${compJobs.length}):<br>${compJobs.map(j => `• <strong>${escapeHtml(j.title)}</strong> — ${escapeHtml(j.salary)}, ${escapeHtml(j.location)} [${escapeHtml(j.skills.join(', '))}]`).join('<br>')}`;
      }

      const mentionedSkills = extractSkillsFromText(query);
      if (mentionedSkills.length && !q.includes('project') && !q.includes('cover letter') && !q.includes('roadmap') && !q.includes('study plan')) {
        if (q.includes('interview') || q.includes('question')) {
          return mentionedSkills.slice(0, 3).map(sk => {
            const info = SKILL_KNOWLEDGE[sk];
            return `<strong>${escapeHtml(sk)} Interview Q&A:</strong><br>• <em>Q:</em> ${escapeHtml(info ? info.interviewQ : `Explain your practical experience with ${sk}.`)}<br>• <em>Sample Answer:</em> ${escapeHtml(info ? info.interviewA : `Focus on real project usage, performance trade-offs, and debugging with ${sk}.`)}`;
          }).join('<br><br>');
        }

        const sk = mentionedSkills[0];
        uiState.aiContext.lastSkill = sk;
        const info = SKILL_KNOWLEDGE[sk];
        const yt = getSkillYouTubeResource(sk);
        const jobsNeeding = activeJobs.filter(j => j.skills.some(s => s.toLowerCase() === sk.toLowerCase()));
        const skilledStudents = allStudents.filter(s => s.resume && s.resume.skills.some(x => x.toLowerCase() === sk.toLowerCase()));

        let statusLine = '';
        if (user?.role === 'student') {
          const hasSkill = user.resume && user.resume.skills.some(s => s.toLowerCase() === sk.toLowerCase());
          statusLine = `<br>• Your Status: ${user.resume ? (hasSkill ? '<span class="text-emerald-600 font-bold">Present on your resume</span>' : '<span class="text-rose-600 font-bold">Lagging skill — learning recommended</span>') : 'Upload your resume to verify'}`;
        } else {
          statusLine = `<br>• Candidate Supply: <strong>${skilledStudents.length}/${allStudents.filter(s=>s.resume).length}</strong> seekers know ${escapeHtml(sk)} (${escapeHtml(skilledStudents.map(s => s.name).join(', ') || 'None')})`;
        }

        return `<strong>${escapeHtml(sk)} — Skill Guide & Portal Insights</strong><br>
          ${info ? `• <em>What it is:</em> ${escapeHtml(info.summary)}<br>` : ''}
          • Portal Demand: Needed in <strong>${jobsNeeding.length}</strong> active job(s)${jobsNeeding.length ? ': ' + jobsNeeding.map(j => escapeHtml(j.title)).join(', ') : ''}${statusLine}<br>
          • <i class="fa-brands fa-youtube text-rose-600"></i> <strong>Free Course:</strong> <a href="${yt.url}" target="_blank" rel="noopener" class="text-rose-600 underline font-bold">${escapeHtml(yt.title)}</a> (${yt.hours}, ${yt.channel})`;
      }

      if (q.includes('roadmap') || q.includes('study plan') || q.includes('schedule') || q.includes('week') || q.includes('how long') || q.includes('where to start')) {
        if (user && user.role === 'student') {
          const gaps = getStudentLaggingSkillsAnalysis(user).slice(0, 4);
          if (!gaps.length) return `You already have all skills required across our active jobs! Focus on mock interviews and applying.`;
          return `<strong>Personalized Skill-Gap Learning Roadmap:</strong><br>${gaps.map((g, i) => `<strong>Step ${i+1} (${g.youtube.hours}): ${escapeHtml(g.skill)}</strong> — unlocks ${g.jobCount} job(s)<br>↳ <a href="${g.youtube.url}" target="_blank" rel="noopener" class="text-rose-600 underline">${escapeHtml(g.youtube.title)}</a>`).join('<br>')}<br><br><em>Tip: Update your resume right after finishing each course to boost your AI Match %.</em>`;
        }
        return `<strong>Recommended Tech Learning Path:</strong><br>1. <strong>Foundations:</strong> Git (1h) + SQL (4h)<br>2. <strong>Core Track:</strong> React + Node.js (Full-Stack) OR Python + Pandas + Power BI (Data/AI)<br>3. <strong>Cloud Multiplier:</strong> Docker (2h) + AWS (14h).`;
      }

      if (q.includes('project') || q.includes('portfolio') || q.includes('github')) {
        const skills = user?.resume?.skills || [];
        const isData = skills.some(s => ['Python', 'Pandas', 'Power BI', 'Data Analysis', 'Machine Learning'].includes(s));
        if (isData) {
          return `<strong>High-Impact Portfolio Project Ideas (Data & AI):</strong><br>1. <strong>Job Market Skill-Gap Dashboard:</strong> Clean CSV labor data with Python/Pandas, store in SQL, and visualize trends in Power BI.<br>2. <strong>Salary & Attrition Predictor:</strong> Train a scikit-learn model on hiring data and deploy a simple Flask/Streamlit UI.<br>3. <strong>Automated KPI Reporter:</strong> Python script converting raw Excel sheets into weekly summary metrics (include % time saved on your resume!).`;
        }
        return `<strong>High-Impact Portfolio Project Ideas (Software & Cloud):</strong><br>1. <strong>Full-Stack Task / Job Board:</strong> React + Tailwind CSS frontend with Node.js/Express REST API and SQL/MongoDB database.<br>2. <strong>Dockerized Microservice API:</strong> Containerize a Java Spring Boot or Node.js API with Docker and deploy on AWS with a CI/CD GitHub Action.<br>3. <strong>Real-Time Analytics Dashboard:</strong> Build responsive charts with TypeScript + React and document architecture in a clean GitHub README.`;
      }

      if (q.includes('cover letter') || q.includes('pitch') || q.includes('summary') || q.includes('bio') || q.includes('tell me about yourself')) {
        if (user && user.role === 'student') {
          const skills = user.resume && user.resume.skills.length ? user.resume.skills.join(', ') : 'Python, JavaScript, SQL, and Git';
          return `<strong>Ready-to-Use Pitch / Cover Letter:</strong><br><em>"Hello Hiring Team, I am ${escapeHtml(user.name)}, a ${escapeHtml(user.qualification || 'B.Tech')} graduate in ${escapeHtml(user.branch || 'Computer Science')} (${escapeHtml(user.gradYear || '2025')}) skilled in ${escapeHtml(skills)}. I enjoy building measurable, production-ready applications and am eager to contribute value from day one!"</em>`;
        }
        return `<strong>Formula for "Tell Me About Yourself" (Present–Past–Future):</strong><br>1. <strong>Present:</strong> Your current degree/role and top 3–4 technical skills.<br>2. <strong>Past:</strong> 1–2 projects or internships with measurable outcomes (e.g. "improved speed by 30%").<br>3. <strong>Future:</strong> Why this specific company and role excite you.`;
      }

      if (q.includes('interview') || q.includes('hr question') || q.includes('weakness') || q.includes('strength') || q.includes('why should we hire')) {
        if (user && user.role === 'company') {
          return `<strong>Structured Hiring Interview Guide:</strong><br>1. <strong>Project Deep Dive (15m):</strong> Ask the candidate to explain architecture & trade-offs of their #1 resume project.<br>2. <strong>Lagging Skill Assessment (15m):</strong> Check fundamentals & learning agility on any missing skills.<br>3. <strong>STAR Behavioral Check (10m):</strong> Ask about a tight deadline or bug they resolved independently.`;
        }
        if (q.includes('weakness')) {
          return `<strong>How to Answer "What is your biggest weakness?":</strong><br>Pick a real, non-fatal skill (e.g., public speaking or Docker deployment) and show how you are actively fixing it—e.g., <em>"I initially focused only on frontend code, so I am now completing a Docker & AWS course to understand full deployment."</em>`;
        }
        return `<strong>Complete Interview Prep Checklist:</strong><br>• <strong>Technical:</strong> Revise fundamentals of your top resume skills + 1 data-structure/SQL query daily.<br>• <strong>Projects:</strong> Prepare a 2-minute walkthrough covering problem, tech stack, your role, and measurable result.<br>• <strong>HR (STAR Method):</strong> Answer behavioral questions using <em>Situation → Task → Action → Result</em>.`;
      }

      if (q.includes('resume') || q.includes('ats') || q.includes('score') || q.includes('improve') || q.includes('90')) {
        if (user && user.role === 'student') {
          if (!user.resume) return `You haven't uploaded a resume yet! Click <strong>Upload Resume</strong> on your dashboard to get your 0–100 AI score, skill extraction, and tailored feedback.`;
          const b = user.resume.breakdown;
          const tips = [];
          if (b.contact < 15) tips.push(`Add email, phone, and GitHub/LinkedIn link (+${15 - b.contact} pts).`);
          if (b.skills < 30) tips.push(`Add more relevant technical skills (+${30 - b.skills} pts).`);
          if (b.experience < 25) tips.push(`Use action verbs ("built", "developed") + numbers like "20%" or "6 months" (+${25 - b.experience} pts).`);
          if (b.projects < 15) tips.push(`Include a "Projects" section with detailed descriptions (+${15 - b.projects} pts).`);
          if (b.education < 15) tips.push(`Mention your degree and any certifications like AWS/NPTEL (+${15 - b.education} pts).`);
          return `<strong>Your Resume Score: ${user.resume.score}/100</strong><br>• Skills Detected (${user.resume.skills.length}): ${escapeHtml(user.resume.skills.join(', '))}<br>• <strong>How to reach 90+:</strong><br>${tips.length ? tips.map(t => `• ${t}`).join('<br>') : '• You have maximized nearly every category! Tailor keywords per job.'}`;
        }
        return `<strong>ATS Resume Best Practices:</strong><br>• Include email, phone, and GitHub/LinkedIn at the top.<br>• List 6+ exact technical skills.<br>• Quantify project/internship results with numbers (e.g., "cut query time by 35%").`;
      }

      if (q.includes('highest') || q.includes('most') || q.includes('best pay') || q.includes('top pay') || q.includes('max salary') || q.includes('highest paying')) {
        const sorted = [...activeJobs].sort((a, b) => parseSalaryRange(b.salary).max - parseSalaryRange(a.salary).max);
        return `<strong>Highest Paying Jobs Right Now:</strong><br>${sorted.slice(0, 3).map((j, i) => `${i+1}. <strong>${escapeHtml(j.title)}</strong> (${escapeHtml(j.companyName)}) — <strong class="text-emerald-600">${escapeHtml(j.salary)}</strong> • ${escapeHtml(j.location)}`).join('<br>')}`;
      }
      if (q.includes('salary') && (q.includes('average') || q.includes('range') || q.includes('expect') || q.includes('negotiat'))) {
        const avgs = activeJobs.map(j => parseSalaryRange(j.salary).avg).filter(n => n > 0);
        const overallAvg = avgs.length ? (avgs.reduce((a, b) => a + b, 0) / avgs.length).toFixed(1) : 0;
        return `<strong>Portal Salary Insights:</strong><br>• Average offered package across ${activeJobs.length} roles: <strong>₹${overallAvg} LPA</strong> (ranging from ₹4.5 LPA to ₹12 LPA).<br>• <em>Negotiation Tip:</em> Anchor your ask to your AI match %, live projects, and cloud/DevOps skills.`;
      }

      if (q.includes('application') || q.includes('applied') || q.includes('shortlist') || q.includes('hired') || q.includes('rejected') || q.includes('status') || q.includes('notification') || q.includes('alert')) {
        if (user?.role === 'student') {
          const myApps = db.applications.filter(a => a.studentId === user.id);
          if (!myApps.length) return `You haven't applied to any jobs yet! Go to <strong>AI Job Matches</strong> to apply to your top-matched roles.`;
          return `<strong>Your Applications (${myApps.length}):</strong><br>${myApps.map(a => {
            const j = db.jobs.find(x => x.id === a.jobId);
            return `• <strong>${escapeHtml(j ? j.title : 'Job')}</strong> (${escapeHtml(j ? j.companyName : '')}) — Status: <strong>${escapeHtml(a.status)}</strong>`;
          }).join('<br>')}`;
        }
        const byStatus = ['Applied', 'Shortlisted', 'Hired', 'Rejected'].map(st => `${st}: <strong>${db.applications.filter(a => a.status === st).length}</strong>`).join(' | ');
        return `<strong>Application Pipeline (${db.applications.length} total):</strong><br>${byStatus}`;
      }

      if ((user?.role === 'company' || user?.role === 'admin') && (q.includes('candidate') || q.includes('applicant') || q.includes('rank') || q.includes('best') || q.includes('top') || q.includes('who') || q.includes('student'))) {
        const targetJobs = user.role === 'company' ? db.jobs.filter(j => j.companyId === user.id) : activeJobs;
        const rankedPool = allStudents.filter(s => s.resume).map(s => {
          const best = targetJobs.map(j => ({ title: j.title, ...computeJobMatch(s.resume.skills, j.skills) })).sort((a, b) => b.matchPercent - a.matchPercent)[0];
          return { name: s.name, score: s.resume.score, skills: s.resume.skills, bestMatch: best ? best.matchPercent : 0, bestJob: best ? best.title : 'N/A' };
        }).sort((a, b) => (b.bestMatch + b.score) - (a.bestMatch + a.score));
        return `<strong>Ranked Talent Pool:</strong><br>${rankedPool.map((c, i) => `${i+1}. <strong>${escapeHtml(c.name)}</strong> — ${c.bestMatch}% Match for <em>${escapeHtml(c.bestJob)}</em> (Resume: ${c.score}/100)<br>↳ Skills: ${escapeHtml(c.skills.join(', '))}`).join('<br>')}`;
      }

      if (q.includes('youtube') || q.includes('video') || q.includes('lag') || q.includes('missing') || q.includes('course') || q.includes('learn') || q.includes('scarce') || q.includes('shortage') || q.includes('demand') || q.includes('skill gap')) {
        if (user && user.role === 'student') {
          const gaps = getStudentLaggingSkillsAnalysis(user).slice(0, 4);
          if (!gaps.length) return `You have <strong>zero lagging skills</strong> across all active openings!`;
          return `<strong>Your Top Lagging Skills & Free YouTube Courses:</strong><br>${gaps.map((g, i) => `${i+1}. <strong>${escapeHtml(g.skill)}</strong> (${g.jobCount} jobs): <a href="${g.youtube.url}" target="_blank" rel="noopener" class="text-rose-600 underline font-bold"><i class="fa-brands fa-youtube mr-1"></i>${escapeHtml(g.youtube.title)}</a> (${g.youtube.hours})`).join('<br>')}`;
        }
        const allReq = Array.from(new Set(activeJobs.flatMap(j => j.skills)));
        const gap = computeMarketSkillGap(allReq);
        const scarce = gap.skillSupply.filter(s => s.coveragePercent < 50).sort((a, b) => a.coveragePercent - b.coveragePercent);
        return `<strong>Market Skill Shortage Report:</strong><br>• Avg Pool Readiness: <strong>${gap.avgReadiness}%</strong><br>• Scarce Skills (&lt;50% supply):<br>${scarce.map(s => `• <strong>${escapeHtml(s.skill)}</strong> — ${s.coveragePercent}% coverage (${s.gapSeverity})`).join('<br>') || 'None'}`;
      }

      if (q.includes('job') || q.includes('opening') || q.includes('vacanc') || q.includes('remote') || q.includes('fresher') || q.includes('hybrid') || q.includes('bengaluru') || q.includes('mumbai') || q.includes('hyderabad') || q.includes('match')) {
        let list = [...activeJobs];
        if (q.includes('remote')) list = list.filter(j => j.location.toLowerCase().includes('remote'));
        if (q.includes('hybrid')) list = list.filter(j => j.location.toLowerCase().includes('hybrid'));
        if (q.includes('fresher')) list = list.filter(j => j.experience.toLowerCase().includes('fresher') || j.experience.includes('0'));
        ['bengaluru', 'mumbai', 'hyderabad', 'pune', 'chennai'].forEach(c => { if (q.includes(c)) list = list.filter(j => j.location.toLowerCase().includes(c)); });

        if (!list.length) return `No active jobs matched that exact filter right now. Total active jobs across all locations: <strong>${activeJobs.length}</strong>.`;

        if (user && user.role === 'student' && user.resume) {
          list = list.map(j => ({ ...j, ...computeJobMatch(user.resume.skills, j.skills) })).sort((a, b) => b.matchPercent - a.matchPercent);
          return `<strong>Matching Jobs (${list.length} found):</strong><br>${list.map(j => `• <strong>${escapeHtml(j.title)}</strong> (${escapeHtml(j.companyName)}, ${escapeHtml(j.location)}, ${escapeHtml(j.salary)}) — <strong class="text-emerald-600">${j.matchPercent}% Match</strong>`).join('<br>')}`;
        }
        return `<strong>Open Positions (${list.length} found):</strong><br>${list.map(j => `• <strong>${escapeHtml(j.title)}</strong> at ${escapeHtml(j.companyName)} (${escapeHtml(j.location)}, ${escapeHtml(j.salary)}, ${escapeHtml(j.experience)})`).join('<br>')}`;
      }

      if (q.includes('unemploy') || q.includes('placement') || q.includes('rate') || q.includes('stat') || q.includes('analytics') || q.includes('how many') || q.includes('companies') || q.includes('users')) {
        const hiredIds = new Set(db.applications.filter(a => a.status === 'Hired').map(a => a.studentId));
        const placed = allStudents.filter(s => s.status === 'Placed / Hired' || hiredIds.has(s.id)).length;
        const rate = allStudents.length ? Math.round((placed / allStudents.length) * 100) : 0;
        const withRes = allStudents.filter(s => s.resume);
        const avgRes = withRes.length ? Math.round(withRes.reduce((acc, s) => acc + s.resume.score, 0) / withRes.length) : 0;
        return `<strong>Live Portal Statistics:</strong><br>• Active Jobs: <strong>${activeJobs.length}</strong> across <strong>${allCompanies.length}</strong> partner companies<br>• Registered Students: <strong>${allStudents.length}</strong> (${placed} placed, ${allStudents.length - placed} seeking)<br>• Placement Rate: <strong>${rate}%</strong> | Avg Resume Score: <strong>${avgRes}/100</strong><br>• Total Applications: <strong>${db.applications.length}</strong>`;
      }

      if (q.includes('full stack') || q.includes('fullstack') || q.includes('frontend') || q.includes('backend') || q.includes('data science') || q.includes('analyst') || q.includes('career') || q.includes('switch')) {
        return `<strong>Tech Career Track Comparison:</strong><br>
          • <strong>Frontend / UI:</strong> HTML5, CSS3, JavaScript, React, TypeScript, Tailwind CSS, Figma<br>
          • <strong>Full-Stack / Backend:</strong> JavaScript/Java, Node.js/Spring Boot, SQL/MongoDB, REST APIs, Git<br>
          • <strong>Data & AI Analyst:</strong> Python, SQL, Pandas, Excel, Power BI, Machine Learning<br>
          • <strong>Cloud & DevOps:</strong> Linux, Git, Docker, AWS, CI/CD, Python<br>
          <em>Pick the track closest to your existing skills and bridge 1–2 missing tools using our YouTube Learning tab!</em>`;
      }

      const words = q.replace(/[^a-z0-9\s]/g, ' ').split(/\s+/).filter(w => w.length > 3);
      const relevantJobs = activeJobs.filter(j => words.some(w => j.title.toLowerCase().includes(w) || j.description.toLowerCase().includes(w) || j.location.toLowerCase().includes(w) || j.skills.some(s => s.toLowerCase().includes(w))));
      if (relevantJobs.length) {
        return `Here is what I found in SkillBridge AI related to <em>"${escapeHtml(query)}"</em>:<br>${relevantJobs.slice(0, 3).map(j => `• <strong>${escapeHtml(j.title)}</strong> at ${escapeHtml(j.companyName)} (${escapeHtml(j.salary)}, ${escapeHtml(j.location)}) — Skills: ${escapeHtml(j.skills.join(', '))}`).join('<br>')}`;
      }

      if (user?.role === 'student') {
        const topJob = user.resume
          ? activeJobs.map(j => ({ ...j, ...computeJobMatch(user.resume.skills, j.skills) })).sort((a, b) => b.matchPercent - a.matchPercent)[0]
          : activeJobs[0];
        return `Based on your question <em>"${escapeHtml(query)}"</em> and your current profile (${user.resume ? `Resume Score ${user.resume.score}/100` : 'No resume uploaded yet'}):<br>• Your top open role right now is <strong>${escapeHtml(topJob.title)}</strong> at ${escapeHtml(topJob.companyName)} (${escapeHtml(topJob.salary)}${user.resume ? `, <strong>${topJob.matchPercent}% Match</strong>` : ''}).<br>• Ask me about any skill, job, resume tip, or interview question, or click <i class="fa-solid fa-gear"></i> above to connect an optional Gemini/OpenAI/Groq key.`;
      }

      return `For <em>"${escapeHtml(query)}"</em>: currently SkillBridge AI has <strong>${activeJobs.length} open jobs</strong>, <strong>${allStudents.length} job seekers</strong>, and <strong>${allCompanies.length} partner companies</strong>. Ask me about any job title, skill (Python, React, Docker, AWS, SQL), candidate name, salary range, or interview Q&A.`;
    }

    // ==================== NAVIGATION ====================

    const app = {
      navigateHome() { renderApp(); },
      logout() {
        db.currentUserId = null;
        uiState.chatHistory = [];
        uiState.aiContext = { lastJobId: null, lastCompanyId: null, lastSkill: null, lastStudentId: null, lastTopic: null };
        saveDB();
        showToast('Logged out', 'info');
        renderApp();
      },
      resetDemo() {
        if (confirm('Reset all demo accounts, resumes, notifications, and jobs?')) {
          localStorage.removeItem(DB_KEY);
          db = loadDB();
          uiState.chatHistory = [];
          uiState.aiContext = { lastJobId: null, lastCompanyId: null, lastSkill: null, lastStudentId: null, lastTopic: null };
          showToast('Demo reset!', 'info');
          renderApp();
        }
      },
      quickDemoLogin(email) {
        const user = db.users.find(u => u.email === email);
        if (!user) return;
        db.currentUserId = user.id;
        uiState.chatHistory = [];
        uiState.aiContext = { lastJobId: null, lastCompanyId: null, lastSkill: null, lastStudentId: null, lastTopic: null };
        saveDB();
        handlePostLoginActions(user);
      }
    };

    function handlePostLoginActions(user) {
      showToast(`Welcome, ${user.name}!`);
      renderApp();
      if (user.role === 'student') {
        const unreadAlerts = db.notifications.filter(n => n.userId === user.id && !n.read);
        if (unreadAlerts.length) {
          setTimeout(() => showToast(`Alert: ${unreadAlerts[0].title}`, unreadAlerts[0].type === 'rejected' ? 'warning' : 'success'), 350);
        }
        if (!user.resume) setTimeout(() => openResumeUploadModal(true), 300);
      }
    }

    function renderNavbar(user) {
      const nav = document.getElementById('nav-actions');
      if (!user) {
        nav.innerHTML = `<button onclick="app.resetDemo()" class="text-xs text-slate-600 px-3 py-1.5 rounded-lg border border-slate-200 hover:bg-slate-50"><i class="fa-solid fa-rotate-left mr-1"></i> Reset Demo</button>`;
        return;
      }
      const badge = { student: 'bg-indigo-100 text-indigo-700', company: 'bg-emerald-100 text-emerald-700', admin: 'bg-purple-100 text-purple-700' }[user.role];
      const unreadCount = db.notifications.filter(n => n.userId === user.id && !n.read).length;

      nav.innerHTML = `
        <button onclick="openNotificationsModal()" title="Notification Alerts" class="relative p-2 rounded-xl border border-slate-200 hover:bg-slate-100 text-slate-600">
          <i class="fa-solid fa-bell"></i>
          ${unreadCount ? `<span class="absolute -top-1.5 -right-1.5 px-1.5 bg-rose-600 text-white text-[10px] font-bold rounded-full animate-pulse">${unreadCount}</span>` : ''}
        </button>
        <div class="hidden md:flex items-center gap-2 bg-slate-100 px-3 py-1.5 rounded-full">
          <span class="w-2 h-2 rounded-full bg-emerald-500"></span>
          <span class="text-xs font-semibold">${escapeHtml(user.name)}</span>
          <span class="text-[10px] font-bold uppercase px-2 py-0.5 rounded-full ${badge}">${user.role}</span>
        </div>
        <button onclick="app.resetDemo()" title="Reset Demo" class="text-xs text-slate-500 p-2 rounded-lg hover:bg-slate-100"><i class="fa-solid fa-rotate-left"></i></button>
        <button onclick="app.logout()" class="text-xs font-semibold bg-slate-900 text-white px-3 py-2 rounded-lg hover:bg-slate-800">Logout</button>
      `;
    }

    function renderApp() {
      destroyCharts();
      const user = getCurrentUser();
      renderNavbar(user);
      if (!user) renderAuthPortal();
      else if (user.role === 'student') renderStudentPortal(user);
      else if (user.role === 'company') renderCompanyPortal(user);
      else renderAdminPortal(user);
      if (uiState.chatOpen) {
        updateAIModeLabel();
        renderAIChatMessages();
      }
    }

    // ==================== 1. AUTH PORTAL ====================

    function renderAuthPortal() {
      const roleConfig = {
        student: { title: 'Student / Job Seeker Login', icon: 'fa-user-graduate', demoEmail: 'student.aarav@example.com', desc: 'Upload resume after login, get AI Score & YouTube learning links.' },
        company: { title: 'Company / Employer Login', icon: 'fa-building', demoEmail: 'hr@technova.com', desc: 'Add jobs with live skill-gap analysis & manage shortlisted candidates.' },
        admin: { title: 'Admin Portal Login', icon: 'fa-shield-halved', demoEmail: 'admin@skillbridge.ai', desc: 'Monitor unemployment metrics, skill shortages & placement progress.' }
      };
      const cfg = roleConfig[uiState.authRole];

      document.getElementById('app-root').innerHTML = `
        <div class="grid lg:grid-cols-12 gap-8 items-start py-4 fade-in">
          <div class="lg:col-span-6 space-y-6 lg:sticky lg:top-24">
            <span class="inline-flex items-center gap-2 bg-indigo-50 border border-indigo-200 text-indigo-700 px-3.5 py-1.5 rounded-full text-xs font-semibold">
              <i class="fa-solid fa-sparkles"></i> AI Job Matching Portal for Unemployment
            </span>
            <h1 class="text-3xl sm:text-5xl font-extrabold text-slate-900 leading-tight">
              Bridge the Skill Gap.<br/><span class="text-indigo-600">Match Talent to Real Jobs.</span>
            </h1>
            <p class="text-slate-600 text-base max-w-xl">
              Separate portals for Students, Companies, and Admins. Evaluates resumes, recommends <strong>YouTube video courses</strong> for lagging skills, delivers instant in-app status alerts, and includes an intelligent AI Assistant.
            </p>
            <div class="grid grid-cols-3 gap-4">
              <div class="bg-white p-4 rounded-2xl border border-slate-200 shadow-sm"><p class="text-2xl font-extrabold text-indigo-600">${db.jobs.length}</p><p class="text-xs text-slate-500">Active Jobs</p></div>
              <div class="bg-white p-4 rounded-2xl border border-slate-200 shadow-sm"><p class="text-2xl font-extrabold text-emerald-600">${db.users.filter(u=>u.role==='company').length}</p><p class="text-xs text-slate-500">Companies</p></div>
              <div class="bg-white p-4 rounded-2xl border border-slate-200 shadow-sm"><p class="text-2xl font-extrabold text-blue-600">${db.users.filter(u=>u.role==='student').length}</p><p class="text-xs text-slate-500">Job Seekers</p></div>
            </div>
            <div class="bg-white border border-slate-200 rounded-2xl p-5 shadow-sm">
              <p class="text-xs font-bold uppercase text-slate-400 mb-3">1-Click Demo Login</p>
              <div class="grid sm:grid-cols-3 gap-3">
                <button onclick="app.quickDemoLogin('student.aarav@example.com')" class="p-3 rounded-xl border border-indigo-200 bg-indigo-50 hover:bg-indigo-100 text-left">
                  <p class="text-xs font-bold text-indigo-900"><i class="fa-solid fa-user-graduate mr-1"></i> Student Demo</p>
                  <p class="text-[11px] text-slate-600">Prompts Resume</p>
                </button>
                <button onclick="app.quickDemoLogin('hr@technova.com')" class="p-3 rounded-xl border border-emerald-200 bg-emerald-50 hover:bg-emerald-100 text-left">
                  <p class="text-xs font-bold text-emerald-900"><i class="fa-solid fa-building mr-1"></i> Company Demo</p>
                  <p class="text-[11px] text-slate-600">TechNova HR</p>
                </button>
                <button onclick="app.quickDemoLogin('admin@skillbridge.ai')" class="p-3 rounded-xl border border-purple-200 bg-purple-50 hover:bg-purple-100 text-left">
                  <p class="text-xs font-bold text-purple-900"><i class="fa-solid fa-shield-halved mr-1"></i> Admin Demo</p>
                  <p class="text-[11px] text-slate-600">Full Analytics</p>
                </button>
              </div>
            </div>
          </div>

          <div class="lg:col-span-6 bg-white rounded-3xl shadow-xl border border-slate-200 p-6 sm:p-8">
            <p class="text-xs font-bold uppercase text-slate-400 mb-2">Select Login Role</p>
            <div class="grid grid-cols-3 gap-2 p-1 bg-slate-100 rounded-xl mb-5">
              ${['student', 'company', 'admin'].map(r => `
                <button onclick="uiState.authRole='${r}'; if('${r}'==='admin') uiState.authMode='login'; renderAuthPortal();"
                  class="py-2 rounded-lg text-xs font-bold capitalize transition ${uiState.authRole === r ? 'bg-white text-indigo-600 shadow-sm' : 'text-slate-600'}">
                  <i class="fa-solid ${roleConfig[r].icon} mr-1"></i>${r}
                </button>
              `).join('')}
            </div>

            <h2 class="text-xl font-bold text-slate-900">${uiState.authMode === 'login' ? cfg.title : `New ${uiState.authRole === 'student' ? 'Student' : 'Company'} Registration`}</h2>
            <p class="text-xs text-slate-500 mt-1 mb-5">${cfg.desc}</p>

            <form onsubmit="handleAuthSubmit(event)" class="space-y-3.5">
              ${uiState.authMode === 'register' && uiState.authRole === 'student' ? `
                <div class="grid sm:grid-cols-2 gap-3">
                  <div><label class="block text-xs font-semibold mb-1">Full Name *</label><input id="reg-name" required placeholder="e.g. Sneha Patel" class="w-full px-3 py-2 text-sm border rounded-xl outline-none focus:ring-2 focus:ring-indigo-500" /></div>
                  <div><label class="block text-xs font-semibold mb-1">Phone Number *</label><input id="reg-phone" required placeholder="e.g. +91 98765 43210" class="w-full px-3 py-2 text-sm border rounded-xl outline-none focus:ring-2 focus:ring-indigo-500" /></div>
                </div>
                <div class="grid sm:grid-cols-2 gap-3">
                  <div><label class="block text-xs font-semibold mb-1">City / Location *</label><input id="reg-location" required placeholder="e.g. Chennai, India" class="w-full px-3 py-2 text-sm border rounded-xl outline-none focus:ring-2 focus:ring-indigo-500" /></div>
                  <div><label class="block text-xs font-semibold mb-1">Highest Qualification *</label>
                    <select id="reg-qual" class="w-full px-3 py-2 text-sm border rounded-xl bg-white"><option>B.Tech / B.E</option><option>BCA / B.Sc</option><option>MCA / M.Tech</option><option>MBA / BBA</option><option>Diploma / Other</option></select>
                  </div>
                </div>
                <div class="grid sm:grid-cols-3 gap-3">
                  <div><label class="block text-xs font-semibold mb-1">Branch / Stream *</label><input id="reg-branch" required placeholder="e.g. CSE / IT" class="w-full px-3 py-2 text-sm border rounded-xl outline-none focus:ring-2 focus:ring-indigo-500" /></div>
                  <div><label class="block text-xs font-semibold mb-1">Grad Year *</label><input id="reg-gradyear" required value="2026" class="w-full px-3 py-2 text-sm border rounded-xl outline-none focus:ring-2 focus:ring-indigo-500" /></div>
                  <div><label class="block text-xs font-semibold mb-1">Experience</label>
                    <select id="reg-exp" class="w-full px-3 py-2 text-sm border rounded-xl bg-white"><option>Fresher</option><option>0–1 Years</option><option>1–3 Years</option><option>3+ Years</option></select>
                  </div>
                </div>
                <div class="grid sm:grid-cols-2 gap-3">
                  <div><label class="block text-xs font-semibold mb-1">Current Status</label>
                    <select id="reg-status" class="w-full px-3 py-2 text-sm border rounded-xl bg-white"><option>Unemployed / Job Seeker</option><option>Fresh Graduate</option><option>Seeking Career Switch</option></select>
                  </div>
                  <div><label class="block text-xs font-semibold mb-1">LinkedIn / GitHub URL</label><input id="reg-portfolio" placeholder="https://github.com/username" class="w-full px-3 py-2 text-sm border rounded-xl outline-none focus:ring-2 focus:ring-indigo-500" /></div>
                </div>
              ` : ''}

              ${uiState.authMode === 'register' && uiState.authRole === 'company' ? `
                <div class="grid sm:grid-cols-2 gap-3">
                  <div><label class="block text-xs font-semibold mb-1">Company Name *</label><input id="reg-name" required placeholder="e.g. CloudPeak Tech" class="w-full px-3 py-2 text-sm border rounded-xl outline-none focus:ring-2 focus:ring-emerald-500" /></div>
                  <div><label class="block text-xs font-semibold mb-1">HR / Recruiter Name *</label><input id="reg-hrname" required placeholder="e.g. Karthik R." class="w-full px-3 py-2 text-sm border rounded-xl outline-none focus:ring-2 focus:ring-emerald-500" /></div>
                </div>
                <div class="grid sm:grid-cols-2 gap-3">
                  <div><label class="block text-xs font-semibold mb-1">Contact Phone *</label><input id="reg-phone" required placeholder="e.g. +91 80 1234 5678" class="w-full px-3 py-2 text-sm border rounded-xl outline-none focus:ring-2 focus:ring-emerald-500" /></div>
                  <div><label class="block text-xs font-semibold mb-1">Headquarters Location *</label><input id="reg-location" required placeholder="e.g. Bengaluru, India" class="w-full px-3 py-2 text-sm border rounded-xl outline-none focus:ring-2 focus:ring-emerald-500" /></div>
                </div>
                <div class="grid sm:grid-cols-2 gap-3">
                  <div><label class="block text-xs font-semibold mb-1">Industry Sector *</label>
                    <select id="reg-industry" class="w-full px-3 py-2 text-sm border rounded-xl bg-white"><option>IT & Software</option><option>AI & Data Science</option><option>FinTech</option><option>Healthcare / BioTech</option><option>EdTech</option><option>Manufacturing / Core</option></select>
                  </div>
                  <div><label class="block text-xs font-semibold mb-1">Company Size</label>
                    <select id="reg-size" class="w-full px-3 py-2 text-sm border rounded-xl bg-white"><option>Startup (1–50)</option><option>Mid-Size (51–500)</option><option>Enterprise (500+)</option></select>
                  </div>
                </div>
                <div><label class="block text-xs font-semibold mb-1">Company Website</label><input id="reg-website" placeholder="https://company.com" class="w-full px-3 py-2 text-sm border rounded-xl outline-none focus:ring-2 focus:ring-emerald-500" /></div>
                <div><label class="block text-xs font-semibold mb-1">Company Bio / About *</label><textarea id="reg-about" rows="2" required placeholder="Briefly describe what your company builds..." class="w-full px-3 py-2 text-sm border rounded-xl outline-none focus:ring-2 focus:ring-emerald-500"></textarea></div>
              ` : ''}

              <div class="grid ${uiState.authMode === 'register' ? 'sm:grid-cols-2' : 'grid-cols-1'} gap-3">
                <div>
                  <label class="block text-xs font-semibold mb-1">Email Address *</label>
                  <input id="auth-email" type="email" required placeholder="yourname@example.com" value="${uiState.authMode === 'login' ? cfg.demoEmail : ''}" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-xl outline-none focus:ring-2 focus:ring-indigo-500" />
                </div>
                <div>
                  <label class="block text-xs font-semibold mb-1">Password *</label>
                  <input id="auth-password" type="password" required value="${uiState.authMode === 'login' ? (uiState.authRole === 'admin' ? 'admin123' : '123456') : ''}" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-xl outline-none focus:ring-2 focus:ring-indigo-500" />
                </div>
              </div>

              <button type="submit" class="w-full py-3 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white font-bold text-sm shadow">
                ${uiState.authMode === 'login' ? `Login as ${uiState.authRole.toUpperCase()}` : 'Register & Continue'}
              </button>
            </form>

            ${uiState.authRole !== 'admin' ? `
              <p class="mt-4 pt-4 border-t border-slate-100 text-center text-xs text-slate-600">
                ${uiState.authMode === 'login'
                  ? `New here? <button onclick="uiState.authMode='register'; renderAuthPortal();" class="text-indigo-600 font-bold hover:underline">Register as ${uiState.authRole}</button>`
                  : `Have an account? <button onclick="uiState.authMode='login'; renderAuthPortal();" class="text-indigo-600 font-bold hover:underline">Login</button>`}
              </p>` : `<p class="mt-4 text-[11px] text-center text-slate-400">Admin: admin@skillbridge.ai / admin123</p>`}
          </div>
        </div>
      `;
    }

    function handleAuthSubmit(e) {
      e.preventDefault();
      const email = document.getElementById('auth-email').value.trim().toLowerCase();
      const password = document.getElementById('auth-password').value;

      if (uiState.authMode === 'login') {
        const user = db.users.find(u => u.email.toLowerCase() === email && u.password === password && u.role === uiState.authRole);
        if (!user) return showToast(`Invalid ${uiState.authRole} credentials!`, 'error');
        db.currentUserId = user.id;
        uiState.chatHistory = [];
        uiState.aiContext = { lastJobId: null, lastCompanyId: null, lastSkill: null, lastStudentId: null, lastTopic: null };
        saveDB();
        handlePostLoginActions(user);
      } else {
        if (db.users.some(u => u.email.toLowerCase() === email)) return showToast('Email already registered!', 'error');
        const base = {
          id: `${uiState.authRole.slice(0,3)}-${Date.now()}`, role: uiState.authRole,
          name: document.getElementById('reg-name').value.trim(), email, password,
          phone: document.getElementById('reg-phone').value.trim(),
          location: document.getElementById('reg-location').value.trim()
        };

        const newUser = uiState.authRole === 'student'
          ? {
              ...base,
              qualification: document.getElementById('reg-qual').value,
              branch: document.getElementById('reg-branch').value.trim(),
              gradYear: document.getElementById('reg-gradyear').value.trim(),
              experienceLevel: document.getElementById('reg-exp').value,
              status: document.getElementById('reg-status').value,
              portfolioUrl: document.getElementById('reg-portfolio').value.trim(),
              resume: null
            }
          : {
              ...base,
              hrName: document.getElementById('reg-hrname').value.trim(),
              industry: document.getElementById('reg-industry').value,
              companySize: document.getElementById('reg-size').value,
              website: document.getElementById('reg-website').value.trim(),
              about: document.getElementById('reg-about').value.trim()
            };

        db.users.push(newUser);
        db.currentUserId = newUser.id;
        uiState.authMode = 'login';
        uiState.chatHistory = [];
        uiState.aiContext = { lastJobId: null, lastCompanyId: null, lastSkill: null, lastStudentId: null, lastTopic: null };
        pushNotification(newUser.id, 'Welcome to SkillBridge AI!', `Your ${newUser.role.toUpperCase()} account is active. Application confirmations & status updates will appear here.`, 'info');
        saveDB();
        handlePostLoginActions(newUser);
      }
    }

    // ==================== 2. STUDENT PORTAL ====================

    function renderStudentPortal(user) {
      const resume = user.resume;
      const activeJobs = db.jobs.filter(j => j.status === 'Active');
      const myApps = db.applications.filter(a => a.studentId === user.id);
      const laggingAnalysis = getStudentLaggingSkillsAnalysis(user);
      const matchedJobs = activeJobs.map(job => ({
        ...job, ...(resume ? computeJobMatch(resume.skills, job.skills) : { matchPercent: 0, matchedSkills: [], missingSkills: job.skills })
      })).sort((a, b) => b.matchPercent - a.matchPercent);
      const bestMatch = matchedJobs.length ? matchedJobs[0].matchPercent : 0;
      const unreadAlerts = db.notifications.filter(n => n.userId === user.id && !n.read);

      document.getElementById('app-root').innerHTML = `
        <div class="space-y-6 fade-in">
          ${unreadAlerts.length ? `
            <div class="bg-indigo-600 text-white rounded-2xl p-4 shadow flex flex-col sm:flex-row items-center justify-between gap-3">
              <div class="flex items-center gap-3">
                <i class="fa-solid fa-bell text-xl animate-bounce"></i>
                <div>
                  <p class="font-bold text-sm">${escapeHtml(unreadAlerts[0].title)} (${unreadAlerts.length} unread alert${unreadAlerts.length>1?'s':''})</p>
                  <p class="text-xs text-indigo-100">${escapeHtml(unreadAlerts[0].message)}</p>
                </div>
              </div>
              <button onclick="openNotificationsModal()" class="bg-white text-indigo-700 text-xs font-bold px-4 py-2 rounded-xl whitespace-nowrap">View Alerts</button>
            </div>` : ''}

          ${!resume ? `
            <div class="bg-gradient-to-r from-amber-500 to-orange-500 text-white rounded-2xl p-5 shadow flex flex-col sm:flex-row items-center justify-between gap-4">
              <div>
                <h3 class="font-bold text-lg"><i class="fa-solid fa-file-arrow-up mr-2"></i>Upload Your Resume to Get Started</h3>
                <p class="text-sm text-white/90">Get your AI Resume Score (0–100), job match %, and YouTube learning videos for lagging skills.</p>
              </div>
              <button onclick="openResumeUploadModal(false)" class="bg-white text-orange-600 font-bold px-5 py-2.5 rounded-xl shadow text-sm whitespace-nowrap">Upload Resume Now</button>
            </div>` : ''}

          <div class="bg-white rounded-2xl border border-slate-200 px-5 py-3.5 shadow-sm flex flex-wrap items-center justify-between gap-3 text-xs">
            <div class="flex flex-wrap items-center gap-3 text-slate-600">
              <span class="font-bold text-slate-900 text-sm">${escapeHtml(user.name)}</span>
              <span><i class="fa-solid fa-graduation-cap text-indigo-500 mr-1"></i>${escapeHtml(user.qualification || 'Graduate')} (${escapeHtml(user.branch || 'General')}, ${escapeHtml(user.gradYear || '2025')})</span>
              <span><i class="fa-solid fa-location-dot text-rose-500 mr-1"></i>${escapeHtml(user.location || 'India')}</span>
              <span><i class="fa-solid fa-envelope text-emerald-600 mr-1"></i>${escapeHtml(user.email)}</span>
              <span class="px-2 py-0.5 rounded-full font-bold ${user.status === 'Placed / Hired' ? 'bg-emerald-100 text-emerald-700' : 'bg-amber-100 text-amber-700'}">${escapeHtml(user.status)}</span>
            </div>
          </div>

          <div class="grid md:grid-cols-4 gap-4">
            <div class="md:col-span-2 bg-white rounded-2xl border border-slate-200 p-5 shadow-sm flex items-center justify-between gap-4">
              <div>
                <span class="text-xs font-bold uppercase text-slate-400">AI Resume Score</span>
                <p class="text-sm font-bold text-slate-900 mt-1">${resume ? escapeHtml(resume.fileName) : 'No Resume Uploaded'}</p>
                <p class="text-xs text-slate-500">${resume ? `${resume.skills.length} skills extracted` : 'Upload PDF/TXT or paste text'}</p>
                <div class="mt-3 flex gap-2">
                  <button onclick="openResumeUploadModal(false)" class="text-xs font-semibold bg-indigo-600 text-white px-3 py-1.5 rounded-lg">${resume ? 'Update Resume' : 'Upload Resume'}</button>
                  ${resume ? `<button onclick="openResumeDetailsModal()" class="text-xs font-semibold bg-slate-100 text-slate-700 px-3 py-1.5 rounded-lg">Score Breakdown</button>` : ''}
                </div>
              </div>
              <div class="text-center bg-indigo-50 border border-indigo-200 rounded-2xl px-5 py-3">
                <span class="text-3xl font-extrabold text-indigo-600">${resume ? resume.score : '--'}</span>
                <span class="block text-[10px] font-bold text-slate-500">/100</span>
              </div>
            </div>

            <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm">
              <span class="text-xs font-bold uppercase text-slate-400">Best Job Match</span>
              <p class="text-3xl font-extrabold text-emerald-600 mt-2">${resume ? bestMatch + '%' : '--'}</p>
              <p class="text-xs text-slate-500 mt-1">Across ${activeJobs.length} open jobs</p>
            </div>

            <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm">
              <span class="text-xs font-bold uppercase text-slate-400">Lagging Skills</span>
              <p class="text-3xl font-extrabold text-rose-600 mt-2">${laggingAnalysis.length}</p>
              <p class="text-xs text-slate-500 mt-1">With YouTube courses</p>
            </div>
          </div>

          <div class="flex flex-wrap gap-2 border-b border-slate-200 pb-2">
            ${[
              { id: 'matches', label: 'AI Job Matches', icon: 'fa-briefcase' },
              { id: 'skillgap', label: 'Skill Gap & YouTube Courses', icon: 'fa-brands fa-youtube' },
              { id: 'applications', label: `My Applications (${myApps.length})`, icon: 'fa-paper-plane' }
            ].map(t => `
              <button onclick="uiState.studentTab='${t.id}'; renderStudentPortal(getCurrentUser());"
                class="px-4 py-2 rounded-xl text-sm font-semibold ${uiState.studentTab === t.id ? 'bg-indigo-600 text-white shadow' : 'bg-white text-slate-600 border border-slate-200'}">
                <i class="${t.icon.includes('fa-brands') ? t.icon : 'fa-solid ' + t.icon} mr-1.5"></i>${t.label}
              </button>
            `).join('')}
          </div>
          <div id="student-tab-body"></div>
        </div>
      `;

      if (uiState.studentTab === 'matches') renderStudentJobsTab(user, matchedJobs, myApps);
      else if (uiState.studentTab === 'skillgap') renderStudentSkillGapTab(user, laggingAnalysis);
      else renderStudentAppsTab(user, myApps);
    }

    function renderStudentJobsTab(user, matchedJobs, myApps) {
      window._cachedMatchedJobs = matchedJobs; window._cachedMyApps = myApps;
      const q = uiState.searchQuery.toLowerCase();
      const filtered = matchedJobs.filter(j => (j.title.toLowerCase().includes(q) || j.companyName.toLowerCase().includes(q) || j.skills.some(s => s.toLowerCase().includes(q))) && j.matchPercent >= uiState.minMatchFilter);

      document.getElementById('student-tab-body').innerHTML = `
        <div class="space-y-4">
          <div class="bg-white p-4 rounded-2xl border border-slate-200 flex flex-col sm:flex-row gap-3 justify-between">
            <input type="text" value="${escapeHtml(uiState.searchQuery)}" oninput="uiState.searchQuery=this.value; renderStudentJobsTab(getCurrentUser(), window._cachedMatchedJobs, window._cachedMyApps);"
              placeholder="Search jobs, companies, or skills..." class="w-full sm:w-96 px-4 py-2 text-sm border border-slate-300 rounded-xl outline-none focus:ring-2 focus:ring-indigo-500" />
            <select onchange="uiState.minMatchFilter=Number(this.value); renderStudentJobsTab(getCurrentUser(), window._cachedMatchedJobs, window._cachedMyApps);"
              class="px-3 py-2 text-sm border border-slate-300 rounded-xl bg-white">
              <option value="0" ${uiState.minMatchFilter===0?'selected':''}>All Jobs (0%+)</option>
              <option value="40" ${uiState.minMatchFilter===40?'selected':''}>Fair Match (40%+)</option>
              <option value="65" ${uiState.minMatchFilter===65?'selected':''}>Strong Match (65%+)</option>
            </select>
          </div>
          <div class="grid md:grid-cols-2 gap-4">
            ${filtered.map(job => {
              const applied = myApps.find(a => a.jobId === job.id);
              const badge = job.matchPercent >= 70 ? 'bg-emerald-100 text-emerald-700' : job.matchPercent >= 40 ? 'bg-amber-100 text-amber-700' : 'bg-rose-100 text-rose-700';
              const comp = db.users.find(u => u.id === job.companyId);
              return `
                <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm flex flex-col justify-between gap-4">
                  <div>
                    <div class="flex justify-between gap-3">
                      <div>
                        <span class="text-xs font-bold text-indigo-600 uppercase">${escapeHtml(job.companyName)} ${comp && comp.industry ? '• ' + escapeHtml(comp.industry) : ''}</span>
                        <h3 class="text-lg font-bold text-slate-900">${escapeHtml(job.title)}</h3>
                        <p class="text-xs text-slate-500 mt-1">${escapeHtml(job.location)} • ${escapeHtml(job.salary)} • ${escapeHtml(job.experience)}</p>
                      </div>
                      <div class="px-3 py-1.5 rounded-xl text-center shrink-0 ${badge}">
                        <span class="text-lg font-extrabold block leading-none">${user.resume ? job.matchPercent + '%' : 'N/A'}</span>
                        <span class="text-[10px] font-bold uppercase">Match</span>
                      </div>
                    </div>
                    <p class="text-xs text-slate-600 mt-3">${escapeHtml(job.description)}</p>
                    <div class="mt-3 flex flex-wrap gap-1.5">
                      ${job.matchedSkills.map(s => `<span class="px-2 py-0.5 bg-emerald-50 text-emerald-700 border border-emerald-200 rounded text-[11px] font-medium"><i class="fa-solid fa-check mr-1"></i>${escapeHtml(s)}</span>`).join('')}
                      ${job.missingSkills.map(s => `<span class="px-2 py-0.5 bg-rose-50 text-rose-700 border border-rose-200 rounded text-[11px] font-medium"><i class="fa-solid fa-xmark mr-1"></i>${escapeHtml(s)}</span>`).join('')}
                    </div>
                  </div>
                  <div class="pt-3 border-t border-slate-100 flex justify-between items-center">
                    <button onclick="openJobSkillGapModal('${job.id}')" class="text-xs font-semibold text-rose-600 bg-rose-50 border border-rose-200 px-3 py-2 rounded-lg">
                      <i class="fa-brands fa-youtube mr-1"></i>Skill Gap & YouTube
                    </button>
                    ${applied ? `<span class="text-xs font-bold px-3 py-1.5 rounded-xl bg-slate-100 text-slate-700">${applied.status}</span>`
                      : `<button onclick="applyForJob('${job.id}')" class="text-xs font-bold px-4 py-2 rounded-xl bg-slate-900 hover:bg-indigo-600 text-white">Apply Now</button>`}
                  </div>
                </div>
              `;
            }).join('')}
          </div>
        </div>
      `;
    }

    function renderStudentSkillGapTab(user, laggingAnalysis) {
      const mySkills = user.resume ? user.resume.skills : [];
      document.getElementById('student-tab-body').innerHTML = `
        <div class="grid lg:grid-cols-12 gap-6">
          <div class="lg:col-span-5 space-y-4">
            <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm">
              <h3 class="font-bold text-slate-900 mb-2">Your Resume Skills (${mySkills.length})</h3>
              <div class="flex flex-wrap gap-1.5">
                ${mySkills.length ? mySkills.map(s => `<span class="px-2.5 py-1 bg-indigo-50 text-indigo-700 border border-indigo-200 rounded-lg text-xs font-semibold">${escapeHtml(s)}</span>`).join('') : '<p class="text-xs text-amber-600">Upload resume first.</p>'}
              </div>
            </div>
            <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm">
              <h3 class="font-bold text-slate-900 mb-2">Top Lagging Skills in Demand</h3>
              <div class="h-60"><canvas id="student-gap-chart"></canvas></div>
            </div>
          </div>
          <div class="lg:col-span-7 bg-white rounded-2xl border border-slate-200 p-5 shadow-sm space-y-3">
            <div class="flex items-center justify-between">
              <h3 class="font-bold text-slate-900 text-lg">Recommended YouTube Video Courses (${laggingAnalysis.length})</h3>
              <span class="text-xs font-bold text-rose-600"><i class="fa-brands fa-youtube mr-1"></i>Free Video Paths</span>
            </div>
            ${laggingAnalysis.length ? laggingAnalysis.map((item, idx) => `
              <div class="p-4 rounded-xl border border-slate-200 bg-slate-50/70 hover:border-rose-300 transition">
                <div class="flex justify-between items-start gap-2">
                  <div>
                    <span class="font-bold text-slate-900">#${idx+1} ${escapeHtml(item.skill)}</span>
                    <p class="text-[11px] text-slate-500">Needed in <strong>${item.jobCount}</strong> open job(s) • +${item.boostPercent}% job coverage</p>
                  </div>
                  <span class="text-[11px] font-semibold px-2 py-0.5 rounded bg-white border border-slate-200">${item.youtube.hours} • ${item.youtube.level}</span>
                </div>
                <p class="text-xs text-slate-600 mt-1.5">${escapeHtml(item.youtube.reason)}</p>
                <div class="mt-3 pt-2.5 border-t border-slate-200/70 flex flex-wrap justify-between items-center gap-2 text-xs">
                  <span class="font-medium text-slate-800"><i class="fa-brands fa-youtube text-rose-600 mr-1.5"></i><strong>${escapeHtml(item.youtube.title)}</strong> (${escapeHtml(item.youtube.channel)})</span>
                  <a href="${item.youtube.url}" target="_blank" rel="noopener" class="px-3 py-1.5 rounded-lg bg-rose-600 hover:bg-rose-700 text-white font-bold text-[11px] whitespace-nowrap">
                    <i class="fa-solid fa-play mr-1"></i> Watch on YouTube
                  </a>
                </div>
              </div>
            `).join('') : '<p class="p-6 bg-emerald-50 text-emerald-700 rounded-xl font-semibold">No skill gaps detected!</p>'}
          </div>
        </div>
      `;
      const ctx = document.getElementById('student-gap-chart');
      if (ctx) {
        const top = laggingAnalysis.slice(0, 6);
        uiState.charts.sg = new Chart(ctx, {
          type: 'bar',
          data: { labels: top.map(i => i.skill), datasets: [{ label: 'Jobs Requiring Skill', data: top.map(i => i.jobCount), backgroundColor: '#f59e0b', borderRadius: 6 }] },
          options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { display: false } }, scales: { y: { beginAtZero: true, ticks: { stepSize: 1 } } } }
        });
      }
    }

    function renderStudentAppsTab(user, myApps) {
      const colors = { Applied: 'bg-blue-100 text-blue-700', Shortlisted: 'bg-indigo-100 text-indigo-700', Hired: 'bg-emerald-100 text-emerald-700', Rejected: 'bg-rose-100 text-rose-700' };
      document.getElementById('student-tab-body').innerHTML = `
        <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-x-auto">
          ${myApps.length ? `
            <table class="w-full text-left text-sm">
              <thead class="bg-slate-50 text-xs uppercase text-slate-500 border-b">
                <tr><th class="px-5 py-3">Job</th><th class="px-5 py-3">Company</th><th class="px-5 py-3">Match</th><th class="px-5 py-3">Status</th></tr>
              </thead>
              <tbody class="divide-y">
                ${myApps.map(a => {
                  const j = db.jobs.find(x => x.id === a.jobId); if (!j) return '';
                  const m = user.resume ? computeJobMatch(user.resume.skills, j.skills).matchPercent : 0;
                  return `<tr><td class="px-5 py-3 font-bold">${escapeHtml(j.title)}</td><td class="px-5 py-3">${escapeHtml(j.companyName)}</td><td class="px-5 py-3 font-bold text-indigo-600">${m}%</td><td class="px-5 py-3"><span class="px-2.5 py-1 rounded-full text-xs font-bold ${colors[a.status]||'bg-slate-100'}">${a.status}</span></td></tr>`;
                }).join('')}
              </tbody>
            </table>` : `<p class="p-8 text-center text-slate-500">No applications submitted yet.</p>`}
        </div>
      `;
    }

    function applyForJob(jobId) {
      const user = getCurrentUser();
      if (!user.resume) { showToast('Upload your resume first!', 'warning'); return openResumeUploadModal(false); }
      if (db.applications.some(a => a.jobId === jobId && a.studentId === user.id)) return showToast('Already applied!', 'info');

      const job = db.jobs.find(j => j.id === jobId);
      const company = db.users.find(u => u.id === job.companyId);
      const match = computeJobMatch(user.resume.skills, job.skills);

      db.applications.push({ id: 'app-' + Date.now(), jobId, studentId: user.id, appliedAt: new Date().toISOString(), status: 'Applied' });
      pushNotification(user.id, 'Application Confirmed', `You applied for ${job.title} at ${job.companyName} (${match.matchPercent}% AI Match).`, 'applied');
      if (company) {
        pushNotification(company.id, 'New Job Applicant', `${user.name} applied for ${job.title} (${match.matchPercent}% Match, Resume ${user.resume.score}/100).`, 'info');
      }
      saveDB();
      renderStudentPortal(user);
      showToast(`Applied to ${job.title} (${match.matchPercent}% Match)!`, 'success');
    }

    function openResumeUploadModal(isPrompt = false) {
      const user = getCurrentUser();
      window._pendingResumeFileName = null;
      window._sampleResumeText = `${user.name} | ${user.email} | ${user.phone || '+91 9811223344'} | ${user.portfolioUrl || 'github.com/profile'}\nSkills: Python, HTML5, CSS3, JavaScript, SQL, Git\nProjects: Built student attendance web app using Python & SQL improving tracking by 40%.\nExperience: 3-month web internship.\nEducation: ${user.qualification || 'B.Tech'} ${user.branch || 'CSE'} ${user.gradYear || '2025'}.`;
      openModal(`
        <div class="space-y-4">
          <div class="flex justify-between items-start">
            <div>
              <span class="text-xs font-bold uppercase text-indigo-600">${isPrompt ? 'Post-Login Step' : 'AI Resume Analyzer'}</span>
              <h3 class="text-xl font-bold">Upload or Paste Your Resume</h3>
              <p class="text-xs text-slate-500">Upload a PDF or TXT resume for instant AI scoring (0–100) and YouTube course matching.</p>
            </div>
            <button onclick="closeModal()" class="text-slate-400 hover:text-slate-700"><i class="fa-solid fa-xmark text-lg"></i></button>
          </div>

          <div id="resume-dropzone"
            onclick="document.getElementById('resume-file-input').click()"
            ondragover="event.preventDefault(); this.classList.add('border-indigo-500','bg-indigo-100/60');"
            ondragleave="this.classList.remove('border-indigo-500','bg-indigo-100/60');"
            ondrop="handleResumeDrop(event)"
            class="border-2 border-dashed border-indigo-300 bg-indigo-50/40 hover:bg-indigo-50 rounded-2xl p-5 text-center cursor-pointer transition">
            <i class="fa-solid fa-file-pdf text-3xl text-indigo-600 mb-2"></i>
            <p class="text-xs font-bold text-slate-800">Click here or Drag & Drop your PDF / TXT Resume</p>
            <p class="text-[11px] text-slate-500 mt-0.5 mb-2.5">Automatically extracts text & calculates your AI Score immediately</p>
            <input id="resume-file-input" type="file" accept=".pdf,application/pdf,.txt,.md,text/plain"
              onclick="event.stopPropagation()" onchange="handleResumeFileChange(event)"
              class="text-xs file:mr-3 file:py-1.5 file:px-3 file:rounded-lg file:border-0 file:text-xs file:font-bold file:bg-indigo-600 file:text-white hover:file:bg-indigo-700 cursor-pointer" />
            <p id="resume-upload-status" class="hidden mt-3 text-xs font-semibold"></p>
          </div>

          <div>
            <div class="flex justify-between mb-1">
              <label class="text-xs font-bold">Extracted / Pasted Resume Text</label>
              <button type="button" onclick="window._pendingResumeFileName=null; document.getElementById('resume-text-area').value = window._sampleResumeText" class="text-xs font-bold text-indigo-600 hover:underline">Fill Sample Resume</button>
            </div>
            <textarea id="resume-text-area" rows="6" placeholder="Paste resume text here or upload a PDF above..." class="w-full p-3 text-xs border border-slate-300 rounded-xl outline-none focus:ring-2 focus:ring-indigo-500">${user.resume ? escapeHtml(user.resume.text) : ''}</textarea>
          </div>
          <div class="flex justify-end gap-2">
            <button onclick="closeModal()" class="px-4 py-2 text-xs font-semibold text-slate-600">Cancel</button>
            <button onclick="submitResumeAnalysis()" class="px-5 py-2.5 rounded-xl text-xs font-bold bg-indigo-600 hover:bg-indigo-700 text-white">Analyze & Score Resume</button>
          </div>
        </div>
      `);
    }

    function setResumeStatus(msg, tone = 'info') {
      const el = document.getElementById('resume-upload-status');
      if (!el) return;
      const colors = { info: 'text-indigo-700', success: 'text-emerald-700', error: 'text-rose-600', warning: 'text-amber-700' };
      el.className = `mt-3 text-xs font-semibold ${colors[tone] || colors.info}`;
      el.innerHTML = msg;
      el.classList.remove('hidden');
    }

    function handleResumeDrop(e) {
      e.preventDefault();
      e.currentTarget.classList.remove('border-indigo-500', 'bg-indigo-100/60');
      const file = e.dataTransfer?.files?.[0];
      if (file) processResumeFile(file);
    }

    async function handleResumeFileChange(e) {
      const file = e.target.files?.[0];
      if (!file) return;
      await processResumeFile(file);
      e.target.value = '';
    }

    async function processResumeFile(file) {
      const ta = document.getElementById('resume-text-area');
      window._pendingResumeFileName = file.name;
      const isPdf = file.name.toLowerCase().endsWith('.pdf') || file.type === 'application/pdf';

      try {
        setResumeStatus(`<i class="fa-solid fa-spinner fa-spin mr-1.5"></i>Reading ${escapeHtml(file.name)}...`, 'info');
        let extracted = isPdf ? await extractTextFromPdfFile(file) : await file.text();
        extracted = (extracted || '').trim();

        if (extracted.length < 25) {
          ta.value = extracted;
          setResumeStatus(
            isPdf
              ? '<i class="fa-solid fa-triangle-exclamation mr-1"></i>No selectable text found (this PDF may be a scanned image). Please paste your resume text below or upload a text-based PDF.'
              : '<i class="fa-solid fa-triangle-exclamation mr-1"></i>File appears empty. Please paste your resume text below.',
            'warning'
          );
          showToast('Could not find selectable text in PDF. Paste text below.', 'warning');
          return;
        }

        ta.value = extracted;
        setResumeStatus(`<i class="fa-solid fa-circle-check mr-1"></i>Extracted ${extracted.length} characters from ${escapeHtml(file.name)} — scoring now...`, 'success');
        submitResumeAnalysis();
      } catch (err) {
        console.error(err);
        setResumeStatus('<i class="fa-solid fa-circle-exclamation mr-1"></i>Failed to read this file. Please paste your resume text below.', 'error');
        showToast('Could not read file; paste text below.', 'error');
      }
    }

    function submitResumeAnalysis() {
      const ta = document.getElementById('resume-text-area');
      const text = ta ? ta.value.trim() : '';
      if (text.length < 25) {
        setResumeStatus('<i class="fa-solid fa-circle-exclamation mr-1"></i>Please upload a valid resume or enter at least 25 characters of resume text.', 'error');
        return showToast('Enter valid resume text (at least 25 characters).', 'error');
      }
      const user = getCurrentUser();
      user.resume = analyzeResumeText(text, window._pendingResumeFileName || `${user.name.replace(/\s+/g, '_')}_Resume.txt`);
      window._pendingResumeFileName = null;
      saveDB();
      closeModal();
      showToast(`Resume Scored: ${user.resume.score}/100 (${user.resume.skills.length} skills found)!`);
      renderStudentPortal(user);
      setTimeout(() => openResumeDetailsModal(), 180);
    }

    function openResumeDetailsModal() {
      const r = getCurrentUser().resume; if (!r) return;
      const rows = [
        ['Contact & Links', r.breakdown.contact, 15], ['Technical Skills', r.breakdown.skills, 30],
        ['Experience & Impact', r.breakdown.experience, 25], ['Projects', r.breakdown.projects, 15], ['Education', r.breakdown.education, 15]
      ];
      openModal(`
        <div class="space-y-4">
          <div class="flex justify-between items-start">
            <div>
              <span class="text-xs font-bold uppercase text-indigo-600">${escapeHtml(r.fileName)}</span>
              <h3 class="text-xl font-bold">AI Resume Score: ${r.score}/100</h3>
            </div>
            <button onclick="closeModal()" class="text-slate-400 hover:text-slate-700"><i class="fa-solid fa-xmark text-lg"></i></button>
          </div>
          <div class="space-y-2 bg-slate-50 p-4 rounded-xl border">
            ${rows.map(([l, v, m]) => `<div><div class="flex justify-between text-xs font-semibold"><span>${l}</span><span>${v}/${m}</span></div><div class="h-2 bg-slate-200 rounded-full"><div class="h-full bg-indigo-600 rounded-full" style="width:${Math.round(v/m*100)}%"></div></div></div>`).join('')}
          </div>
          <div>
            <p class="text-xs font-bold uppercase text-slate-400 mb-1.5">Extracted Skills (${r.skills.length})</p>
            <div class="flex flex-wrap gap-1.5">
              ${r.skills.length ? r.skills.map(s => `<span class="px-2 py-0.5 bg-indigo-50 text-indigo-700 border border-indigo-200 rounded text-xs font-semibold">${escapeHtml(s)}</span>`).join('') : '<span class="text-xs text-slate-500">No standard tech skills detected yet.</span>'}
            </div>
          </div>
          <div><p class="text-xs font-bold uppercase text-slate-400 mb-1">Feedback</p><ul class="text-xs space-y-1">${r.feedback.map(f => `<li>• ${escapeHtml(f)}</li>`).join('')}</ul></div>
          <div class="flex justify-end gap-2">
            <button onclick="closeModal()" class="px-3 py-2 text-xs font-semibold text-slate-600">Done</button>
            <button onclick="closeModal(); uiState.studentTab='skillgap'; renderStudentPortal(getCurrentUser());" class="px-4 py-2 rounded-xl text-xs font-bold bg-rose-600 text-white"><i class="fa-brands fa-youtube mr-1"></i>Watch YouTube Courses for Lagging Skills</button>
          </div>
        </div>
      `);
    }

    function openJobSkillGapModal(jobId) {
      const user = getCurrentUser(), job = db.jobs.find(j => j.id === jobId); if (!job) return;
      const { matchPercent, matchedSkills, missingSkills } = computeJobMatch(user.resume ? user.resume.skills : [], job.skills);
      openModal(`
        <div class="space-y-4">
          <div class="flex justify-between"><h3 class="text-lg font-bold">${escapeHtml(job.title)} — Skill Gap (${matchPercent}% Match)</h3><button onclick="closeModal()"><i class="fa-solid fa-xmark"></i></button></div>
          <p class="text-xs text-slate-600">Matched: <strong>${matchedSkills.join(', ') || 'None'}</strong></p>
          ${missingSkills.length ? `
            <p class="text-xs font-bold uppercase text-slate-400">YouTube Video Tutorials for Lagging Skills</p>
            <div class="space-y-2">${missingSkills.map(sk => {
              const yt = getSkillYouTubeResource(sk);
              return `
                <div class="p-3 rounded-xl border bg-slate-50 flex flex-col sm:flex-row sm:items-center justify-between gap-2 text-xs">
                  <div>
                    <p class="font-bold text-slate-900">${escapeHtml(sk)} <span class="text-slate-500 font-normal">(${yt.hours} • ${yt.channel})</span></p>
                    <p class="text-slate-600">${escapeHtml(yt.title)}</p>
                  </div>
                  <a href="${yt.url}" target="_blank" rel="noopener" class="px-3 py-1.5 rounded-lg bg-rose-600 text-white font-bold whitespace-nowrap text-center">
                    <i class="fa-brands fa-youtube mr-1"></i>Watch Video
                  </a>
                </div>`;
            }).join('')}</div>` : '<p class="text-sm text-emerald-600 font-bold">You meet all required skills!</p>'}
          <div class="flex justify-end gap-2"><button onclick="closeModal()" class="px-3 py-2 text-xs">Close</button><button onclick="closeModal(); applyForJob('${job.id}');" class="px-4 py-2 rounded-xl text-xs font-bold bg-slate-900 text-white">Apply Now</button></div>
        </div>
      `);
    }

    // ==================== 3. COMPANY PORTAL ====================

    function renderCompanyPortal(user) {
      const myJobs = db.jobs.filter(j => j.companyId === user.id);
      const myApps = db.applications.filter(a => myJobs.some(j => j.id === a.jobId));
      document.getElementById('app-root').innerHTML = `
        <div class="space-y-6 fade-in">
          <div class="bg-white rounded-2xl border px-5 py-3.5 shadow-sm flex flex-wrap justify-between items-center gap-3 text-xs">
            <div class="flex flex-wrap items-center gap-3 text-slate-600">
              <span class="font-bold text-slate-900 text-sm">${escapeHtml(user.name)}</span>
              <span><i class="fa-solid fa-industry text-emerald-600 mr-1"></i>${escapeHtml(user.industry || 'Technology')}</span>
              <span><i class="fa-solid fa-users text-indigo-500 mr-1"></i>${escapeHtml(user.companySize || 'Mid-Size')}</span>
              <span><i class="fa-solid fa-user-tie text-slate-500 mr-1"></i>HR: ${escapeHtml(user.hrName || 'Recruiter')}</span>
              <span><i class="fa-solid fa-envelope text-emerald-600 mr-1"></i>${escapeHtml(user.email)}</span>
            </div>
          </div>

          <div class="grid sm:grid-cols-3 gap-4">
            <div class="bg-white p-5 rounded-2xl border shadow-sm"><span class="text-xs font-bold uppercase text-slate-400">Company Jobs</span><p class="text-3xl font-extrabold text-emerald-600 mt-1">${myJobs.length}</p></div>
            <div class="bg-white p-5 rounded-2xl border shadow-sm"><span class="text-xs font-bold uppercase text-slate-400">Applicants</span><p class="text-3xl font-extrabold text-indigo-600 mt-1">${myApps.length}</p></div>
            <div class="bg-white p-5 rounded-2xl border shadow-sm"><span class="text-xs font-bold uppercase text-slate-400">Shortlisted / Hired</span><p class="text-3xl font-extrabold text-blue-600 mt-1">${myApps.filter(a=>a.status==='Shortlisted'||a.status==='Hired').length}</p></div>
          </div>
          <div class="flex flex-wrap gap-2 border-b pb-2">
            ${[
              { id: 'jobs', label: 'Jobs & Skill Gap Reports' },
              { id: 'addjob', label: '+ Add Job (with Skill Gap Analysis)' },
              { id: 'applicants', label: `Applicants (${myApps.length})` }
            ].map(t => `<button onclick="uiState.companyTab='${t.id}'; renderCompanyPortal(getCurrentUser());" class="px-4 py-2 rounded-xl text-sm font-semibold ${uiState.companyTab===t.id?'bg-emerald-600 text-white':'bg-white border text-slate-600'}">${t.label}</button>`).join('')}
          </div>
          <div id="company-tab-body"></div>
        </div>
      `;
      if (uiState.companyTab === 'jobs') renderCompanyJobsTab(myJobs);
      else if (uiState.companyTab === 'addjob') renderAddJobWithSkillGap('company-tab-body', user);
      else renderCompanyApplicantsTab(myJobs, myApps);
    }

    function renderCompanyJobsTab(myJobs) {
      document.getElementById('company-tab-body').innerHTML = `
        <div class="grid md:grid-cols-2 gap-4">
          ${myJobs.map(job => {
            const gap = computeMarketSkillGap(job.skills);
            return `
              <div class="bg-white rounded-2xl border p-5 shadow-sm space-y-3">
                <div class="flex justify-between">
                  <div><h3 class="font-bold text-lg">${escapeHtml(job.title)}</h3><p class="text-xs text-slate-500">${escapeHtml(job.location)} • ${escapeHtml(job.salary)}</p></div>
                  <button onclick="deleteJob('${job.id}')" class="text-rose-500 text-xs"><i class="fa-solid fa-trash"></i></button>
                </div>
                <div class="bg-slate-50 border rounded-xl p-3 space-y-1.5">
                  <div class="flex justify-between text-xs font-bold"><span>Talent Pool Skill Gap Analysis</span><span class="text-indigo-600">${gap.avgReadiness}% Avg Readiness</span></div>
                  ${gap.skillSupply.map(ss => `
                    <div class="flex items-center gap-2 text-[11px]">
                      <span class="w-24 truncate font-semibold">${escapeHtml(ss.skill)}</span>
                      <div class="flex-1 h-2 bg-slate-200 rounded-full"><div class="h-full rounded-full ${ss.coveragePercent<35?'bg-rose-500':ss.coveragePercent<65?'bg-amber-500':'bg-emerald-500'}" style="width:${ss.coveragePercent}%"></div></div>
                      <span class="w-24 text-right">${ss.coveragePercent}% (${ss.gapSeverity})</span>
                    </div>
                  `).join('')}
                </div>
              </div>
            `;
          }).join('')}
        </div>
      `;
    }

    function renderAddJobWithSkillGap(containerId, actorUser) {
      const quick = ['Python', 'JavaScript', 'React', 'Node.js', 'SQL', 'Java', 'Spring Boot', 'AWS', 'Docker', 'Machine Learning', 'Power BI', 'Git'];
      const companies = db.users.filter(u => u.role === 'company');
      document.getElementById(containerId).innerHTML = `
        <div class="grid lg:grid-cols-12 gap-6">
          <div class="lg:col-span-7 bg-white rounded-2xl border p-6 shadow-sm">
            <h3 class="text-lg font-bold mb-4">Add New Job Opening</h3>
            <form onsubmit="handleAddJobSubmit(event)" class="space-y-4">
              ${actorUser.role === 'admin'
                ? `<select id="job-company-id" class="w-full px-3.5 py-2.5 text-sm border rounded-xl bg-white">${companies.map(c => `<option value="${c.id}">${escapeHtml(c.name)}</option>`).join('')}</select>`
                : `<input type="hidden" id="job-company-id" value="${actorUser.id}" />`}
              <div class="grid sm:grid-cols-2 gap-3">
                <input id="job-title" required placeholder="Job Title (e.g. Python Cloud Dev)" class="px-3.5 py-2.5 text-sm border rounded-xl" />
                <input id="job-location" required placeholder="Location (e.g. Bengaluru)" class="px-3.5 py-2.5 text-sm border rounded-xl" />
              </div>
              <div class="grid sm:grid-cols-2 gap-3">
                <input id="job-salary" required placeholder="Salary (e.g. ₹6 – 8 LPA)" class="px-3.5 py-2.5 text-sm border rounded-xl" />
                <select id="job-exp" class="px-3.5 py-2.5 text-sm border rounded-xl bg-white"><option>Fresher (0–1 Years)</option><option>0–2 Years</option><option>1–3 Years</option></select>
              </div>
              <div>
                <label class="block text-xs font-bold mb-1">Required Skills (triggers live Skill Gap Analysis)</label>
                <input id="job-skills-input" required value="Python, SQL, Docker, AWS" oninput="updateLiveJobSkillGapPreview()" class="w-full px-3.5 py-2.5 text-sm border rounded-xl" />
                <div class="flex flex-wrap gap-1.5 mt-2">${quick.map(s => `<button type="button" onclick="toggleQuickJobSkill('${s}')" class="px-2 py-1 text-[11px] font-semibold bg-slate-100 rounded border">+ ${s}</button>`).join('')}</div>
              </div>
              <textarea id="job-desc" rows="3" required placeholder="Job Description..." class="w-full px-3.5 py-2.5 text-sm border rounded-xl"></textarea>
              <button type="submit" class="w-full py-3 rounded-xl bg-emerald-600 text-white font-bold text-sm">Publish Job with Skill Gap Analysis</button>
            </form>
          </div>
          <div class="lg:col-span-5"><div id="live-job-gap-panel" class="bg-white rounded-2xl border border-indigo-200 p-6 shadow-sm"></div></div>
        </div>
      `;
      updateLiveJobSkillGapPreview();
    }

    function toggleQuickJobSkill(skill) {
      const inp = document.getElementById('job-skills-input');
      const cur = inp.value.split(',').map(s => s.trim()).filter(Boolean);
      if (!cur.some(c => c.toLowerCase() === skill.toLowerCase())) { cur.push(skill); inp.value = cur.join(', '); updateLiveJobSkillGapPreview(); }
    }

    function updateLiveJobSkillGapPreview() {
      const panel = document.getElementById('live-job-gap-panel'), inp = document.getElementById('job-skills-input');
      if (!panel || !inp) return;
      const gap = computeMarketSkillGap(inp.value.split(',').map(s => s.trim()).filter(Boolean));
      panel.innerHTML = `
        <h4 class="font-bold text-slate-900 mb-1"><i class="fa-solid fa-magnifying-glass-chart text-indigo-600 mr-1.5"></i>Live AI Skill Gap Analysis</h4>
        <p class="text-xs text-slate-500 mb-4">Against ${gap.totalCandidates} active job seeker resumes</p>
        <div class="grid grid-cols-3 gap-2 text-center mb-4">
          <div class="p-2.5 rounded-xl bg-indigo-50"><p class="text-xl font-extrabold text-indigo-600">${gap.avgReadiness}%</p><p class="text-[10px] font-bold">Avg Match</p></div>
          <div class="p-2.5 rounded-xl bg-emerald-50"><p class="text-xl font-extrabold text-emerald-600">${gap.readyCount}</p><p class="text-[10px] font-bold">Ready 70%+</p></div>
          <div class="p-2.5 rounded-xl bg-amber-50"><p class="text-xl font-extrabold text-amber-600">${gap.nearReadyCount}</p><p class="text-[10px] font-bold">Near Ready</p></div>
        </div>
        <div class="space-y-2">
          ${gap.skillSupply.map(ss => `
            <div>
              <div class="flex justify-between text-xs font-semibold"><span>${escapeHtml(ss.skill)}</span><span class="${ss.coveragePercent<35?'text-rose-600':'text-slate-600'}">${ss.coveragePercent}% (${ss.gapSeverity})</span></div>
              <div class="h-2 bg-slate-100 rounded-full"><div class="h-full rounded-full ${ss.coveragePercent<35?'bg-rose-500':ss.coveragePercent<65?'bg-amber-500':'bg-emerald-500'}" style="width:${ss.coveragePercent}%"></div></div>
            </div>
          `).join('')}
        </div>
      `;
    }

    function handleAddJobSubmit(e) {
      e.preventDefault();
      const user = getCurrentUser();
      const company = db.users.find(u => u.id === document.getElementById('job-company-id').value) || user;
      const skills = document.getElementById('job-skills-input').value.split(',').map(s => s.trim()).filter(Boolean);
      db.jobs.unshift({
        id: 'job-' + Date.now(), companyId: company.id, companyName: company.name,
        title: document.getElementById('job-title').value.trim(),
        location: document.getElementById('job-location').value.trim(),
        salary: document.getElementById('job-salary').value.trim(),
        experience: document.getElementById('job-exp').value,
        skills, description: document.getElementById('job-desc').value.trim(),
        createdAt: new Date().toISOString(), status: 'Active'
      });
      saveDB(); showToast('Job published with Skill Gap Report!');
      if (user.role === 'company') { uiState.companyTab = 'jobs'; renderCompanyPortal(user); }
      else { uiState.adminTab = 'jobs'; renderAdminPortal(user); }
    }

    function deleteJob(jobId) {
      if (!confirm('Remove this job?')) return;
      db.jobs = db.jobs.filter(j => j.id !== jobId);
      db.applications = db.applications.filter(a => a.jobId !== jobId);
      saveDB(); renderApp();
    }

    function renderCompanyApplicantsTab(myJobs, myApps) {
      document.getElementById('company-tab-body').innerHTML = `
        <div class="bg-white rounded-2xl border shadow-sm overflow-x-auto">
          ${myApps.length ? `
            <table class="w-full text-left text-sm">
              <thead class="bg-slate-50 text-xs uppercase text-slate-500 border-b">
                <tr><th class="px-5 py-3">Candidate Details</th><th class="px-5 py-3">Role</th><th class="px-5 py-3">Resume Score</th><th class="px-5 py-3">Match</th><th class="px-5 py-3">Status (In-App Alert)</th></tr>
              </thead>
              <tbody class="divide-y">
                ${myApps.map(a => {
                  const stu = db.users.find(u => u.id === a.studentId), job = myJobs.find(j => j.id === a.jobId);
                  if (!stu || !job) return '';
                  const { matchPercent, missingSkills } = computeJobMatch(stu.resume ? stu.resume.skills : [], job.skills);
                  return `
                    <tr>
                      <td class="px-5 py-3">
                        <p class="font-bold">${escapeHtml(stu.name)}</p>
                        <p class="text-[11px] text-slate-500">${escapeHtml(stu.email)} • ${escapeHtml(stu.phone || '')}</p>
                        <p class="text-[11px] text-slate-500">${escapeHtml(stu.qualification || '')} ${escapeHtml(stu.branch || '')}</p>
                        ${stu.resume ? `<button onclick="openCandidateResumeModal('${stu.id}')" class="text-xs text-indigo-600 hover:underline mt-0.5">View Resume</button>` : ''}
                      </td>
                      <td class="px-5 py-3">${escapeHtml(job.title)}</td>
                      <td class="px-5 py-3 font-bold">${stu.resume ? stu.resume.score : 0}/100</td>
                      <td class="px-5 py-3"><span class="font-bold text-indigo-600">${matchPercent}%</span><p class="text-[11px] text-rose-600">${missingSkills.length ? 'Gaps: ' + escapeHtml(missingSkills.join(', ')) : 'Full Match'}</p></td>
                      <td class="px-5 py-3">
                        <select onchange="updateApplicationStatus('${a.id}', this.value)" class="px-2.5 py-1.5 text-xs font-bold border rounded-lg bg-white">
                          ${['Applied', 'Shortlisted', 'Hired', 'Rejected'].map(st => `<option ${a.status===st?'selected':''}>${st}</option>`).join('')}
                        </select>
                      </td>
                    </tr>
                  `;
                }).join('')}
              </tbody>
            </table>` : `<p class="p-8 text-center text-slate-500">No applicants yet.</p>`}
        </div>
      `;
    }

    function updateApplicationStatus(appId, status) {
      const a = db.applications.find(x => x.id === appId); if (!a) return;
      a.status = status;
      const stu = db.users.find(u => u.id === a.studentId);
      const job = db.jobs.find(j => j.id === a.jobId);

      if (status === 'Hired' && stu) stu.status = 'Placed / Hired';
      saveDB();
      renderApp();

      if (stu && job && ['Shortlisted', 'Hired', 'Rejected'].includes(status)) {
        const typeKey = status.toLowerCase();
        const messages = {
          Shortlisted: { title: 'You were Shortlisted!', notif: `${job.companyName} shortlisted you for ${job.title}.` },
          Hired: { title: 'Congratulations — You Are Hired!', notif: `${job.companyName} selected you for ${job.title}!` },
          Rejected: { title: 'Application Update (Not Selected)', notif: `${job.companyName} moved forward with other candidates for ${job.title}.` }
        }[status];

        pushNotification(stu.id, messages.title, messages.notif, typeKey);
        showToast(`Status updated to ${status}! Alert sent to ${stu.name}.`, status === 'Rejected' ? 'warning' : 'success');
      } else {
        showToast(`Updated to ${status}`);
      }
    }

    function openCandidateResumeModal(studentId) {
      const stu = db.users.find(u => u.id === studentId); if (!stu || !stu.resume) return;
      openModal(`
        <div class="space-y-3">
          <div class="flex justify-between"><h3 class="font-bold text-lg">${escapeHtml(stu.name)} — Score: ${stu.resume.score}/100</h3><button onclick="closeModal()"><i class="fa-solid fa-xmark"></i></button></div>
          <p class="text-xs text-slate-600">${escapeHtml(stu.qualification || '')} (${escapeHtml(stu.branch || '')}) • ${escapeHtml(stu.phone || '')} • ${escapeHtml(stu.email)}</p>
          <div class="flex flex-wrap gap-1">${stu.resume.skills.map(s => `<span class="px-2 py-0.5 bg-indigo-50 text-indigo-700 rounded text-xs font-semibold">${escapeHtml(s)}</span>`).join('')}</div>
          <pre class="bg-slate-50 border p-3 rounded-xl text-xs whitespace-pre-wrap font-sans max-h-60 overflow-y-auto">${escapeHtml(stu.resume.text)}</pre>
        </div>
      `);
    }

    // ==================== 4. ADMIN PORTAL ====================

    function renderAdminPortal(user) {
      const students = db.users.filter(u => u.role === 'student');
      const companies = db.users.filter(u => u.role === 'company');
      const hiredIds = new Set(db.applications.filter(a => a.status === 'Hired').map(a => a.studentId));
      const placed = students.filter(s => s.status === 'Placed / Hired' || hiredIds.has(s.id)).length;
      const unemployed = students.length - placed;
      const rate = students.length ? Math.round((placed / students.length) * 100) : 0;
      const withRes = students.filter(s => s.resume);
      const avgScore = withRes.length ? Math.round(withRes.reduce((acc, s) => acc + s.resume.score, 0) / withRes.length) : 0;
      const activeApps = db.applications.filter(a => a.status === 'Shortlisted' || a.status === 'Hired').length;

      document.getElementById('app-root').innerHTML = `
        <div class="space-y-6 fade-in">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-4">
            <div class="bg-white p-5 rounded-2xl border shadow-sm"><span class="text-xs font-bold uppercase text-slate-400">Placement Rate</span><p class="text-3xl font-extrabold text-emerald-600 mt-1">${rate}%</p><p class="text-xs text-slate-500">${placed} Placed / ${unemployed} Seeking</p></div>
            <div class="bg-white p-5 rounded-2xl border shadow-sm"><span class="text-xs font-bold uppercase text-slate-400">Active Jobs</span><p class="text-3xl font-extrabold text-indigo-600 mt-1">${db.jobs.length}</p><p class="text-xs text-slate-500">${companies.length} Companies</p></div>
            <div class="bg-white p-5 rounded-2xl border shadow-sm"><span class="text-xs font-bold uppercase text-slate-400">Avg Resume Score</span><p class="text-3xl font-extrabold text-blue-600 mt-1">${avgScore}/100</p><p class="text-xs text-slate-500">${withRes.length} Resumes</p></div>
            <div class="bg-white p-5 rounded-2xl border shadow-sm"><span class="text-xs font-bold uppercase text-slate-400">Total Applications</span><p class="text-3xl font-extrabold text-purple-600 mt-1">${db.applications.length}</p><p class="text-xs text-slate-500">${activeApps} Shortlisted/Hired</p></div>
          </div>
          <div class="flex flex-wrap gap-2 border-b pb-2">
            ${[
              { id: 'overview', label: 'Unemployment & Skill-Gap Analytics' },
              { id: 'jobs', label: `All Jobs (${db.jobs.length})` },
              { id: 'addjob', label: '+ Add Job (Skill Gap Analysis)' },
              { id: 'users', label: `Students & Companies` }
            ].map(t => `<button onclick="uiState.adminTab='${t.id}'; renderAdminPortal(getCurrentUser());" class="px-4 py-2 rounded-xl text-sm font-semibold ${uiState.adminTab===t.id?'bg-purple-600 text-white':'bg-white border text-slate-600'}">${t.label}</button>`).join('')}
          </div>
          <div id="admin-tab-body"></div>
        </div>
      `;

      if (uiState.adminTab === 'overview') renderAdminOverviewTab(students, placed, unemployed);
      else if (uiState.adminTab === 'jobs') renderAdminJobsTab();
      else if (uiState.adminTab === 'addjob') renderAddJobWithSkillGap('admin-tab-body', user);
      else renderAdminUsersTab(students, companies);
    }

    function renderAdminOverviewTab(students, placed, unemployed) {
      const demand = {}, supply = {};
      db.jobs.forEach(j => j.skills.forEach(s => demand[s] = (demand[s] || 0) + 1));
      students.filter(s => s.resume).forEach(s => s.resume.skills.forEach(sk => supply[sk] = (supply[sk] || 0) + 1));
      const top = Object.keys(demand).sort((a, b) => demand[b] - demand[a]).slice(0, 8);

      document.getElementById('admin-tab-body').innerHTML = `
        <div class="grid lg:grid-cols-12 gap-6">
          <div class="lg:col-span-7 bg-white rounded-2xl border p-5 shadow-sm">
            <h3 class="font-bold mb-3">Workforce Skill Demand vs. Candidate Supply</h3>
            <div class="h-64"><canvas id="admin-skill-chart"></canvas></div>
          </div>
          <div class="lg:col-span-5 bg-white rounded-2xl border p-5 shadow-sm">
            <h3 class="font-bold mb-3">Employment Conversion</h3>
            <div class="h-64"><canvas id="admin-status-chart"></canvas></div>
          </div>
        </div>
      `;
      uiState.charts.as = new Chart(document.getElementById('admin-skill-chart'), {
        type: 'bar',
        data: { labels: top, datasets: [{ label: 'Jobs Requiring', data: top.map(s => demand[s]||0), backgroundColor: '#6366f1' }, { label: 'Candidates Skilled', data: top.map(s => supply[s]||0), backgroundColor: '#10b981' }] },
        options: { responsive: true, maintainAspectRatio: false, scales: { y: { beginAtZero: true, ticks: { stepSize: 1 } } } }
      });
      uiState.charts.ap = new Chart(document.getElementById('admin-status-chart'), {
        type: 'doughnut',
        data: { labels: ['Seeking Employment', 'Placed / Hired'], datasets: [{ data: [unemployed, placed], backgroundColor: ['#f59e0b', '#10b981'] }] },
        options: { responsive: true, maintainAspectRatio: false }
      });
    }

    function renderAdminJobsTab() {
      document.getElementById('admin-tab-body').innerHTML = `
        <div class="bg-white rounded-2xl border shadow-sm overflow-x-auto">
          <table class="w-full text-left text-sm">
            <thead class="bg-slate-50 text-xs uppercase text-slate-500 border-b">
              <tr><th class="px-5 py-3">Job</th><th class="px-5 py-3">Company</th><th class="px-5 py-3">Pool Readiness</th><th class="px-5 py-3">Action</th></tr>
            </thead>
            <tbody class="divide-y">
              ${db.jobs.map(j => {
                const gap = computeMarketSkillGap(j.skills);
                return `<tr><td class="px-5 py-3 font-bold">${escapeHtml(j.title)}</td><td class="px-5 py-3">${escapeHtml(j.companyName)}</td><td class="px-5 py-3 font-bold text-indigo-600">${gap.avgReadiness}% Avg Match</td><td class="px-5 py-3"><button onclick="deleteJob('${j.id}')" class="text-xs font-bold text-rose-600">Remove</button></td></tr>`;
              }).join('')}
            </tbody>
          </table>
        </div>
      `;
    }

    function renderAdminUsersTab(students, companies) {
      document.getElementById('admin-tab-body').innerHTML = `
        <div class="grid lg:grid-cols-2 gap-6">
          <div class="bg-white rounded-2xl border shadow-sm divide-y">
            <div class="p-4 font-bold bg-slate-50">Registered Students (${students.length})</div>
            ${students.map(s => `
              <div class="p-4 flex justify-between items-start gap-2 text-sm">
                <div>
                  <p class="font-bold">${escapeHtml(s.name)} <span class="text-xs font-semibold text-indigo-600">(${escapeHtml(s.status)})</span></p>
                  <p class="text-xs text-slate-500">${escapeHtml(s.email)} • ${escapeHtml(s.phone || '')}</p>
                  <p class="text-xs text-slate-500">${escapeHtml(s.qualification || '')} ${escapeHtml(s.branch || '')} (${escapeHtml(s.gradYear || '')}) • ${escapeHtml(s.location || '')}</p>
                  <p class="text-xs font-semibold text-slate-700 mt-0.5">Resume Score: ${s.resume ? s.resume.score + '/100' : 'Pending'}</p>
                </div>
                <button onclick="deleteUser('${s.id}')" class="text-rose-500 text-xs"><i class="fa-solid fa-trash"></i></button>
              </div>
            `).join('')}
          </div>
          <div class="bg-white rounded-2xl border shadow-sm divide-y">
            <div class="p-4 font-bold bg-slate-50">Partner Companies (${companies.length})</div>
            ${companies.map(c => `
              <div class="p-4 flex justify-between items-start gap-2 text-sm">
                <div>
                  <p class="font-bold">${escapeHtml(c.name)} <span class="text-xs font-normal text-slate-500">(${escapeHtml(c.industry || '')})</span></p>
                  <p class="text-xs text-slate-500">HR: ${escapeHtml(c.hrName || '')} • ${escapeHtml(c.email)} • ${escapeHtml(c.phone || '')}</p>
                  <p class="text-xs text-slate-500">${escapeHtml(c.location || '')} • ${escapeHtml(c.companySize || '')}</p>
                </div>
                <button onclick="deleteUser('${c.id}')" class="text-rose-500 text-xs"><i class="fa-solid fa-trash"></i></button>
              </div>
            `).join('')}
          </div>
        </div>
      `;
    }

    function deleteUser(userId) {
      if (!confirm('Delete this user?')) return;
      db.users = db.users.filter(u => u.id !== userId);
      db.jobs = db.jobs.filter(j => j.companyId !== userId);
      db.applications = db.applications.filter(a => a.studentId !== userId);
      saveDB(); renderApp();
    }

    renderApp();
  </script>
</body>
</html>
```
