
# Python CI Pipeline

[![Python CI](https://github.com/furqaan7787/github-actions-ci-pipeline/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/furqaan7787/github-actions-ci-pipeline/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.11-blue)
![License](https://img.shields.io/badge/License-MIT-green.svg)

---

## Project Overview

Python CI Pipeline is a simple Python-based project designed to demonstrate Continuous Integration (CI) using GitHub Actions.

The project contains basic mathematical operations such as addition and multiplication. It uses automated testing with Pytest and code quality checks with Flake8.

GitHub Actions automatically executes the CI workflow whenever code is pushed to the main branch or a Pull Request is created targeting main.

The primary objective is to ensure code quality, detect errors early, and maintain reliable software development practices.

---

## Key Features

- **Mathematical Operations:** Supports addition and multiplication using Python functions.
- **Automated Testing:** Uses Pytest to execute unit tests and verify application functionality.
- **Code Quality Checks:** Uses Flake8 to identify Python coding style issues.
- **Automated CI Pipeline:** GitHub Actions automatically runs quality checks and tests.
- **Pull Request Validation:** Validates code changes before they are merged into the main branch.
- **Dependency Management:** Uses requirements.txt to manage Python dependencies.
- **Dependency Caching:** Uses GitHub Actions caching to speed up workflow execution.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.11 | Programming language |
| Pytest | Automated unit testing |
| Flake8 | Python code linting |
| Git | Version control |
| GitHub | Source code hosting and collaboration |
| GitHub Actions | Continuous Integration automation |
| Ubuntu Latest | CI workflow execution environment |

---

## Architecture Overview

The project follows a simple Continuous Integration architecture.

1. **Source Code:** The application logic is maintained in `app.py`.
2. **Test Suite:** The `test_app.py` file contains unit tests written using Pytest.
3. **Dependencies:** The `requirements.txt` file defines the required Python packages.
4. **CI Workflow:** The `.github/workflows/ci.yml` file defines the automated pipeline.
5. **Code Quality:** Flake8 checks the source code for style and quality issues.
6. **Automated Testing:** Pytest executes unit tests to validate application functionality.

### System Architecture Diagram

```text
Developer
   |
   v
GitHub Repository
   |
   v
GitHub Actions Trigger
   |
   v
Build Job (Ubuntu)
   |
   v
Python 3.11 Setup
   |
   v
Install Dependencies
   |
   v
Flake8 Linting
   |
   v
Pytest Testing
   |
   v
CI Result (Pass / Fail)
```

---

## Prerequisites

Before setting up the project, ensure the following tools are installed:

| Requirement | Description |
|---|---|
| Python 3.11 | Required Python runtime |
| pip | Python package installer |
| Git | Version control system |
| GitHub Account | Required to access and contribute to the repository |

### Verify Installation

Check the installed versions using:

```bash
python --version
pip --version
git --version
```

---

## Installation

Follow these steps to download and set up the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/furqaan7787/github-actions-ci-pipeline.git
```

### 2. Navigate to the Project Directory

```bash
cd github-actions-ci-pipeline
```

### 3. Create a Python Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

**Windows (Git Bash):**

```bash
source venv/Scripts/activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 5. Install Dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

---

## Usage

The project provides basic mathematical operations through Python functions.

### Addition

```python
from app import add

result = add(2, 3)
print(result)

# Output: 5
```

### Multiplication

```python
from app import multiply

result = multiply(2, 3)
print(result)

# Output: 6
```

### Using Both Functions

```python
from app import add, multiply

print(add(10, 5))       # Output: 15
print(multiply(10, 5))  # Output: 50
```

---

## Testing

This project uses Pytest to perform automated unit testing.

### Run Tests Locally

Execute the following command:

```bash
pytest
```

Pytest discovers and executes the test cases defined in `test_app.py`.

### Run Code Quality Checks

Use Flake8 to check Python code quality:

```bash
flake8 .
```

### Expected Test Results

The project contains two unit tests:

- `test_add()` – Verifies the addition function.
- `test_multiply()` – Verifies the multiplication function.

Both tests should pass when the application works correctly.

---

## Continuous Integration (CI)

This project uses GitHub Actions to automate code quality checks and unit testing.

### Workflow Triggers

The CI workflow runs on:

- Push events targeting the `main` branch.
- Pull Requests targeting the `main` branch.

### CI Pipeline Execution

The workflow performs the following steps:

1. Checks out the repository.
2. Sets up Python 3.11.
3. Caches pip dependencies.
4. Installs dependencies from `requirements.txt`.
5. Runs Flake8 for code quality checks.
6. Runs Pytest to execute unit tests.

### Workflow Configuration

The GitHub Actions workflow is defined in:

`.github/workflows/ci.yml`

The workflow runs on an Ubuntu virtual machine using GitHub-hosted runners.

A successful workflow indicates that the configured linting and testing steps completed successfully.

---

## Contributing

Contributions are welcome! Follow the steps below to contribute to this project.

### Contribution Process

1. Fork the repository.
2. Clone your fork to your local machine.
3. Create a new feature branch.

```bash
git checkout -b feature/your-feature-name
```

4. Make your code changes.
5. Install the project dependencies.

```bash
pip install -r requirements.txt
```

6. Run the automated tests.

```bash
pytest
```

7. Run code quality checks.

```bash
flake8 .
```

8. Commit your changes with a meaningful commit message.

```bash
git add .
git commit -m "Add meaningful description"
```

9. Push your feature branch to GitHub.

```bash
git push origin feature/your-feature-name
```

10. Open a Pull Request targeting the `main` branch.

### Contribution Guidelines

- Write clean and readable Python code.
- Follow PEP 8 coding standards.
- Add or update tests when changing functionality.
- Ensure all automated checks pass.
- Provide clear descriptions in Pull Requests.

---

## Code of Conduct

All contributors are expected to maintain a respectful, inclusive, and professional environment.

Please follow these principles:

- Be respectful and considerate.
- Welcome different opinions and perspectives.
- Provide constructive feedback.
- Avoid harassment, discrimination, and abusive behaviour.
- Focus on collaboration and professional communication.

For detailed community standards, refer to the [Contributor Covenant Code of Conduct](https://www.contributor-covenant.org/version/2/1/code_of_conduct/).

**Note:** The project maintainers should add an adopted `CODE_OF_CONDUCT.md` file to the repository.

---

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

## Support

For questions, suggestions, or issues, please open an issue in the GitHub repository.
