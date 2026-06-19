AI Resume & LinkedIn Optimizer
AI Resume & LinkedIn Optimizer is a web app that helps job seekers improve their resume and LinkedIn profile for a specific job using AI. It compares your resume and LinkedIn text with a target job description and suggests better wording and missing keywords.

Features
Paste your resume text, LinkedIn “About + Experience”, and a job description or job title.

Get an ATS‑friendly resume summary and bullet points tailored to that job.

Generate a stronger LinkedIn headline and About section with relevant keywords.

See a list of missing skills/keywords to add to your profile.

Simple, single‑page UI built for quick optimization.

Tech Stack
Frontend: HTML, CSS, JavaScript

Backend: Node.js, Express

AI Model: (Gemini / OpenAI / DeepSeek – configurable)

Other: Fetch API, JSON REST API

How It Works
User inputs:

Resume text

LinkedIn text (optional)

Job description or job title

Frontend sends the data to a /optimize endpoint in the Node.js Express backend.

Backend calls an AI model with a structured prompt that:

Compares resume + LinkedIn + job description

Rewrites the resume summary and bullet points for that role

Generates a LinkedIn headline and About section with strong, searchable keywords

Extracts missing skills and keywords

Backend returns JSON with:

optimized_resume_summary

optimized_resume_bullets

optimized_linkedin_headline

optimized_linkedin_about

missing_keywords

Frontend displays the results in separate sections so the user can copy and paste into their resume and LinkedIn.

Getting Started (Local)
Clone the repository

bash
git clone https://github.com/<your-username>/ai-resume-optimizer.git
cd ai-resume-optimizer
Install dependencies

bash
npm install
Set up environment variables

Create a .env file in the project root and add your AI API key, for example:

text
API_KEY=your_api_key_here
(Adjust the variable name to match your AI provider, e.g. OPENAI_API_KEY.)

Run the backend

bash
node server.js
The Express server will run at http://localhost:3000 by default.

Open the frontend

Open index.html in your browser.

Enter sample resume text, LinkedIn text, and a job description.

Click Optimize to see the JSON response rendered on the page.

Project Status
Status: MVP working (HTML + Node.js backend, JSON response).

Planned improvements:

Connect to a real AI provider (Gemini / OpenAI / DeepSeek).

Add copy buttons for each section.

Improve styling and mobile responsiveness.

Add optional file upload (PDF/DOCX) in future.

Why This Project
Built to showcase practical prompt engineering and AI product skills in a real, useful tool.

Inspired by modern AI resume and LinkedIn optimization tools that help candidates tailor applications for each job