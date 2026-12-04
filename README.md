# Playwright Test Automation Framework

![Playwright Tests](https://github.com/maxmaxim6/playwright-test-automation/actions/workflows/playwright.yml/badge.svg)

End-to-end test automation for a login flow, built with **Playwright (JavaScript)**. The suite runs locally, in Docker,
and on every push through GitHub Actions; a Jenkins pipeline definition is included.

The app under test is a small login page bundled in `app/`, so the project runs anywhere with no external
dependencies. The focus is the framework: **Page Object Model**, **fixtures**, separated test data, and CI reporting.

**10 tests** in 4 suites: smoke, negative, validation, and session (login/logout). One negative test deliberately
documents a defect in the app (any email is accepted with the right password), the way a real bug would be pinned
down before a fix.

---

# Tech Stack

* JavaScript
* Playwright
* HTML / Vanilla JS
* Node.js
* Docker
* GitHub Actions
* Jenkins (pipeline example)

---

# Features Covered

This project demonstrates several important automation concepts:

* End-to-End UI testing
* Page Object Model (POM)
* Playwright Fixtures
* Test Data Management
* Smoke Tests
* Negative Tests
* Validation Tests
* Session Tests (Login / Logout)
* HTML & JUnit Test Reports
* Local Web Server for test environment
* Dockerized test execution environment
* CI pipeline example (GitHub Actions)

---

# Project Structure

```
playwright-test-automation/
│
├─ app
│   ├─ login.html
│   └─ login.js
│
├─ pages
│   └─ login.page.js
│
├─ tests
│   ├─ fixtures.js
│   ├─ login.smoke.spec.js
│   ├─ login.negative.spec.js
│   ├─ login.validation.spec.js
│   └─ login.session.spec.js
│
├─ test-data
│   └─ users.js
│
├─ .github/workflows
│   └─ playwright.yml
│
├─ Dockerfile
├─ .dockerignore
│
├─ playwright.config.js
├─ Jenkinsfile
├─ package.json
├─ package-lock.json
└─ README.md
```

---

# Test Scenarios

### Smoke Tests

* Login page loads successfully
* Required UI elements are visible
* Successful login

### Negative Tests

* Login with wrong password
* Login with unexpected email

### Validation Tests

* Empty email
* Invalid email format
* Empty password
* Both fields empty
* Email trimming with spaces

### Session Tests

* Login and logout flow

---

# How to Run the Project

Install dependencies:

```
npm install
```

Install Playwright browsers:

```
npx playwright install
```

Run tests:

```
npx playwright test
```

Open the HTML report:

```
npx playwright show-report
```

---

# Run Tests with Docker

Build the Docker image:

```
docker build -t playwright-tests .
```

Run the tests inside the container:

```
docker run playwright-tests
```

Running the tests with Docker ensures the project runs in a **consistent and isolated environment**, independent of the local machine configuration.

---

# Automation Design Highlights

### Page Object Model

All UI interactions are handled in:

```
pages/login.page.js
```

This keeps test logic clean and maintainable.

---

### Fixtures

A custom Playwright fixture is used to provide a ready-to-use `loginPage` object for each test.

```
tests/fixtures.js
```

---

### Test Data

Test data is separated from test logic.

```
test-data/users.js
```

This allows easier maintenance and scalability.

---

# CI Integration

The project includes a GitHub Actions workflow that automatically runs Playwright tests on push.

```
.github/workflows/playwright.yml
```

---

# Example Report

Playwright generates a rich HTML report for test execution results.

Run:

```
npx playwright show-report
```

---

# Author

Maxim Raykher | [LinkedIn](https://www.linkedin.com/in/max-raykher-999856191/)
