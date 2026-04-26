# 📘 Team Handbook & Developer Guide

Welcome to the project! Since there are multiple moving parts (Microservices, Docker, Frontend, Backend), this document is our source of truth. If you are stuck, check here first.

---

## 🏗️ 1. Our Tech Stack

We are building a Microservices architecture. Here is what we are using and why:

* **Backend Framework:** **NestJS**. It uses TypeScript and enforces strict architecture. We use it to build our microservices (Gateway, Auth, User, Catalog).
* **Frontend:** **SvelteKit**. A lightweight, extremely fast UI framework. 
* **Database:** **PostgreSQL**. A relational database for storing users and video metadata.
* **Message Broker:** **RabbitMQ**. How our microservices talk to each other in the background (e.g., Auth telling User a new account was created).
* **Storage:** **MinIO**. A local, S3-compatible object storage for saving video files and avatars.
* **Containerization:** **Docker**. We use `docker-compose` to spin up the DB, RabbitMQ, and MinIO locally without installing them directly on our computers.

---

## 🚦 2. GitHub Best Practices (The Golden Rules)

To keep our code clean and avoid breaking the app, follow these rules:

1. **The `main` branch is sacred.** Never commit code directly to `main`. 
2. **Always branch off `main`.** When you start a task, pull the latest `main` branch, then create a new branch.
   * *Format:* `feat/your-feature` or `bug/your-bugfix`.
   * *Example:* `git checkout -b feat/user-login`
3. **Commit often, write clear messages.**
   * *Format:* `type: description`
   * *Example:* `feat: add password hashing to auth service`
4. **Never merge your own code.** Always open a Pull Request (PR) and ask a teammate to approve it.



---

## 📋 3. How We Use GitHub Projects

We use a Kanban board to track who is doing what. 

* **Issue = The Task.** (e.g., "Create Login Endpoint"). If you find a bug or have an idea, make an Issue first.
* **Pull Request (PR) = The Code.** This is your actual work to solve the Issue.

### The Board Columns:
* **Backlog:** Ideas and tasks we haven't started.
* **To Do:** Tasks prioritized for this week.
* **In Progress:** You are currently writing code for this. (Assign yourself to the issue!)
* **In Review:** You opened a PR and need a teammate to check it.
* **Done:** Code is merged to `main`.

**Crucial Step:** When you open a PR, type `Closes #123` (replace 123 with your Issue number) in the PR description. GitHub will automatically link them and close the issue when the PR merges.

---

## ❓ 4. Frequently Asked Questions (FAQ)

### Git & GitHub FAQ
**Q: I made a PR, but it says "Merge Conflict." What do I do?**
> **A:** This means someone else changed the same lines of code as you while you were working. You need to pull their changes into your branch and manually choose which code to keep before merging. Let the team know in Slack if you need help resolving it.

**Q: Do I need to create a new branch for every single tiny change?**
> **A:** If it's a completely different task, yes. Keeping branches small makes PR reviews much faster.

### Docker & Infrastructure FAQ
**Q: How do I start the databases and infrastructure?**
> **A:** Open your terminal in the root folder and run: `docker compose up -d`. This starts Postgres, MinIO, and RabbitMQ in the background.

**Q: I broke my local database and want to start completely fresh. How?**
> **A:** Run `docker compose down -v`. **Warning:** The `-v` flag deletes all your database volumes. Your data will be permanently wiped, but it gives you a clean slate on the next startup.

**Q: Why is my NestJS app crashing saying "Port 5432 is already in use"?**
> **A:** You likely have another instance of PostgreSQL installed directly on your computer. You need to stop that local service so Docker can use port 5432.

### NestJS & SvelteKit FAQ
**Q: I created a new NestJS Service, but the app says it can't resolve its dependencies.**
> **A:** Did you add your new Service to the `providers` array in your `[Name].module.ts` file? NestJS uses Dependency Injection and needs to know the file exists.

**Q: How do the SvelteKit frontend and NestJS backend talk to each other locally?**
> **A:** SvelteKit will make HTTP requests to the **API Gateway** port (e.g., `http://localhost:3000`). The Gateway will then route that request to the correct microservice.

---