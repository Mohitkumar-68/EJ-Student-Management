# Student Management

A Spring Boot REST API for managing students and courses. It uses Java 21, Maven, Spring Data JPA, MySQL, and Spring Security.

## Requirements

- Java 21
- MySQL
- A MySQL database named `studentdb`

## Run locally

1. Create the database in MySQL:

   ```sql
   CREATE DATABASE studentdb;
   ```

2. Copy `.env.example` to `.env` and set your local MySQL username, MySQL password, and application login credentials. Keep `.env` private; it is ignored by Git.

3. Start the app from the project folder:

   ```bash
   # Windows
   .\mvnw.cmd spring-boot:run

   # macOS or Linux
   ./mvnw spring-boot:run
   ```

The server starts on `http://localhost:8081`. Hibernate is currently configured to update the schema automatically when the app starts.

## Push this project to GitHub

Create an empty repository on GitHub, then run these commands from this folder. Replace the URL with the repository URL GitHub gives you:

```bash
git add .
git status
git commit -m "Prepare student management project"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

Before committing, check `git status` and make sure `.env` is not listed. The committed `.env.example` contains placeholders only.
