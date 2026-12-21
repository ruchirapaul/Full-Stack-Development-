# Week 02 – Full Stack Development Learning Journal

**Date:** 14 December 2026  
**Topic:** Introduction and Installation of Full Stack Development Technologies

## 1. Objective

To understand the fundamentals of Full Stack Development and install the required software tools for frontend development, backend development, and database management.

## 2. Technologies Learned

1. **Node.js**
   - Node.js is an open-source, cross-platform JavaScript runtime environment.
   - It allows JavaScript code to execute outside a web browser.
   - It is commonly used for server-side programming and backend development.
   - It provides the npm (Node Package Manager) tool to install and manage project dependencies.
   - Installed Node.js and verified its version using the terminal.

2. **Express.js**
   - Express.js is a lightweight web application framework for Node.js.
   - It is used to create web servers, REST APIs, and backend applications.
   - It handles HTTP requests and responses through routes and middleware.
   - It simplifies backend development by providing a structured way to manage server operations.
   - Created a basic Express server and tested it using a web browser.

3. **React.js**
   - React.js is an open-source JavaScript library used for building user interfaces.
   - It follows a component-based architecture, allowing applications to be divided into reusable components.
   - It uses JSX to combine JavaScript and HTML-like syntax.
   - React supports dynamic user interfaces and efficient UI updates.
   - Created a React project using Vite and started its development server.

4. **Angular**
   - Angular is a TypeScript-based web application framework developed by Google.
   - It is used to build dynamic and structured web applications.
   - It supports components, services, routing, and dependency injection.
   - Angular CLI helps developers create, configure, and manage Angular projects.
   - Installed Angular CLI and created a new Angular practice project.

5. **MongoDB**
   - MongoDB is an open-source NoSQL document-oriented database.
   - It stores information in flexible BSON documents instead of traditional relational tables.
   - Data is organised into databases and collections.
   - It supports flexible data structures and is commonly used in modern web applications.
   - Installed MongoDB Community Server and MongoDB Compass for database management.

## 3. Installation and Practical Work

### A. Node.js and npm
- Installed Node.js and npm.
- Verified Node.js version: `v26.15.0`.
- Verified npm version: `11.21.3`.

### B. Express.js
- Created an Express practice project.
- Initialized the project using `npm init -y`.
- Installed Express.js (`v5.3.0`).
- Created a basic server using `server.js`.
- Successfully ran the server at `http://localhost:3000`.
- Verified the output in the browser.

### C. React.js
- Created a React project using Vite.
- Selected ESLint during project setup.
- Started the Vite development server.
- Development server displayed the local URL `http://localhost:5173`.

### D. Angular
- Installed Angular CLI globally.
- Created a new Angular project named `angular-practice`.
- Selected CSS as the stylesheet option.
- Disabled SSR and SSG.
- Skipped AI tool integration.

### E. MongoDB
- Downloaded and installed MongoDB Community Server.
- Installed MongoDB Compass for graphical database management.
- Opened MongoDB Compass.
- Verified the MongoDB Windows service using PowerShell.

## 4. Errors and Troubleshooting

1. **npm Command Execution Error**
   - While checking the npm version using `npm -v`, PowerShell displayed a security error because script execution was restricted by the system's execution policy.
   - The error occurred because PowerShell attempted to execute the `npm.ps1` script.
   - **Solution:** Used `npm.cmd -v` instead, which successfully displayed the installed npm version.

2. **Angular CLI Command Execution Error**
   - While checking the Angular CLI version using `ng version`, PowerShell blocked the execution of the `ng.ps1` script.
   - This was caused by the same PowerShell execution policy restriction.
   - **Solution:** Used `ng.cmd` instead of `ng` to execute Angular CLI commands.

3. **MongoDB Shell Command Not Recognised**
   - While checking MongoDB using `mongosh --version`, PowerShell displayed a command-not-recognised error.
   - This indicated that MongoDB Shell was not available through the system PATH or was not installed.
   - **Solution:** Verified the MongoDB Server service directly through PowerShell instead.

4. **MongoDB Server Verification**
   - Used the PowerShell command `Get-Service MongoDB` to check whether the MongoDB service was active.
   - The output displayed the service status as `Running`.
   - This confirmed that MongoDB Community Server was installed and running successfully.

## 5. Key Observations

- Node.js provides the runtime environment required to execute JavaScript outside the browser.
- Express.js makes backend server and API development easier.
- React and Angular provide different approaches to building interactive frontend applications.
- MongoDB uses a document-oriented structure to store application data.
- Command-line tools are useful for installing, configuring, and managing development environments.
- Troubleshooting is an important part of software development and environment setup.

## 6. Learning Outcome

Successfully explored and installed the basic tools required for Full Stack Development, including Node.js, Express.js, React.js, Angular, and MongoDB. Gained practical experience in project setup, running a basic backend server, starting frontend development servers, verifying database services, and resolving command execution errors.

---

**Day 01 Status:** Initial setup and installation completed.
