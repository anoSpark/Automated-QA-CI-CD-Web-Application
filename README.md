
# Automated QA & CI/CD Web Application

A Django user authentication web application paired with an automated unit and functional testing suite and a CI/CD pipeline configuration to prevent regressions prior to deployment.

## Tech Stack
* **Backend:** Python 3.13, Django
* **Database:** SQLite
* **Testing & CI/CD:** Django Test Framework (`unittest`), GitLab CI/CD (`.gitlab-ci.yml`)

## Key Features
* **User Authentication Flows:** Includes user registration (`signup`), login, logout, and protected authenticated views (`home`).
* **Automated Test Suite (`app1/tests.py`):** Validates core authentication workflows, including successful logins, invalid credentials, and authenticated page access.
* **CI/CD Pipeline (`.gitlab-ci.yml`):** Automatically builds the Python environment, installs dependencies from `requirements.txt`, and runs verbose unit tests on every commit.

## Local Setup

### Prerequisites
* Python 3.10+
* `pip`

### Installation
1. Clone the repository:
   git clone [https://github.com/anoSpark/Automated-QA-CI-CD-Web-Application.git](https://github.com/anoSpark/Automated-QA-CI-CD-Web-Application.git)
   cd Automated-QA-CI-CD-Web-Application

2. Install dependencies:
   pip install -r requirements.txt

3. Apply database migrations and start the development server:
   python manage.py migrate
   python manage.py runserver

4. Open http://127.0.0.1:8000 in your browser.

5. To run automated tests:
   python manage.py test app1.tests --verbosity 2
