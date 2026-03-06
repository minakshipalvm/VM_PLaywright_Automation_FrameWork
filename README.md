# VM_PLaywright_Automation_FrameWork
Playwright VM Automation Framework
Version: 1.0
Author: Minakshi Pal
Tool: Playwright

Application: Value Matrix HRTech Platform
________________________________________
1. Framework Overview
This document describes the Playwright Automation Framework developed for ValueMatrix HRTech Application.

The framework is built using Playwright with JavaScript and follows the Page Object Model (POM) design pattern to support:
•	Maintainable automation
•	Scalable test architecture
•	Reusable components
•	Multi-portal automation

The framework can be used to automate end-to-end workflows across multiple portals in the HRTech application. Presently, the structure have been created with reusable components and can be used to add/extend test cases as per requirement by team.

2. Application Under Test
Application Name: ValueMatrix HRTech Application
Login URL: https://dev2.valuematrix.ai/login
The application consists of four portals:
1.	Candidate
2.	Company
3.	Admin4.	XI



3. Technology Stack
Component	Tool
Automation Tool	Playwright
Programming Language	JavaScript
IDE	Visual Studio Code
Test Runner	Playwright Test
Configuration	dotenv (.env)
Design Pattern	Page Object Model
Reporting	Playwright HTML Report
Version Control	Git

4. Framework Design Principles

The framework is designed using industry best practices.
1. Page Object Model (POM)
UI elements and actions are stored in page classes.
Benefits:
•	Better code reuse
•	Easy maintenance
•	Cleaner test scripts

2. Separation of Concerns
Layer	Responsibility
Tests	Test scenarios
Pages	UI locators & methods
Utils	Test data

3. Reusable Components
Common functionality like:
•	Login
•	Navigation
•	Dashboard verification
is centralized to avoid duplication.
________________________________________

4. Framework Folder Structure
VM_Playwright_HRTech_Framework
│
├── .env
├── package.json
├── playwright.config.js
│
├── pages
│   │
│   ├── common
│   │      LoginPage.js
│   │
│   ├── candidate
│   │      CandidateDashboardPage.js
│   │
│   ├── company
│   │      CompanyDashboardPage.js
│   │      JobPage.js
│   │
│   ├── admin
│          AdminDashboardPage.js
│
├── tests
│   │
│   ├── candidate
│   │      candidateLogin.spec.js
│   │
│   ├── company
│   │      postNewJob.spec.js
│   │
│   ├── admin
│          adminLogin.spec.js
│
└── utils
        testData.js

5. Environment Configuration
Credentials and URLs are stored in .env file.
Example:
BASE_URL=https://dev2.valuematrix.ai/login

CANDIDATE_USERNAME=shaswat.prakash@valuematrix.ai
CANDIDATE_PASSWORD=123456Apple

COMPANY_USERNAME=admin@supertech.com
COMPANY_PASSWORD=Holmes@123
Benefits:
•	Secure credential management
•	Easy environment switching
•	Avoid hardcoding values


6. Playwright Configuration
File: playwright.config.js
Purpose:
•	Global configuration
•	Base URL setup
•	Browser configuration
•	Reporting settings

7. Page Object Model Example
Example: LoginPage.js
Responsibilities:
•	Login page locators
•	Navigation
•	Login functionality

8. Test Data Management
Test data is stored in:
utils/testData.js

Example:
module.exports = {

 candidate: {
   username: process.env.CANDIDATE_USERNAME,
   password: process.env.CANDIDATE_PASSWORD
 },
 company: {
   username: process.env.COMPANY_USERNAME,
   password: process.env.COMPANY_PASSWORD
 }
};

Advantages:
•	Centralized test data
•	Easy updates
•	Environment flexibility

9. Test Execution
Install Dependencies: npm install playwright@latest

Install Playwright Browsers: npx playwright install

Command to run tests:
npx playwright test –headed [in headed mode]

12.Future extension plan:
i. Add more testcases under each portal
ii.Improve Reporting 
iii.Make it CI/CD compatible



