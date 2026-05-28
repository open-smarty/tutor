# TutorRepo — A Repo-Based Self-Paced Learning System

A course repo factory. Teachers use Claude Code to generate a complete course from a description. Students open one folder in VS Code and learn through `index.html`.

## Quick start

1. Install [VS Code](https://code.visualstudio.com/) and [Claude Code](https://claude.ai/code)
2. Clone or download this repo and open the folder in VS Code
3. Open the Claude Code terminal and type:
   ```
   Set up this repo
   ```
   Claude Code runs `npm run setup`, installs dependencies and VS Code extensions, then tells you what to do next.

---

## For Teachers

### What you need

- [VS Code](https://code.visualstudio.com/)
- [Claude Code](https://claude.ai/code) with an active subscription — **required**. Claude Code does the heavy lifting: generating lessons, exercises, quizzes, tests, and the full course structure from your description.

### What this is

You fill in a course description. Claude Code builds the course. You zip the folder. Students learn.

### Steps

1. Clone or download this base repo
2. Open the folder in VS Code
3. Install recommended extensions when prompted
4. Fill in `_teacher/course-description.md` — describe your course
5. Fill in `_teacher/requirements.md` — list what students need to learn
6. Open the Claude Code terminal and run:

   ```
   Use the course description and requirements to create a complete self-paced course.
   ```

7. Review and edit the generated content
8. Test by opening `index.html` with Live Server
9. Zip the folder and share with students

### Key files you fill in

| File | Purpose |
|------|---------|
| `_teacher/course-description.md` | What the course is about |
| `_teacher/requirements.md` | Learning outcomes and prerequisites |
| `_teacher/grading-policy.md` | How assessments are graded |
| `_course/course.json` | Course structure (Claude generates this) |

---

## For Students

### What you need

- [VS Code](https://code.visualstudio.com/) — required
- The course folder (zip file from your teacher)
- [Claude Code](https://claude.ai/code) — optional, but recommended. If you have it, you can ask for better explanations at any point.

### Steps

1. Unzip the course folder
2. Open the folder in VS Code: `File → Open Folder`
3. Install extensions when VS Code prompts you (click "Install All")
4. Open `index.html` using **Live Server** (right-click → "Open with Live Server")
5. Start learning

### If you are confused

If you have Claude Code, open the terminal in VS Code and ask:

```
I don't understand [concept] in lesson [name]. Can you explain it differently?
```

Claude Code will explain the concept and save a clarification note into the course. **That note will appear inside `index.html` under the lesson for all students to see.** You do not need Claude Code to read clarifications — they are part of the course.

### Submitting your work

When you complete quizzes and tasks, the course tracks your progress locally. If your teacher has set up submission, click **Submit** in the course interface.

---

## How the folder is organized

```
course-folder/
├── index.html          ← Student entry point (open this)
├── README.md           ← This file
├── CLAUDE.md           ← AI tutor instructions
│
├── _course/            ← Lesson content
│   ├── course.json
│   ├── lessons/
│   └── clarifications/
│
├── _assessments/       ← Quizzes, tasks, rubrics
├── _tools/             ← Grader, exporter, API client
├── _assets/            ← Images, datasets, diagrams
└── _teacher/           ← Teacher-only setup files
```

Everything the student needs is accessible through `index.html`. The underscored folders keep the structure clean.

---

## Running tools

```bash
npm install          # Install dependencies (first time only)
npm start            # Start live preview server
npm run check        # Run lesson checks
npm run progress     # Show progress summary
npm run export       # Package course for distribution
```

---

## Design principles

1. **Teacher requires Claude Code** — it generates and maintains the entire course
2. **Student only needs VS Code** — the course is static HTML that works from a zip
3. **Claude Code is optional for students** — but enables asking for better explanations
4. **Clarifications are woven into the course** — not scattered in chat, linked and visible to all students in `index.html`
5. Every lesson: explain → example → exercise → check → reflect
