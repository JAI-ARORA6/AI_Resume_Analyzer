📄 AI Resume Analyzer

An AI-powered resume analysis tool built using React, Vite, Tailwind CSS, and Puter.js.
The app allows users to upload resumes, extract content, analyze key sections, and receive AI-generated suggestions to improve their resume quality.

You can try it here
https://resume-analyzer-phi-lilac.vercel.app/

🚀 Features

AI Resume Analysis
Automatically evaluates resumes using AI models via Puter.js.

Content Extraction
Extracts text from uploaded PDFs or text input.

Skill Gap Detection
Identifies missing skills based on job roles or industry standards.

ATS Score Estimation
Gives a score indicating how well the resume will perform in applicant tracking systems.

Real-time Suggestions
AI-generated recommendations to improve clarity, structure, skills, and formatting.

Fast & Modern UI
Built with React + Vite and styled using Tailwind CSS.

🛠️ Tech Stack
Technology	Purpose
React	Frontend UI
Vite	Fast development & builds
Tailwind CSS	Modern utility-first styling
Puter.js	AI API integration & model responses
JavaScript / JSX	App logic & components
📦 Installation & Setup
1. Clone the repository
git clone https://github.com/YOUR_USERNAME/AI_Resume_Analyzer.git
cd AI_Resume_Analyzer

2. Install dependencies
npm install

3. Start the development server
npm run dev


App will start at:

http://localhost:5173

🧩 Build for Production
npm run build


The optimized output will be in the dist/ folder.

📂 Project Structure
AI_Resume_Analyzer/
│── src/
│   ├── components/
│   ├── pages/
│   ├── assets/
│   ├── App.jsx
│   └── main.jsx
│── index.html
│── vite.config.js
│── tailwind.config.js
│── package.json
└── README.md

🤖 How AI Works (Puter.js)

The frontend sends resume text to Puter AI models

AI analyzes structure, grammar, clarity, skills, and content gaps

Returns suggestions, score, and improvements

UI displays results dynamically

🎯 Future Improvements

Generate complete rewritten resumes

Add job-position matching analysis

Export results as PDF

Chat-style AI suggestions

Multi-language support


