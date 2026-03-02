# 🚀 Dev Lab QUEBEC  
Full Stack MVC Deployment & Data Round Trip

---

## 🎯 Objective

Satisfy the Agile System Development User Story and meet all Minimum Acceptance Criteria.

---

## 👕 User Story (Large)

As an individual dev  
I want to demonstrate a full stack data round trip  
So that I am qualified to work on a capstone dev team (and get an awesome job)

---

## Minimum Acceptance Criteria

- ~From scratch,~ Create a web-based model-view-controller (MVC) single page application (SPA)
  - To clarify: this is your work from Day 01, not creating a new one; built on your work thus far!
- Required technology stack: node.js, express.js, MongoDB, etc.
- Source code: configure a local and remote development environment using git & GitHub with proper security and access configurations, `.gitignore`
- Development features to include: nodemon, RESTful API, dotenv (for secrets/credentials)
- The APP must clearly demonstrate create, read, update, & delete (CRUD) functionality using HTTP verbs: POST, GET, PUT, DELETE
- A full stack, data round trip, with persistent data
- Dev APP deployed on Render (or alternative PaaS)
- Production APP deployed via GCP and mapped to a subdomain via GCP Static External IP
- CI/CD implemented via GitHub workflow
- APP is self-describing, authorship attributed
- APP uses standard front-end frameworks: normalize.css, Bootstrap 5, jQuery / jQuery UI
- Submission via Pull Request (see below)

---

# 🧩 1️⃣ Repository & Git Configuration (12 points)

## Requirements

- Configure local git repository
- Maintain meaningful commit history
- Use development branches
- Properly configure `.gitignore`
- Configure remote GitHub repository settings
- Include professional repo description
- Demonstrate incremental development (not one giant commit)

## Rubric Areas

- **1.1** Local git repository configuration with commit history, development branches, ignored files  
- **1.2** Remote GitHub environment with configuration settings, description  
- **10.1** Exemplary issue → branch → PR development flow indicated in README  
- **10.2** Repository README clearly identifies project purpose, stack, and deployment link  
- **10.3** Evidence of successful ACTION (past & present development progression)

---

# 🗂 2️⃣ Project Structure & Code Quality (15 points)

## Requirements

- Proper MVC structure
- Logical file organization
- Consistent naming conventions
- Remove unused files
- Comment major logic sections
- No console-debug artifacts left in production

## Rubric Areas

- **2.1** Proper directory structure and naming  
- **2.2** Use of packages (front-end & backend)  
- **2.3** Code is logical, clean, readable, commented, error free  
- **2.4** Extra code and files are removed  

---

# 🔐 3️⃣ Security & Environment Configuration (12 points)

## Requirements

- Use `dotenv` properly (submit via CNVS submission comments)
- No committed secrets
- Proper `.env` configuration
- Awareness of deployment security risks

## Rubric Areas

- **3.1** Development and environment secrets not exposed  
- **3.2** Emergent security issues considered  
- **10.7** No security alerts flagged in GitHub  

---

# 🔀 4️⃣ Pull Request Submission (12 points)

## Requirements

- Create a verbose Pull Request (PR)
- Title clearly and professionally
- Provide meaningful description
- Link live deployment(s)
- Update Class Page (TBA)
- Do NOT merge the PR
- Ensure clean merge

## Rubric Areas

- **4.1** Submitted link to a pending, open pull request to the class repository  
- **4.2** Pull request is verbose: titled, commented, described, tagged, configured  
- **4.3** Pull request cleanly merges, no security alerts or major conflicts  

---

# 🧱 5️⃣ Required Technology Stack (12 points)

## Required Stack

- node.js  
- express.js  
- MongoDB  
- RESTful API  
- nodemon  
- dotenv  
- Render  
- normalize.css  
- Bootstrap 5  
- jQuery / jQuery UI (optional)  
- `.yaml` (GitHub workflow)  
- GCP  

## Rubric Areas

- **5.1** Utilized expected stack of technologies  
- **5.2** Node, express, mongodb, ejs, render, dev packages and tools  
- **10.10** RESTful route naming conventions followed  
- **10.11** Proper middleware usage (body parsing, routing, etc.)  
- **10.12** Dependency list in `package.json` reflects actual app usage  

---

# ⚙️ 6️⃣ Functional API & Endpoints (17 points)

## Requirements

- Implement asynchronous endpoints
- Use proper HTTP verbs
- Proper routing
- Functional middleware
- Error handling implemented
- Front-end connectivity to backend

## Rubric Areas

- **6.1** Functional code  
- **6.2** Requisite async endpoints per HTTP verbs  
- **6.3** Front end framework used and connected  
- **10.13** Proper status codes returned (200, 201, 404, etc.)  
- **10.14** Structured error handling implemented  
- **10.15** CRUD routes tested and verified  

---

# 🌐 7️⃣ Deployment & Full Stack Data Round Trip (20 points)

## What You Must Demonstrate

- Deployed to Render (development)
- Production deployed via GCP with static external IP + subdomain mapping
- Mobile responsive
- Authorship identified
- End-to-end data round trip
- Full CRUD functionality
- Persistent Mongo-backed data

## Required Demonstrations

- Create → stored in database  
- Read → retrieved from database  
- Update → persisted to database  
- Delete → removed from database  
- Refresh browser → data state persists  

## Rubric Areas

- **7.1** Deployed  
- **7.2** Web-based, mobile responsive app  
- **7.3** Self-described  
- **7.4** Demonstrates end-to-end data round trip  
- **7.5** Demonstrates create, read, update, & delete  
- **7.6** Demonstrates persistent data state  
- **10.16** Deployment link functional at time of grading  
- **10.17** Database is cloud-hosted (not local-only)  
- **10.18** Production environment behaves consistently with development  

---

# 💯 Total: 100 Points