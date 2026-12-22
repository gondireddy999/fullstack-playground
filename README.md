# Full Stack Development Playground

### St. Fransis College | Learn by building

Welcome to **Full Stack Development Playground**, a hands-on learning repository for students beginning their journey into modern web development.

**Our goal:** Learn how the web works, build interactive interfaces, develop APIs, work with databases, and deploy one complete application.

> **9 modules · 4 phases · 60 learning hours · 1 finished app**

[Repository](https://github.com/gondireddy999/fullstack-playground)

## Learning roadmap

| # | Module | Duration | What you'll build or practice |
|---|---|---:|---|
| 1 | Web Development Fundamentals | 2 hrs | Explore HTML, URI/URL, HTTP, browsers, and servers |
| 2 | HTML5 | 5 hrs | Semantic pages, forms, tables, and accessibility |
| 3 | CSS3 & Responsive Design | 7 hrs | Layouts with Flexbox, Grid, and media queries |
| 4 | JavaScript | 10 hrs | DOM events, validation, fetch, and async programming |
| 5 | React.js | 9 hrs | Components, props, state, forms, and routing |
| 6 | Node.js & Express | 8 hrs | REST APIs, middleware, and error handling |
| 7 | MySQL & MongoDB | 7 hrs | Data models, CRUD operations, and queries |
| 8 | Git, GitHub & Deploy | 4 hrs | Version control, pull requests, and deployment |
| 9 | Mini Project | 8 hrs | Integrate, test, and demonstrate a full-stack app |
| | **Total** | **60 hrs** | |

### Four learning phases

| Phase | Modules | Hours | Milestone |
|---|---|---:|---|
| **Foundation** | 1–3 | 14 | Build a responsive static website |
| **Frontend** | 4–5 | 19 | Build an interactive React interface |
| **Backend & Data** | 6–7 | 15 | Create a REST API backed by a database |
| **Ship It** | 8–9 | 12 | Version, deploy, and present the finished app |

## How the web works: your first lab

Start with three core concepts:

- **HTML (HyperText Markup Language):** Structures the content of a page.
- **URI (Uniform Resource Identifier):** Identifies a resource. A URL is a kind of URI that describes its location and access scheme.
- **HTTP (Hypertext Transfer Protocol):** Defines request/response communication between clients and servers.

Example flow:

1. A student enters `https://example.com/courses/html` in a browser.
2. The browser identifies the URL's scheme, host, and path.
3. The browser sends an HTTP `GET` request to the server.
4. The server returns an HTTP response, such as `200 OK`, with page content.
5. The browser parses HTML, applies CSS, and executes JavaScript.

**Try it:** Use the [interactive HTML, URI, and HTTP demo](#suggested-repository-structure) as the first classroom exercise. Change headings, decode a URL, and compare simulated `GET`, `POST`, `DELETE`, and `404` responses.

## Prerequisites

- A laptop with a modern browser (Chrome, Edge, or Firefox)
- [Visual Studio Code](https://code.visualstudio.com/)
- [Git](https://git-scm.com/)
- [Node.js](https://nodejs.org/) (current LTS release recommended for JavaScript and backend modules)
- Curiosity and willingness to experiment

MySQL, MongoDB, and deployment accounts can be set up when those modules begin.

## Getting started

```bash
git clone https://github.com/gondireddy999/fullstack-playground.git
cd fullstack-playground
code .
```

For a standalone HTML exercise, open its `.html` file directly in your browser. For a Node.js or React exercise, follow the instructions in that module's directory. A typical JavaScript project uses:

```bash
npm install
npm run dev
```

> Run these npm commands only in a directory that contains a `package.json` with a `dev` script.

## Suggested repository structure

The following is a **recommended organization**, not a verified listing of the repository's current files.

```text
fullstack-playground/
├── README.md
├── 01-web-fundamentals/
│   └── interactive-web-lab.html
├── 02-html5/
├── 03-css-responsive/
├── 04-javascript/
├── 05-react/
├── 06-node-express/
├── 07-databases/
├── 08-git-deployment/
└── 09-mini-project/
    ├── client/
    ├── server/
    └── README.md
```

Keep each module self-contained with its own examples, exercises, and setup notes. The `interactive-web-lab.html` file represents the introductory classroom demo and should be added to the repository if it is not already present.

## Module-by-module activities

### 01. Web Development Fundamentals (2 hrs)
- Explain client, server, browser, DNS, and request/response flow.
- Identify HTML, URI, and HTTP in a real browsing scenario.
- Inspect a request and response using browser DevTools → Network.
- **Challenge:** Explain why a missing page might return `404 Not Found`.

### 02. HTML5 (5 hrs)
- Practice headings, paragraphs, links, images, lists, and tables.
- Use semantic elements such as `header`, `main`, `section`, and `footer`.
- Build a student registration form with labels and validation attributes.
- **Deliverable:** Accessible college information page.

### 03. CSS3 & Responsive Design (7 hrs)
- Learn selectors, the box model, spacing, colors, and typography.
- Build layouts using Flexbox and CSS Grid.
- Adapt the page for mobile and desktop screens.
- **Deliverable:** Responsive college landing page.

### 04. JavaScript (10 hrs)
- Work with variables, functions, arrays, objects, and conditions.
- Update the DOM and respond to user events.
- Learn promises, `async`/`await`, JSON, and `fetch`.
- **Deliverable:** Interactive student task tracker.

### 05. React.js (9 hrs)
- Create reusable components and pass props.
- Manage state and forms with hooks.
- Fetch and display API data; add client-side navigation.
- **Deliverable:** Student dashboard UI.

### 06. Node.js & Express (8 hrs)
- Create an Express application and REST endpoints.
- Practice routing, middleware, validation, and error handling.
- Use HTTP status codes appropriately.
- **Deliverable:** Student management CRUD API.

### 07. MySQL & MongoDB (7 hrs)
- Compare relational and document data models.
- Design student/course records and practice CRUD queries.
- Connect an Express API to **one chosen database** for the mini project.
- **Deliverable:** Persistent data layer.

### 08. Git, GitHub & Deploy (4 hrs)
- Practice `clone`, `branch`, `add`, `commit`, `push`, and pull requests.
- Learn `.gitignore`, environment variables, and deployment basics.
- Deploy the frontend and backend to suitable hosting services.
- **Deliverable:** Public demo URL and documented setup steps.

### 09. Mini Project (8 hrs)
- Combine frontend, backend, and database skills.
- Test key workflows, handle failures, and prepare a demo.
- **Deliverable:** One finished full-stack application.

## Suggested capstone: Student Course Portal

Build a small application where students can:

- Browse available courses
- Register for a course
- View their enrollments
- Update or cancel an enrollment

**Suggested stack:** React + Node.js + Express + MySQL **or** MongoDB.

### Example REST API

| Method | Endpoint | Purpose | Typical success status |
|---|---|---|---|
| `GET` | `/api/courses` | List courses | `200 OK` |
| `GET` | `/api/courses/:id` | View a course | `200 OK` |
| `POST` | `/api/enrollments` | Create enrollment | `201 Created` |
| `GET` | `/api/enrollments` | List enrollments | `200 OK` |
| `DELETE` | `/api/enrollments/:id` | Cancel enrollment | `204 No Content` |

These endpoints are **proposed project requirements**, not confirmed existing APIs.

### Definition of done

- [ ] Responsive and accessible interface
- [ ] Functional CRUD operations
- [ ] Input validation and clear error messages
- [ ] Database persistence
- [ ] No credentials committed to Git
- [ ] Documented local setup and environment variables
- [ ] At least one test for a critical API workflow
- [ ] Working deployment or reproducible local demo
- [ ] Screenshots and a short project walkthrough

## Student workflow

1. Read the module's learning objectives.
2. Run the starter example.
3. Modify the code and observe what changes.
4. Complete the challenge without copying the solution.
5. Commit your work with a descriptive message.
6. Share a demo or pull request for feedback.

Example:

```bash
git checkout -b feature/student-form
git add .
git commit -m "feat: add student registration form"
git push -u origin feature/student-form
```

## Collaboration guidelines

- Keep changes focused and use descriptive commit messages.
- Include steps to test your changes in pull requests.
- Never commit `.env`, passwords, API keys, or database credentials.
- Use sample data rather than real student personal information.
- Respect others' contributions and provide constructive code-review feedback.

## Useful references

- [MDN Web Docs](https://developer.mozilla.org/)
- [HTML Living Standard](https://html.spec.whatwg.org/)
- [HTTP Semantics (RFC 9110)](https://www.rfc-editor.org/rfc/rfc9110)
- [React documentation](https://react.dev/)
- [Node.js documentation](https://nodejs.org/en/learn)
- [Express documentation](https://expressjs.com/)
- [Git documentation](https://git-scm.com/doc)

## License

Check the repository's `LICENSE` file for applicable terms. If none exists, add an explicit license before inviting external reuse.

---

**Start small. Experiment often. Build something real.**
