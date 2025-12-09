# Digital Library

A simple digital library management system built with Spring Boot. This repository contains a backend API for managing books, authors, students, transactions (borrow/return), and admin users. It uses standard Spring layers (controllers, services, repositories) and is set up as a Maven project.

## Tech stack

- Java (JDK 11+ recommended)
- Spring Boot (Maven)
- Redis (configured in `configs/RedisConf.java`)
- (Optional) Security configuration in `configs/SecurityConf.java`

## Quick start (Windows / PowerShell)

1. Open PowerShell and change to the project root:

```powershell
cd "G:\Library Management Systrem\Digital-Library"
```

2. Build the project and run tests:

```powershell
# using the included Maven wrapper on Windows
.\mvnw.cmd clean package
.\mvnw.cmd test
```

3. Run the application (development):

```powershell
.\mvnw.cmd spring-boot:run
```

Or run the built jar:

```powershell
java -jar target\*.jar
```

The app will start on the default Spring Boot port (usually 8080) unless overridden in `application.properties`.

## Project structure (important folders)

- `src/main/java/com/example/minor_project1/`
  - `configs/` - Redis and security configuration classes
  - `controller/` - REST controllers (AdminController, BookController, StudentController, TransactionController)
  - `dtos/` - DTOs for requests and responses
  - `models/` - Entity classes (Admin, Book, Student, Transaction, etc.)
  - `repositories/` - Spring Data repositories
  - `services/` - Service layer implementations

## Controllers / Endpoints

- `AdminController` — admin user creation and management
- `BookController` — create/read/update/delete books and related queries
- `StudentController` — create/read/update/delete students
- `TransactionController` — create transactions (borrow/return), list transactions

(Inspect controller classes for exact endpoint paths and request/response shapes.)

## Configuration

- `src/main/resources/application.properties` — main configuration (DB, Redis, etc.)
- `configs/RedisConf.java` — Redis configuration
- `configs/SecurityConf.java` — security setup (JWT or other filters if implemented)

## Git / GitHub notes (push to your repo)

If you'd like to push this local repo to GitHub under your account, a minimal sequence (PowerShell) is:

```powershell
# set origin to your repo
git remote set-url origin https://github.com/<your-username>/Library-Management-System.git
# or add it if not present
git remote add origin https://github.com/<your-username>/Library-Management-System.git

# ensure branch name
git branch -M main

# commit if needed
git add .
git commit -m "Initial commit"    # only if you have changes to commit

# push (you will need to authenticate; use a PAT if asked for a password)
git push -u origin main
```

If you prefer, use the GitHub CLI to create and push in one command:

```powershell
# login first if not already authenticated
gh auth login
# create remote repo from this folder and push
gh repo create <your-username>/Library-Management-System --public --source=. --remote=origin --push
```

If you hit permission errors (403), ensure the authenticated GitHub user has access to the target repository or push to a repository you own. Use a Personal Access Token (PAT) for HTTPS authentication, or set up SSH keys.

## Tests

Run unit tests with:

```powershell
.\mvnw.cmd test
```

## Contributing

- Open issues or pull requests.
- Add clear commit messages and tests where appropriate.

## License

Add a LICENSE file if you want to make the project license explicit. Currently no license file is included.

---

If you want, I can:
- Add a `LICENSE` file (MIT/Apache/etc.)
- Add a `README` badge for build status or quick API docs
- Extract endpoint examples (sample curl/HTTPie requests) from the controllers

Tell me which of those (if any) you'd like next.
