<div align="center">

# 🎓 EduTrack

A lightweight school-management dashboard for organizing student and academic records.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=222)

</div>

## Features

- Student records and archive
- Assignments, quizzes, and exams
- Grade monitoring
- Login and sign-up screens
- Dashboard navigation between sections

## How it works

The application uses HTML, CSS, and vanilla JavaScript with JSON data. Routing and demo session state are handled in the browser, including localStorage. This is a front-end prototype; it does not currently provide server-side authentication or a production database.

## Run locally

The project needs a local web server because it loads multiple pages and JSON data. From the repository folder, run:

```bash
npx serve .
```

Then open the local address printed by the server. If you use the optional JSON Server data workflow, start it separately with `npx json-server --watch json/db.json --port 3000`.

## Main folders

- `pages/` — dashboard, student, assignment, exam, grade, archive, and account pages
- `css/` — page and shared styles
- `js/` — routing and interface behavior
- `json/` — sample application data

## Live Demo

[Open the live demo](https://ramakhaldoun.github.io/EduTrack/)
