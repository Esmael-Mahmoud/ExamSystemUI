# 🖥️ Exam System UI

An **Angular 20** frontend for an online examination system. Students register, log in, take exams and view results. Teachers create and manage exams.

> Built as a team project during the **ITI Full Stack .NET** scholarship. The backend is in [ExamSystemAPI](https://github.com/Esmael-Mahmoud/ExamSystemAPI).

## 🌐 Live demo

- 🔗 [Frontend on GitHub Pages](https://ebrahimshabann.github.io/ExamSystemUI)
- 🔗 [API Swagger UI](https://exampro.runasp.net/swagger/index.html)

## 🚀 Features

- Student registration and login
- Exams with multiple question types
- Results summary after submission
- Teacher panel for creating and managing exams
- Integration with the ASP.NET Core Web API through JWT-authenticated HTTP calls

## 🛠️ Technologies

- **Angular 20** and **TypeScript**
- **RxJS** and reactive forms
- **Bootstrap** for styling
- **Hosting:** GitHub Pages (UI) and MonsterASP.NET (API)

## 🧑‍💻 Getting started

### Prerequisites

- Node.js 20 or later
- Angular CLI: `npm install -g @angular/cli`

### Run locally

```bash
git clone https://github.com/Esmael-Mahmoud/ExamSystemUI.git
cd ExamSystemUI
npm install
ng serve
```

Open http://localhost:4200. To use a local API instead of the hosted one, change the API base URL in the app's services.

### Build

```bash
ng build
```

The output is written to `dist/`.
