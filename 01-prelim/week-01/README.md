# Week 1 – Development Environment, GitHub Repository and Web Architecture Diagram

## A. Student Information

| Field | Details |
|---|---|
| Student Name | [INSERT YOUR NAME] |
| Course and Section | BSIT – 3rd Year, [INSERT YOUR SECTION] |
| GitHub Username | [INSERT YOUR GITHUB USERNAME] |
| Subject | Web Systems and Technologies |
| Term | Prelim |
| Week | 1 |
| Activity Title | Development Environment, GitHub Repository and Web Architecture Diagram |

## B. Activity Objectives

- Set up and verify the tools needed for web application development.
- Create a GitHub repository named `WST-Lastname-Firstname` and organize it for the semester.
- Practice the basic Git workflow: status, add, commit, and push.
- Analyze an existing web application (Google Classroom) in terms of frontend, backend, database, and client-server communication.
- Design a conceptual web architecture diagram for a Task Management Web Service.
- Understand the three layers of a web application: Presentation, Application, and Data.
- Document my work clearly using Markdown.

## C. Installed Development Tools

> The tools below are required for this activity. I have **not yet** verified them. The status column will be updated after I run each command and capture screenshots.

| Tool | Purpose in web application development |
|---|---|
| **Visual Studio Code** | Code editor for writing PHP, JavaScript, HTML, CSS, and Markdown, with built-in Git support and a terminal. |
| **Google Chrome** | Browser for testing web applications; DevTools help inspect HTML, CSS, JavaScript, and network requests. |
| **Git** | Version control system that tracks changes to my files and lets me review or restore earlier versions. |
| **PHP** | Server-side programming language; Laravel is built on PHP. |
| **Composer** | Dependency manager for PHP; installs Laravel and other PHP packages. |
| **Node.js** | JavaScript runtime that runs JavaScript outside the browser and powers frontend build tools. |
| **NPM** | Package manager for Node.js; installs frontend libraries and tools. |
| **Postman** | Tool for sending HTTP requests to APIs and checking their responses. |
| **Draw.io** | Diagramming tool for architecture diagrams, flowcharts, and database designs. |

### Verification Table

| Development Tool | Verification Command | Status |
|---|---|---|
| Git | `git --version` | To be verified |
| PHP | `php --version` | To be verified |
| Composer | `composer --version` | To be verified |
| Node.js | `node --version` | To be verified |
| NPM | `npm --version` | To be verified |
| Postman | Manual verification | To be verified |

## D. Existing Web Application Analysis

I analyzed **Google Classroom**, a learning management web application used by teachers and students to manage classes, assignments, and grades.

- **Frontend:** class cards, a Stream for announcements, a Classwork page, assignment pages with a "Turn in" button, grades, and a calendar.
- **Backend (conceptual):** authentication, role-based permissions, class and assignment management, file handling, validation, grading, and notifications.
- **Database (conceptual):** users, classes, enrollments, posts, assignments, submissions, grades, and files.
- **Client-server communication:** the browser sends HTTPS requests and the server returns responses (usually JSON) with status codes.

This is based on observation and general web concepts, not on Google's internal code or architecture.

Full analysis: [web-application-analysis.md](web-application-analysis.md)

## E. Web Architecture Diagram and Explanation

![Task Management Web Service Architecture](web-architecture-diagram.png)

The diagram shows a conceptual three-layer architecture for a proposed **Task Management Web Service** where users can create, view, update, and delete tasks.

### Presentation Layer

This is the part the user directly sees and uses. It includes the **User/Client**, the **Web Browser** (such as Chrome), and the **Frontend Application** built with HTML, CSS, and JavaScript (or a framework like React or Vue). It displays the task list and forms, and sends the user's actions to the backend.

### Application Layer

This layer contains the system's logic. The **Laravel Backend Application** exposes **REST API** endpoints (for example `/api/tasks`). Requests arrive over **HTTP/HTTPS**. Laravel checks **authentication and validation**, applies **business logic** (such as rules for creating or completing a task), and talks to the database through Eloquent ORM. It then builds an API response, typically in JSON.

### Data Layer

This layer stores the data permanently in a relational database, **MySQL or PostgreSQL**. Tables such as users and tasks hold the **data storage**, and the application performs **CRUD operations** (Create, Read, Update, Delete) on them.

### Request and Response Flow

Numbers match the diagram.

1. The user interacts with the frontend.
2. The browser displays the frontend application.
3. The frontend sends an HTTP/HTTPS request.
4. Laravel receives the request through a REST API endpoint.
5. Laravel validates the request and applies business logic.
6. Laravel sends queries to the database (CRUD).
7. The database returns the requested information.
8. Laravel generates an API (JSON) response and sends it back over HTTP/HTTPS.
9. The frontend receives the response and displays it to the user.

## F. Learning Reflection

**1. What did you learn from this laboratory activity?**

I learned that setting up the development environment properly is the first real step before building anything. I also learned how a web application is divided into a frontend, a backend, and a database, and how they communicate through requests and responses. Drawing the architecture diagram helped me understand where each part belongs, instead of just memorizing the terms. I also practiced using Git and GitHub to organize and upload my work.

**2. Why is proper web architecture important in application development?**

A clear architecture makes an application easier to build, test, and fix. When the presentation, application logic, and data are separated, I can change one part, like the design of the frontend, without breaking the database. It also helps with teamwork because people can work on different layers at the same time. Good architecture also makes it easier to add security and to grow the application later.

**3. How can Git and GitHub help you in your future development projects?**

Git lets me save my progress in small steps, so I can go back if I make a mistake. GitHub keeps my work online as a backup and makes it easier to share my code with my instructor or classmates. In group projects, it will help us work on the same project without overwriting each other's files. It will also be useful for building a portfolio of my projects.

## G. Screenshots Documentation

Capture **your own** screenshots and save them in the [`screenshots/`](screenshots/) folder using these exact file names.

- [ ] `git-version.png` – terminal showing `git --version`
- [ ] `php-version.png` – terminal showing `php --version`
- [ ] `composer-version.png` – terminal showing `composer --version`
- [ ] `node-version.png` – terminal showing `node --version`
- [ ] `npm-version.png` – terminal showing `npm --version`
- [ ] `postman-verification.png` – Postman opened and a successful test request/response visible
- [ ] `vscode-verification.png` – Visual Studio Code showing this repository folder open in the Explorer panel

Once captured, these images can be embedded like this:

```markdown
![Git version](screenshots/git-version.png)
```

Tips: show the full command and its output, keep the screenshot readable, and do not include passwords, tokens, or other personal information.

## H. GitHub Repository

The repository is named `WST-Lastname-Firstname` and is organized by term and week:

```text
WST-Lastname-Firstname/
├── README.md              (main overview of the repository)
└── 01-prelim/
    └── week-01/           (this activity)
```

Throughout the semester, I will add each new activity in its own folder (for example `week-02`), each with its own README, files, and screenshots. I will commit and push after finishing each activity, using clear commit messages, so my instructor can see my progress over time.

**Repository link:** [INSERT YOUR GITHUB REPOSITORY LINK AFTER CREATING IT]
