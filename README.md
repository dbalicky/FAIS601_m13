# Setup

## Create project directory and clone project

### Create and access directory for assignment 13

```bash
mkdir a13

cd a13/
```

### Clone Module 12 github repo and copy files to project

```bash
git clone git@github.com:kaw393939/module13_is601.git .
```

**Check all files in directory**

```bash
dbalicky@DB-PC:~/FA_is601_projects/a13$ ls -la
```

**Remove .git to set up new git repo**

```bash
rm -rf .git
```

### Open project directory in VSCode

```bash
code .
```

## Set up venv and github repo

### Set python version to 3.11.15

```bash
pyenv local 3.11.15
```

**Add .python-version to gitignore file**

### Create and activate venv

```bash
python3 -m venv venv

source venv/bin/activate
```

### Initialize git repo and set remote github repo

```bash
git init

git remote add origin git@github.com:dbalicky/FAIS601_m13.git
# or git remote set-url origin git@github.com:dbalicky/FAIS601_m13.git
```

### Initial commit and push

```bash
git add .

git commit -m 'Initial commit'

git push -u origin main
```

# Establish Working CI pipeline

## Update versions in test.yml

### Set Ubuntu version

```yml
runs-on: ubuntu-24.04
```

### Set Postgres version

```yml
image: postgres:17
```

### Set python-version

```yml
python-version: '3.11.15'
```

## Install and Verify Dependencies

### Install project dependencies

```bash
# Update pip with python -m pip install --upgrade pip
pip install -r requirements.txt
```

### Verify dependency compatibility

```bash
pip check
```

### Check for outdated dependencies

```bash
pip list --outdated
```

**Output:**

```txt
Package            Version   Latest     Type
------------------ --------- ---------- -----
annotated-types    0.7.0     0.8.0      wheel
anyio              4.8.0     4.16.0     wheel
certifi            2025.1.31 2026.11.20 wheel
cffi               1.17.1    2.1.1      wheel
charset-normalizer 3.4.1     3.5.3      wheel
click              8.1.8     8.5.1      wheel
coverage           7.6.11    7.18.0     wheel
cryptography       44.0.0    51.0.0     wheel
dnspython          2.7.0     2.9.2      wheel
ecdsa              0.19.0    0.19.2     wheel
email_validator    2.2.0     2.4.0      wheel
exceptiongroup     1.2.2     1.3.2      wheel
Faker              36.1.0    40.63.0    wheel
fastapi            0.115.8   0.165.0    wheel
greenlet           3.1.1     3.5.6      wheel
h11                0.14.0    0.16.0     wheel
httpcore           1.0.7     1.0.9      wheel
httpx              0.28.1    0.29.0     wheel
idna               3.10      3.20       wheel
iniconfig          2.0.0     2.3.1      wheel
Jinja2             3.1.5     3.1.6      wheel
MarkupSafe         3.0.2     3.0.4      wheel
packaging          24.2      26.4       wheel
passlib            1.7.4     1.9.5      wheel
playwright         1.50.0    1.65.3     wheel
pluggy             1.5.0     1.7.0      wheel
psycopg2-binary    2.9.10    2.9.13     wheel
pyasn1             0.6.1     0.6.5      wheel
pycparser          2.22      3.12       wheel
pydantic           2.10.6    2.14.4     wheel
pydantic_core      2.27.2    2.50.5     wheel
pydantic-settings  2.7.1     2.16.3     wheel
pyee               12.1.1    13.0.1     wheel
pytest             8.3.4     9.2.0      wheel
pytest-cov         6.0.0     7.1.0      wheel
python-dotenv      1.0.1     1.2.4      wheel
python-jose        3.3.0     3.5.0      wheel
python-multipart   0.0.20    0.0.34     wheel
requests           2.32.3    2.34.2     wheel
rsa                4.9       4.9.1      wheel
setuptools         79.0.1    84.2.1     wheel
SQLAlchemy         2.0.38    2.1.9      wheel
starlette          0.45.3    1.10.0     wheel
tenacity           9.0.0     9.2.1      wheel
tomli              2.2.1     2.5.0      wheel
typing_extensions  4.12.2    4.16.0     wheel
tzdata             2025.1    2026.6     wheel
urllib3            2.3.0     2.8.0      wheel
uvicorn            0.34.0    0.55.0     wheel
```

### Commit and Push Workflow Changes

```bash
git add .
git commit -m 'updated workflow configuration'
git push
```

## Resolve Workflow Test Failures

### Reported aioredis errors

```txt
>   class TimeoutError(asyncio.TimeoutError, builtins.TimeoutError, RedisError):
E   TypeError: duplicate base class TimeoutError

...

FAILED tests/integration/test_user_auth.py::test_password_hashing - TypeError: duplicate base class TimeoutError
FAILED tests/integration/test_user_auth.py::test_user_registration - TypeError: duplicate base class TimeoutError
FAILED tests/integration/test_user_auth.py::test_duplicate_user_registration - TypeError: duplicate base class TimeoutError
FAILED tests/integration/test_user_auth.py::test_user_authentication - TypeError: duplicate base class TimeoutError
FAILED tests/integration/test_user_auth.py::test_user_last_login_update - TypeError: duplicate base class TimeoutError
FAILED tests/integration/test_user_auth.py::test_unique_email_username - TypeError: duplicate base class TimeoutError
FAILED tests/integration/test_user_auth.py::test_token_creation_and_verification - TypeError: duplicate base class TimeoutError
FAILED tests/integration/test_user_auth.py::test_authenticate_with_email - TypeError: duplicate base class TimeoutError
```

### Replace aioredis with redis

**In requirements.txt:**

```txt
# remove aioredis==2.0.1
redis==8.2.0
```

```bash
pip uninstall aioredis
pip install -r requirements.txt
pip check
```

### Update import in app/auth/redis.py

```py
import redis.asyncio as aioredis
```

### Commit and push changes

```bash
git add .
git commit -m 'replaced aioredis with redis for Python 3.11 compatibility'
git push
```

# Verify Working Security and Vulnerability Workflow

## Fix Docker Image Build Failure

### Reported error

```txt
ERROR: Could not find a version that satisfies the requirement redis==8.2.0
ERROR: No matching distribution found for redis==8.2.0
```

### Update Python version in Dockerfile

**Match python version in the working virtual environment**

```dockerfile
FROM python:3.11-slim
```

### Commit and push changes

```bash
git add .
git commit -m 'updated Dockefile Python version to 3.11-slim'
git push
```

## Update Vulnerable Dependencies

### Trivy security scan results

Security scan reported 32 vulnerabilities:
- 28 HIGH
- 4 CRITICAL

### Update following versions in requirements.txt

```txt
anyio==4.14.2
certifi==2026.10.18
cffi==2.0.0
cryptography==50.0.0
dnspython==2.9.2
fastapi==0.165.0
h11==0.16.0
httpcore==1.0.9
pyasn1==0.6.5
python-jose==3.5.0
python-multipart==0.0.30
starlette>=1.3.1
urllib3==2.8.0
```

### Update setuptools version install in Dockerfile

```dockerfile
RUN python -m pip install --no-cache-dir --upgrade pip "setuptools>=78.1.1" wheel
```

### Verify dependency compatibility

```bash
pip install --dry-run -r requirements.txt
pip install -r requirements.txt
pip check
```

**Output:**

```txt
No broken requirements found.
```

### Commit and push updates

```bash
git add .
git commit -m 'resolved trivy security vulnerabilities'
git push
```

## Investigate Remaining Trivy Vulnerabilities

Despite updating vulnerable dependencies and verifying compatibility, trivy security scan keeps displaying vulnerabilities.

### Create .dockerignore file

```txt
venv/
.git/
.github/
__pycache__/
**/__pycache__/
*.pyc
.pytest_cache/
.coverage
htmlcov/
.env
.env.*
.python-version
.vscode/
```

### Verify installed dependencies within Docker image

Add the following after security job in test.yml, after building Docker image and before running Trivy.

```yml
- name: Verify installed Docker dependencies
  run: |
    docker run --rm app:test python --version
    docker run --rm app:test python -m pip check
    docker run --rm app:test python -m pip show setuptools
    docker run --rm app:test python -m pip list
    docker run --rm app:test sh -c 'find /usr/local/lib -iname "*sbom*" -o -iname "*.cdx.json"'
```

This verifies the actual dependency versions installed within Docker image and checks for embedded SBOM files.

### Commit and push changes

```bash
git add .
git commit -m 'added .dockerignore file and test to verify docker dependencies'
git push
```

### Update Trivy scanner version

Update the Trivy scanner to v0.77.0 to determine whether this resolves the issue with the stuck setuptools version without needing to skip the embedded SBOM.

**In test.yml:**

```yml
- name: Run Trivy vulnerability scanner
  uses: aquasecurity/trivy-action@master
  with:
    version: 'v0.77.0'
    image-ref: 'app:test'
    format: 'table'
    exit-code: '1'
    ignore-unfixed: true
    severity: 'CRITICAL,HIGH'
```

### Commit and push changes

```bash
git add .
git commit -m 'updated Trivy scanner version to 0.77.0'
git push
```

### Trivy scanner update results

Updating the Trivy scanner version to v0.77.0 did not resolve the issue and kept detecting setuptools version 70.3.0 despite confirming that setuptools 84.2.1 is installed. 

### Implement Vulnerability Exploitability eXchange (VEX)

Create a vex.json file in the root project directory
to document CVE-2025-47273 as not applicable to pip's
vendored setuptools component.

The vulnerable code is not present in pip's vendored
implementation, as documented in the following discussion:

https://github.com/aquasecurity/trivy/discussions/11031

### Configure Trivy to utilize VEX

Add the following environmental variables to the Trivy vulnerability scanner step in test.yml:

```yml
env:
  TRIVY_VEX: "vex.json"
  TRIVY_SHOW_SUPPRESSED: "true"
```

This preserves SBOM scanning while documenting the
specific non-applicable vulnerability.

### Commit and push changes

```bash
git add .
git commit -m 'implemented VEX for setuptools false positive'
git push
```

### VEX implementation results

Implementing a VEX document did not resolve the
remaining setuptools vulnerability.

### Remove pip from runtime Docker image

Remove pip to eliminate its bundled dependency metadata without excluding anything from the Trivy vulnerability scan.

**Update Dockerfile:**

```dockerfile
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt && \
    python -m pip check && \
    python -m pip uninstall -y pip
```

**Remove the unsuccessful VEX configuration from test.yml.**

### Commit and push changes

```bash
git add .
git commit -m 'removed pip from runtime image to resolve vendored dependency finding'
git push
```

## Verify Successful Security Workflow

Removing pip from the finished Docker image resolved the remaining setuptools vulnerability reported by Trivy.

The testing and security workflows completed successfully without needing to exclude any SBOM file.

### Result from verification step for installed Docker dependencies

```txt
Run docker run --rm app:test python --version
Python 3.11.18
setuptools: 84.2.1
/usr/local/lib/python3.11/site-packages/cryptography-50.0.0.dist-info/sboms
/usr/local/lib/python3.11/site-packages/cryptography-50.0.0.dist-info/sboms/sbom.json
```

Final security scan resulted in 0 HIGH and 0 CRITICAL vulnerabilites.

# Docker Deployment

## Docker Hub Repository Configuration

### Create Docker Repository

Create the dbal7/fais601_m13 repository in Docker hub.

Copy personal access tokens from Docker hub to DOCKERHUB_USERNAME and DOCKERHUB_TOKEN secrets in Actions secrets and variables in GitHub repository.

### Update Docker tags in test.yml

```yml
tags: |
  dbal7/fais601_m13:latest
  dbal7/fais601_m13:${{ github.sha }}
platforms: linux/amd64,linux/arm64
cache-from: type=registry,ref=dbal7/fais601_m13:cache
cache-to: type=inline,mode=max
```

## Build and Deploy Docker Image

### Build and test containers

```bash
docker compose up --build -d
docker compose ps
```

### Verify image successfully created

```bash
docker images
```

### Tag local Docker image

```bash
docker tag a13-web:latest dbal7/fais601_m13:latest
```

### Push image to Docker

```bash
docker push dbal7/fais601_m13:latest
```

## Test and Push Changes

### Perform Pytest

```bash
pytest
```

**Result:**

```txt
99 passed, 1 skipped in 6.25s
```

### Commit and Push Changes

```bash
git add .
git commit -m 'configured Docker repository with correct tags, build and tested image, and updated documentation'
git push
```

# Final Tests and Verifications

## Fix Internal Server Errors

Internal server errors when opening localhost:8000, localhost:8000/register, and localhost:8000/login.

### Inspect Docker container logs

```bash
docker compose logs --tail=100 web
```

**Reported errors:**

```txt
File "/app/app/main.py", line 48, in read_index
    return templates.TemplateResponse("index.html", {"request": request})

TypeError: unhashable type: 'dict'
```

### Update TemplateResponse syntax in app/main.py

The updated Starlette version requires a different TemplateResponse argument structure.

**Replace:**

```py
return templates.TemplateResponse("index.html", {"request": request})
```

**With:**

```py
return templates.TemplateResponse(request=request, name="index.html")
```

Apply changes to home, login, register, and dashboard routes using:
- name="login.html" for login
- name="register.html" for register
- name="dashboard.html" for dashboard

### Rebuild Docker container and verify status

```bash
docker compose up --build -d
docker compose ps
```

Verified that all 4 pages load without internal server errors.

### Commit and push changes

```bash
git add .
git commit -m 'fixed frontend template rendering errors'
git push
```

## Implement Playwright Testing for Front-End

### Create test_auth_ui.py file in tests/e2e

**Added following code to test_auth_ui.py:**

```python
from uuid import uuid4
from playwright.sync_api import expect


def create_user_data():
    unique_id = uuid4().hex[:8]

    return {
        "username": f"test_{unique_id}",
        "email": f"test_{unique_id}@example.com",
        "first_name": "Test",
        "last_name": "User",
        "password": "SecurePass123!"
    }


def register_user(page, fastapi_server, user):
    page.goto(f"{fastapi_server.rstrip('/')}/register")

    page.fill("#username", user["username"])
    page.fill("#email", user["email"])
    page.fill("#first_name", user["first_name"])
    page.fill("#last_name", user["last_name"])
    page.fill("#password", user["password"])
    page.fill("#confirm_password", user["password"])

    page.click("button[type='submit']")


# Positive registration test
def test_valid_registration(page, fastapi_server):
    user = create_user_data()

    register_user(page, fastapi_server, user)

    expect(page.locator("#successMessage")).to_contain_text(
        "Registration successful"
    )

    page.wait_for_url("**/login")


# Positive login test
def test_valid_login(page, fastapi_server):
    user = create_user_data()

    register_user(page, fastapi_server, user)
    page.wait_for_url("**/login")

    page.fill("#username", user["username"])
    page.fill("#password", user["password"])
    page.click("button[type='submit']")

    page.wait_for_url("**/dashboard")

    token = page.evaluate(
        "localStorage.getItem('access_token')"
    )

    assert token
    assert token.count(".") == 2


# Negative registration test
def test_invalid_registration(page, fastapi_server):
    user = create_user_data()
    user["password"] = "abc"

    register_user(page, fastapi_server, user)

    expect(page.locator("#errorMessage")).to_contain_text(
        "Password must be at least 8 characters"
    )


# Negative login test
def test_invalid_login(page, fastapi_server):
    user = create_user_data()

    register_user(page, fastapi_server, user)
    page.wait_for_url("**/login")

    page.fill("#username", user["username"])
    page.fill("#password", "WrongPassword123!")

    with page.expect_response(
        lambda response: response.url.endswith("/auth/login")
        and response.request.method == "POST"
    ) as response_info:
        page.click("button[type='submit']")

    assert response_info.value.status == 401

    expect(page.locator("#errorMessage")).to_contain_text(
        "Invalid username or password"
    )
```

### Install chromium and run tests

```bash
export PLAYWRIGHT_HOST_PLATFORM_OVERRIDE=ubuntu24.04-x64
python -m playwright install chromium
pytest tests/e2e/test_auth_ui.py -v --no-cov
```

Verified all 4 tests passed

### Commit and push changes

```bash
git add .
git commit -m 'implemented Playwright authentication tests'
git push
```

# Application and Testing Instructions

## Run Front-End Application

```bash
docker compose up --build -d
```

- Homepage: http://localhost:8000
- Registration: http://localhost:8000/register
- Login: http://localhost:8000/login
- Swagger API: http://localhost:8000/docs

## Run Playwright E2E Tests

With the virtual environment activated, Chromium installed,
and the dedicated test database configured:

```bash
pytest tests/e2e/test_auth_ui.py -v --no-cov
```

## Run All Tests

```bash
pytest
```

## Docker Hub Repository

https://hub.docker.com/r/dbal7/fais601_m13