# DAY 01 – FULL STACK DEVELOPMENT

**Date:** 14 December 2026

## 1. Aim / Objective

To study the basic concepts of Full Stack Development technologies, understand their applications, and set up the required development environment by installing the necessary tools.

## 2. Technologies Studied

### 1. Node.js
Node.js is a JavaScript runtime environment that allows JavaScript code to execute outside the browser. It is mainly used for server-side development.

### 2. Express.js
Express.js is a web application framework for Node.js. It simplifies backend development and helps create web servers and REST APIs.

### 3. React.js
React.js is a JavaScript library used to develop interactive and reusable user interfaces.

### 4. Angular
Angular is a frontend web development framework used to build dynamic and structured web applications.

### 5. MongoDB
MongoDB is a NoSQL database that stores information in flexible, document-oriented formats.

## 3. Practical Work Performed

- Studied the purpose and applications of the five technologies.
- Installed Node.js on the Windows system.
- Verified Node.js installation using the terminal.
- Checked the npm installation.
- Encountered and troubleshot a PowerShell execution policy issue.

## 4. System Configuration

| Component | Version / Details |
|---|---|
| Operating System | Windows |
| Code Editor | Visual Studio Code |
| Node.js | v26.15.0 |
| npm | 11.21.3 |
| Terminal | PowerShell |

## 5. Observation

During the installation process, Node.js was installed successfully. However, when executing the npm command in PowerShell, an execution policy error occurred.

The error was related to PowerShell blocking the execution of the npm.ps1 script.

## 6. Troubleshooting

**Problem:** npm command was not executing in PowerShell.

**Error:** Running scripts is disabled on this system.

**Cause:** PowerShell execution policy restrictions.

**Solution:** Executed `npm.cmd -v` instead of `npm -v`.

**Result:** Successfully obtained npm version 11.21.3.

## 7. Learning Outcome

- Understood the basic roles of Node.js, Express.js, React.js, Angular and MongoDB.
- Learned how to install and verify Node.js.
- Understood the role of npm in managing JavaScript packages.
- Gained practical experience in identifying and resolving a terminal-related issue.

## 8. Further Work

- Install and configure Express.js.
- Set up a React development environment.
- Install Angular CLI.
- Install MongoDB.
- Perform basic practical exercises using these technologies.

**Day 01 Status:** In Progress
