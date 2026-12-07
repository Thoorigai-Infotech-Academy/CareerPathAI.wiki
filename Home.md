<html>
<body>
<!--StartFragment--><html><head></head><body><h1>CareerPath AI: Four-Member Step-by-Step Project Guide</h1>
<blockquote>
<p><strong>Purpose:</strong> This document tells each team member exactly what to build, in what order, what to share with the other members, and how the four parts fit into one working application.</p>
</blockquote>
<h2>Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/771ea20f-61cb-46e9-aeae-472064721fb5#project-outcome">Project Outcome &amp; Stack</a></li>
<li><a href="https://claude.ai/chat/771ea20f-61cb-46e9-aeae-472064721fb5#1-understand-the-complete-project">1. Understand the Complete Project</a></li>
<li><a href="https://claude.ai/chat/771ea20f-61cb-46e9-aeae-472064721fb5#2-before-anyone-starts-coding">2. Before Anyone Starts Coding</a></li>
<li><a href="https://claude.ai/chat/771ea20f-61cb-46e9-aeae-472064721fb5#3-member-1-frontend--ui">3. Member 1: Frontend &amp; UI</a></li>
<li><a href="https://claude.ai/chat/771ea20f-61cb-46e9-aeae-472064721fb5#4-member-2-backend--database">4. Member 2: Backend &amp; Database</a></li>
<li><a href="https://claude.ai/chat/771ea20f-61cb-46e9-aeae-472064721fb5#5-member-3-resume-parsing--ai-engine">5. Member 3: Resume Parsing &amp; AI Engine</a></li>
<li><a href="https://claude.ai/chat/771ea20f-61cb-46e9-aeae-472064721fb5#6-member-4-jobs-matching--skills">6. Member 4: Jobs, Matching &amp; Skills</a></li>
<li><a href="https://claude.ai/chat/771ea20f-61cb-46e9-aeae-472064721fb5#7-how-the-four-members-work-together">7. How the Four Members Work Together</a></li>
<li><a href="https://claude.ai/chat/771ea20f-61cb-46e9-aeae-472064721fb5#8-final-integration--testing-checklist">8. Final Integration &amp; Testing Checklist</a></li>
<li><a href="https://claude.ai/chat/771ea20f-61cb-46e9-aeae-472064721fb5#9-important-project-rules">9. Important Project Rules</a></li>
<li><a href="https://claude.ai/chat/771ea20f-61cb-46e9-aeae-472064721fb5#10-final-demonstration-sequence">10. Final Demonstration Sequence</a></li>
</ul>
<hr>
<h2>Project Outcome</h2>
<p>A web application where a user uploads a PDF/DOCX resume, receives an AI-powered profile analysis, explores relevant job vacancies, reviews truthful resume improvements, identifies skill gaps, gets learning recommendations, and tracks job applications.</p>
<h2>Recommended Stack</h2>
<ul>
<li>React.js frontend</li>
<li>Python + FastAPI backend</li>
<li>Gemini API</li>
<li>PyMuPDF and python-docx</li>
<li>SQLite or PostgreSQL</li>
<li>Permitted job APIs / public feeds</li>
<li>GitHub REST API for accessible public data</li>
</ul>
<p><em>This is a task guide, not a dated schedule. Work through the steps in order and integrate continuously.</em></p>
<hr>
<h2>1. Understand the Complete Project</h2>
<p>The application is one connected workflow. Each member owns a workstream, but all four must agree on the data format and test the full journey together.</p>

Step | User action | Application result
-- | -- | --
1 | Upload resume | Extract education, experience, projects, certifications and skills.
2 | Provide profile details | Use user-provided LinkedIn information and accessible public GitHub information.
3 | Analyze resume | Show candidate profile, strengths, missing details and possible role categories.
4 | Explore jobs | Show permitted vacancies ranked with understandable match reasons.
5 | Improve resume | Suggest clearer wording and relevant keywords without inventing facts.
6 | Review skill gaps | Compare candidate skills with selected job requirements.
7 | Open learning plan | Recommend resources and practical learning steps.
8 | Save an application | Prepare application material, show official link and track status.


<h2>8. Final Integration &amp; Testing Checklist</h2>
<ul>
<li>[ ] A user can upload a PDF or DOCX resume and see extracted information.</li>
<li>[ ] Resume analysis displays skills, education, experience, projects, strengths and missing information.</li>
<li>[ ] Job listings show title, company, location, source, date and an official application link where available.</li>
<li>[ ] Each job match has a score breakdown and understandable reasons.</li>
<li>[ ] Resume improvements preserve the user's real qualifications and experience.</li>
<li>[ ] Profile analysis uses user-provided or permitted information only.</li>
<li>[ ] Skill gaps connect to target jobs and learning recommendations.</li>
<li>[ ] A user can save a job and update its application status.</li>
<li>[ ] The complete workflow is tested using a shared sample resume and sample vacancies.</li>
<li>[ ] README, setup instructions, screenshots, report and final demo are ready.</li>
</ul>
<h2>9. Important Project Rules</h2>
<ul>
<li><strong>Job data:</strong> Use official APIs, licensed feeds or sources whose terms allow collection. Respect rate limits and show source/freshness.</li>
<li><strong>LinkedIn:</strong> Do not build unauthorized scraping. Use user-provided profile details or an officially permitted integration.</li>
<li><strong>Resume truthfulness:</strong> Never add unearned skills, projects, degrees, experience or achievements.</li>
<li><strong>Applications:</strong> Prepare and track applications; the user reviews and submits through official links or permitted integrations.</li>
<li><strong>Privacy:</strong> Protect uploaded resumes, keep API keys in environment variables, avoid logging full resume text and support deletion.</li>
<li><strong>AI reliability:</strong> Treat scores as estimates, validate AI output and let users correct extracted details.</li>
</ul>
<h2>10. Final Demonstration Sequence</h2>
<ol>
<li>Upload a sample resume</li>
<li>View extracted candidate profile</li>
<li>Run AI analysis</li>
<li>Browse matching jobs and match reasons</li>
<li>Review resume improvement suggestions</li>
<li>View skill gaps and learning plan</li>
<li>Save a job and update its application status</li>
</ol>
<blockquote>
<p><strong>Team success principle:</strong> Each member owns their assigned module, but the project is complete only when all modules work together as one connected application.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html># CareerPath AI: Four-Member Step-by-Step Project Guide

> **Purpose:** This document tells each team member exactly what to build, in what order, what to share with the other members, and how the four parts fit into one working application.

## Contents

- [[Project Outcome & Stack](https://claude.ai/chat/771ea20f-61cb-46e9-aeae-472064721fb5#project-outcome)](#project-outcome)
- [[1. Understand the Complete Project](https://claude.ai/chat/771ea20f-61cb-46e9-aeae-472064721fb5#1-understand-the-complete-project)](#1-understand-the-complete-project)
- [[2. Before Anyone Starts Coding](https://claude.ai/chat/771ea20f-61cb-46e9-aeae-472064721fb5#2-before-anyone-starts-coding)](#2-before-anyone-starts-coding)
- [[3. Member 1: Frontend & UI](https://claude.ai/chat/771ea20f-61cb-46e9-aeae-472064721fb5#3-member-1-frontend--ui)](#3-member-1-frontend--ui)
- [[4. Member 2: Backend & Database](https://claude.ai/chat/771ea20f-61cb-46e9-aeae-472064721fb5#4-member-2-backend--database)](#4-member-2-backend--database)
- [[5. Member 3: Resume Parsing & AI Engine](https://claude.ai/chat/771ea20f-61cb-46e9-aeae-472064721fb5#5-member-3-resume-parsing--ai-engine)](#5-member-3-resume-parsing--ai-engine)
- [[6. Member 4: Jobs, Matching & Skills](https://claude.ai/chat/771ea20f-61cb-46e9-aeae-472064721fb5#6-member-4-jobs-matching--skills)](#6-member-4-jobs-matching--skills)
- [[7. How the Four Members Work Together](https://claude.ai/chat/771ea20f-61cb-46e9-aeae-472064721fb5#7-how-the-four-members-work-together)](#7-how-the-four-members-work-together)
- [[8. Final Integration & Testing Checklist](https://claude.ai/chat/771ea20f-61cb-46e9-aeae-472064721fb5#8-final-integration--testing-checklist)](#8-final-integration--testing-checklist)
- [[9. Important Project Rules](https://claude.ai/chat/771ea20f-61cb-46e9-aeae-472064721fb5#9-important-project-rules)](#9-important-project-rules)
- [[10. Final Demonstration Sequence](https://claude.ai/chat/771ea20f-61cb-46e9-aeae-472064721fb5#10-final-demonstration-sequence)](#10-final-demonstration-sequence)

---

## Project Outcome

A web application where a user uploads a PDF/DOCX resume, receives an AI-powered profile analysis, explores relevant job vacancies, reviews truthful resume improvements, identifies skill gaps, gets learning recommendations, and tracks job applications.

## Recommended Stack

- React.js frontend
- Python + FastAPI backend
- Gemini API
- PyMuPDF and python-docx
- SQLite or PostgreSQL
- Permitted job APIs / public feeds
- GitHub REST API for accessible public data

*This is a task guide, not a dated schedule. Work through the steps in order and integrate continuously.*

---

## 1. Understand the Complete Project

The application is one connected workflow. Each member owns a workstream, but all four must agree on the data format and test the full journey together.

| Step | User action | Application result |
|---|---|---|
| 1 | Upload resume | Extract education, experience, projects, certifications and skills. |
| 2 | Provide profile details | Use user-provided LinkedIn information and accessible public GitHub information. |
| 3 | Analyze resume | Show candidate profile, strengths, missing details and possible role categories. |
| 4 | Explore jobs | Show permitted vacancies ranked with understandable match reasons. |
| 5 | Improve resume | Suggest clearer wording and relevant keywords without inventing facts. |
| 6 | Review skill gaps | Compare candidate skills with selected job requirements. |
| 7 | Open learning plan | Recommend resources and practical learning steps. |
| 8 | Save an application | Prepare application material, show official link and track status. |

## 2. Before Anyone Starts Coding

- **Create one shared GitHub repository.** Add all four members and agree on a branch for each workstream.
- **Agree the MVP.** Build the core workflow first; avoid adding unrelated features until the main journey works.
- **Agree the API contract.** Member 1 and Member 2 decide endpoint names, request fields and response JSON before connecting screens.
- **Agree the candidate data structure.** Member 3 defines the resume fields and shares them with Members 2 and 4.
- **Agree the job data structure.** Member 4 defines vacancy fields and shares them with Members 1 and 2.
- **Prepare sample data.** Keep one test resume and a small sample job dataset so development can continue even if external services are unavailable.

> **Important shared rule:** Do not wait until the end to connect the modules. Build a small working feature, connect it, test it, and then move to the next feature.

---

## 3. Member 1: Frontend & UI

**Main responsibility:** Build everything the user sees and interacts with using React. The frontend should call the backend APIs and display their results clearly.

### Step 1: Create the React application
- [ ] Create the React project and install the required packages.
- [ ] Create a clean folder structure for components, pages, services and styles.
- [ ] Set up routing for the dashboard, resume, jobs, profile, learning and applications.

### Step 2: Build the common layout
- [ ] Create the navigation bar/sidebar, page layout and reusable buttons, cards, inputs and loading indicators.
- [ ] Create the main dashboard layout with sections for resume status, job matches, skill gaps and applications.

### Step 3: Build resume upload and profile screens
- [ ] Create a form that accepts PDF and DOCX files.
- [ ] Show selected file name, upload progress and readable error messages.
- [ ] Create a profile details form for information the user wants to provide.

### Step 4: Build the resume analysis screen
- [ ] Display extracted education, experience, projects, certifications and skills.
- [ ] Show AI analysis sections such as strengths, missing information and suggested role categories.
- [ ] Allow the user to correct extracted details if they are inaccurate.

### Step 5: Build job discovery screens
- [ ] Create job cards showing title, company, location, source and application link.
- [ ] Add filters such as role, location and work mode.
- [ ] Show the match score breakdown and reasons returned by the backend.

### Step 6: Build resume improvement and profile screens
- [ ] Show the original resume text beside suggested edits where practical.
- [ ] Let the user review suggestions before accepting them.
- [ ] Show profile insights based only on information supplied by the user or permitted public data.

### Step 7: Build skill-gap, learning and application screens
- [ ] Display matched skills and missing skills in a clear list.
- [ ] Display recommended learning resources and learning steps.
- [ ] Create a saved-jobs/application tracker with status such as Saved, Applied, Interview or Closed.

### Step 8: Connect, test and polish
- [ ] Connect each page to the agreed backend endpoints using a shared API service file.
- [ ] Handle loading, empty, success and error states.
- [ ] Test the full workflow on desktop and mobile-sized screens and prepare the UI demo.

> **Deliverables:** Working React application, reusable UI components, all required screens, API-connected user journey and final UI demonstration.

**Coordinate with:** Member 2 for API formats and endpoints; Member 3 for resume-analysis fields; Member 4 for job card and match-result fields.

---

## 4. Member 2: Backend & Database

**Main responsibility:** Build the FastAPI backend that receives frontend requests, validates data, calls the required services, stores information and returns consistent responses.

### Step 1: Set up the backend
- [ ] Create the Python virtual environment and install FastAPI and required dependencies.
- [ ] Create the application entry point and organize routes, schemas, services and database code.
- [ ] Add environment-variable configuration for secrets; never commit API keys.

### Step 2: Design the database
- [ ] Create tables or models for candidate profiles, resume analysis, jobs, skill gaps, learning plans and applications.
- [ ] Choose SQLite for a simple prototype or PostgreSQL if the team already has it configured.
- [ ] Define how records relate to a candidate so data can be retrieved consistently.

### Step 3: Agree API contracts
- [ ] Work with Member 1 to agree request and response JSON for every screen.
- [ ] Work with Members 3 and 4 to define the input/output formats for AI analysis and job matching.
- [ ] Create sample/mock responses so frontend development can proceed before every service is ready.

### Step 4: Build resume endpoints
- [ ] Create `POST /api/resumes/upload` to receive and validate a PDF/DOCX file.
- [ ] Pass the file to the parser service and store the required candidate data.
- [ ] Create `POST /api/resumes/analyze` to return structured analysis.

### Step 5: Build job and matching endpoints
- [ ] Create `GET /api/jobs` for listing and filtering vacancies.
- [ ] Create `POST /api/jobs/match` to return ranked jobs, score breakdowns and match reasons.
- [ ] Create `POST /api/profiles/analyze` for profile information supplied through permitted routes.

### Step 6: Build resume and skills endpoints
- [ ] Create `POST /api/resumes/improve` for suggested resume edits.
- [ ] Create `GET /api/skills/gaps` for the candidate's missing-skill report.
- [ ] Create `POST /api/learning/plan` for the recommended learning plan.

### Step 7: Build application tracking
- [ ] Create `POST /api/applications` to save a job/application record.
- [ ] Add a way to retrieve and update application status.
- [ ] Keep official application URLs available to the frontend.

### Step 8: Integrate and test
- [ ] Connect all routers and service modules.
- [ ] Validate input, handle missing files and external API errors, and return useful error messages.
- [ ] Test the full flow with the frontend and prepare setup instructions.

> **Deliverables:** Running FastAPI backend, database schema, documented API endpoints, validation/error handling and integrated data flow.

**Coordinate with:** Member 1 for API contracts; Member 3 for resume parser/AI service inputs and outputs; Member 4 for job and matching data formats.

---

## 5. Member 3: Resume Parsing & AI Engine

**Main responsibility:** Extract useful information from resumes and use Gemini to produce structured, factual analysis and resume-improvement suggestions.

### Step 1: Define the resume data format
- [ ] Create a consistent structure for name/contact fields where present, education, experience, projects, certifications and skills.
- [ ] Share the structure with Member 2 so it can be stored and returned by the backend.
- [ ] Decide how missing or unclear information will be represented.

### Step 2: Extract PDF and DOCX text
- [ ] Use PyMuPDF to extract text from PDF files.
- [ ] Use python-docx to extract text from DOCX files.
- [ ] Test with multiple sample resumes, including files with missing sections or unusual formatting.

### Step 3: Convert resume text into structured data
- [ ] Identify education, work experience, projects, certifications and skills from extracted text.
- [ ] Return data in the agreed JSON structure.
- [ ] Check that extracted information is traceable to the resume and does not add unsupported details.

### Step 4: Build Gemini resume analysis
- [ ] Send the structured candidate information to Gemini with a clear instruction and expected output format.
- [ ] Generate strengths, missing information, relevant skill groups and possible role categories.
- [ ] Handle incomplete or ambiguous resume information carefully.

### Step 5: Build Fix My Resume
- [ ] Suggest clearer wording and role-relevant keywords based on the candidate's actual experience.
- [ ] Generate revised bullet points without inventing skills, projects, qualifications or achievements.
- [ ] Return suggestions separately so the user can review and accept them.

### Step 6: Support matching and learning modules
- [ ] Ensure candidate skills are returned in a consistent format that Member 4 can compare with job requirements.
- [ ] Help generate clear explanations for skill gaps and learning recommendations when needed.
- [ ] Validate AI-generated output before returning it to the backend.

### Step 7: Test quality and reliability
- [ ] Test empty, short, long and poorly formatted resumes.
- [ ] Check for unsupported claims, duplicated skills and malformed AI responses.
- [ ] Create sample inputs and expected outputs for the team's integration tests.

> **Deliverables:** PDF/DOCX parser, structured resume profile, Gemini analysis service, Fix My Resume suggestions and test cases.

**Coordinate with:** Member 2 for parser/AI endpoints; Member 1 for the fields to display; Member 4 for standardized candidate skills used in job matching.

---

## 6. Member 4: Jobs, Matching & Skills

**Main responsibility:** Find permitted job data sources, prepare vacancy data, compare jobs with candidate skills, analyze accessible public GitHub information and recommend learning priorities.

### Step 1: Research job data sources
- [ ] Identify job APIs, licensed feeds or public sources whose terms allow the intended use.
- [ ] Check access requirements, rate limits, freshness and attribution rules.
- [ ] Do not scrape restricted websites or bypass access controls.

### Step 2: Define and prepare job data
- [ ] Create a consistent vacancy structure: title, company, location, description, required skills, date, source and application URL.
- [ ] Collect a manageable set of permitted vacancies for the MVP.
- [ ] If a live source is unavailable, prepare clearly labelled sample vacancies for testing/demo purposes.

### Step 3: Extract job requirements
- [ ] Identify required and preferred skills from each vacancy.
- [ ] Normalize variations in skill names so similar terms can be compared consistently.
- [ ] Share the required job fields and skill format with Member 2 and Member 3.

### Step 4: Build job matching
- [ ] Compare candidate skills with job requirements.
- [ ] Start with a transparent baseline using skill overlap and weighted criteria.
- [ ] Return a score breakdown and plain-language reasons, including missing requirements.
- [ ] Treat weights as configurable project assumptions, not proven hiring predictions.

### Step 5: Analyze accessible profile information
- [ ] Use the GitHub REST API for information available from public profiles and repositories.
- [ ] Use LinkedIn information provided by the user or accessed through an approved integration only.
- [ ] Summarize relevant public project signals without claiming that they prove professional ability.

### Step 6: Build skill-gap analysis
- [ ] Compare candidate skills with requirements from selected target jobs.
- [ ] List skills already present, missing skills and priority gaps.
- [ ] Return the results in a format that the backend and frontend can display.

### Step 7: Recommend learning resources
- [ ] Connect priority gaps to relevant learning resources and practical next steps.
- [ ] Prefer clear resources that match the skill level and job requirements.
- [ ] Return a structured learning plan for the dashboard.

### Step 8: Verify data and matching
- [ ] Check that job links work and source/date information is shown.
- [ ] Test matching with different candidate profiles and job descriptions.
- [ ] Make sure each recommendation has an understandable reason.

> **Deliverables:** Job-source research, normalized vacancy dataset, job matching service, GitHub public-data analysis, skill-gap report and learning recommendations.

**Coordinate with:** Member 2 for job/matching APIs; Member 3 for candidate skill data; Member 1 for job cards, match explanations and skill-gap UI.

---

## 7. How the Four Members Work Together

Use the following hand-offs so that each person's work can connect cleanly.

| From → To | What must be handed over |
|---|---|
| Member 3 → Member 2 | Resume parser output and AI analysis JSON structure. |
| Member 4 → Member 2 | Normalized job records, matching results, skill-gap and learning-plan structures. |
| Member 2 → Member 1 | Stable API endpoints and sample request/response JSON. |
| Member 1 → All | Screens, user journey, validation feedback and issues found during integration. |

### Suggested API Endpoints

| Method + endpoint | Purpose | Main owners |
|---|---|---|
| `POST /api/resumes/upload` | Upload and parse resume | Members 2 + 3 |
| `POST /api/resumes/analyze` | Return structured AI analysis | Members 2 + 3 |
| `GET /api/jobs` | List/filter collected jobs | Members 2 + 4 |
| `POST /api/jobs/match` | Return ranked jobs and reasons | Members 2 + 4 |
| `POST /api/profiles/analyze` | Analyze supplied profile data | Members 2 + 4 |
| `POST /api/resumes/improve` | Generate suggested resume edits | Members 2 + 3 |
| `GET /api/skills/gaps` | Return skill-gap report | Members 2 + 4 |
| `POST /api/learning/plan` | Create learning plan | Members 2 + 4 |
| `POST /api/applications` | Save application tracking record | Members 2 + 1 |

## 8. Final Integration & Testing Checklist

- [ ] A user can upload a PDF or DOCX resume and see extracted information.
- [ ] Resume analysis displays skills, education, experience, projects, strengths and missing information.
- [ ] Job listings show title, company, location, source, date and an official application link where available.
- [ ] Each job match has a score breakdown and understandable reasons.
- [ ] Resume improvements preserve the user's real qualifications and experience.
- [ ] Profile analysis uses user-provided or permitted information only.
- [ ] Skill gaps connect to target jobs and learning recommendations.
- [ ] A user can save a job and update its application status.
- [ ] The complete workflow is tested using a shared sample resume and sample vacancies.
- [ ] README, setup instructions, screenshots, report and final demo are ready.

## 9. Important Project Rules

- **Job data:** Use official APIs, licensed feeds or sources whose terms allow collection. Respect rate limits and show source/freshness.
- **LinkedIn:** Do not build unauthorized scraping. Use user-provided profile details or an officially permitted integration.
- **Resume truthfulness:** Never add unearned skills, projects, degrees, experience or achievements.
- **Applications:** Prepare and track applications; the user reviews and submits through official links or permitted integrations.
- **Privacy:** Protect uploaded resumes, keep API keys in environment variables, avoid logging full resume text and support deletion.
- **AI reliability:** Treat scores as estimates, validate AI output and let users correct extracted details.

## 10. Final Demonstration Sequence

1. Upload a sample resume
2. View extracted candidate profile
3. Run AI analysis
4. Browse matching jobs and match reasons
5. Review resume improvement suggestions
6. View skill gaps and learning plan
7. Save a job and update its application status

> **Team success principle:** Each member owns their assigned module, but the project is complete only when all modules work together as one connected application.

## Team and task board

| Member | Part |
| --- | --- |
| R. Krishna Ananth | Frontend (issues #2 to #9) |
| J. Jophine Silvya | Backend and database (issues #10 to #17) |
| M. Maharaja | Resume reading and AI (issues #18 to #24) |
| S. Siva | Jobs and matching (issues #25 to #32) |

Whole team: kickoff (#1) and final testing and demo (#33).

Tasks are on the project board: Project 6 in the Thoorigai-Infotech-Academy organisation.
