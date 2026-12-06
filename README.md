# Stale Session Management Lab

A beginner-friendly Dockerized web-security lab demonstrating **improper session invalidation after password changes and logout**.

This lab allows you to reproduce a stale-session vulnerability in a controlled local environment and compare the vulnerable behavior with a properly fixed implementation.

The application intentionally contains two modes:


- `vulnerable` — old sessions remain valid.
- `fixed` — old sessions are revoked.

## Requirements

- Python
- Docker
- A web browser
- Git (optional)

Python is not required when using Docker.


### Manual Installation (Without Docker)

You can also run Stale Session Lab locally using Python without Docker.

#### 1. Clone the repository

```bash
git clone https://github.com/mrcalm39/Stale-Session-Lab.git
```

#### 2. Navigate into the project directory

```bash
cd Stale-Session-Lab
```

#### 3. Create a Python virtual environment

```bash
python3 -m venv venv
```

#### 4. Activate the virtual environment

**Linux / Kali Linux / Ubuntu / macOS:**

```bash
source venv/bin/activate
```

**Windows (PowerShell):**

```powershell
.\venv\Scripts\Activate.ps1
```

**Windows (Command Prompt):**

```cmd
venv\Scripts\activate.bat
```

#### 5. Install dependencies

```bash
pip install -r requirements.txt
```

#### 6. Start the application

```bash
python3 app.py
```

On Windows, if `python3` is not recognized, use:

```powershell
python app.py
```

#### 7. Access the lab

Open your browser and navigate to:

```text
http://127.0.0.1:5000
```

The application should now be running locally.

#### 8. Stop the application

Press `CTRL + C` in your terminal to stop the application.

To leave the virtual environment, run:

```bash
deactivate
```

**Note:** Keep the virtual environment activated whenever you want to run the application again. You do not need to reinstall the dependencies each time.



## 🚀 How to Run this Practical Lab Using Docker

You can launch this fully functional application environment on your local machine using **Docker** to see the flaw in action.

### Prerequisites
Make sure you have [Docker Desktop](https://docker.com) installed and running on your machine.

### 1. Clone the Repository
Open your terminal or command prompt and clone this repository to your local machine:
```bash
git clone https://github.com/mrcalm39/Stale-Session-Lab.git
```

### 2. Navigate to the Project Directory
Change your terminal directory into the folder containing the lab files:
```bash
cd Stale-Session-Lab
```

### 3. Build the Lab Container
Build the Docker image using the customized **joeseclab** tag:
```bash
docker build -t stale-session-lab .
```

### 4. Run Fixed Mode
Stop and remove the vulnerable container:
```bash
docker rm -f stale-session-lab-vulnerable
```

### 4. Run the Vulnerable Mode
```bash
docker run --name stale-session-lab-vulnerable -p 5000:5000 -e LAB_MODE=vulnerable stale-session-lab
```

### 5. Access the Portal
Open your web browser and navigate to:
```
http://localhost:5000
```


## Default accounts

```text
Alice
Email: alice@example.test
Password: password123
Role: owner

Bob
Email: bob@example.test
Password: password123
Role: member
```

## Beginner walkthrough

### 1. Login

Open `/login` and log in as Alice.

### 2. Inspect the cookie

Open browser developer tools and find the cookie named:

```text
PHPSESSID
```

The lab intentionally uses this cookie name so session handling is easy to observe.

### 3. Create two browser contexts

Use a normal browser window and a private/incognito window to represent Device A and Device B.

For this local lab exercise, reproduce Alice's lab session in the second context using the `PHPSESSID` value from the first context. Browser cookie-editing interfaces differ; a local cookie-testing extension can be used if the browser does not provide editing controls.

Only do this with sessions belonging to your own local lab or systems you are explicitly authorized to test.

### 4. Reset the password

In Device A, open:

```text
http://127.0.0.1:5000/forgot
```

Enter:

```text
alice@example.test
```

Open the generated reset link and set a new password such as:

```text
NewPassword123!
```

### 5. Test the old session

Return to Device B and request:

```text
http://127.0.0.1:5000/dashboard
```

In vulnerable mode, the old `PHPSESSID` is still accepted.

### 6. Demonstrate authorization impact

With the old session, open:

```text
http://127.0.0.1:5000/invite
```

and:

```text
http://127.0.0.1:5000/transfer
```

The old session can still reach these owner actions because the server still considers it authenticated as Alice.

## Fixed mode

Stop the vulnerable container:

```bash
docker rm -f session-invalidation-lab
```

Run fixed mode:

```bash
docker run --name stale-session-lab-fixed -p 5000:5000 -e LAB_MODE=fixed stale-session-lab
```

Repeat the same exercise. After the password reset, the old session should no longer access `/dashboard`; it should be sent back to login.

## Vulnerable vs fixed

| Behavior | Vulnerable | Fixed |
|---|---|---|
| Password reset works | Yes | Yes |
| Existing sessions revoked | No | Yes |
| Old PHPSESSID remains authenticated | Yes | No |
| Old session reaches dashboard | Yes | No |
| Old session reaches owner actions | Yes | No |
| New login required | No | Yes |

## Technical explanation

The browser receives a `PHPSESSID` cookie. The Flask session contains a random server-side session token. That token points to a record in the SQLite `sessions` table.

Simplified flow:

```text
PHPSESSID
   |
   v
Flask session
   |
   v
session_token
   |
   v
sessions table
   |
   v
user_id
   |
   v
users table
```

In vulnerable mode, password reset changes the password but does not remove the existing session record.

In fixed mode, password reset:

```python
DELETE FROM sessions WHERE user_id = ?
```

and increments the user's `session_version`.

## Health check

Open:

```text
http://127.0.0.1:5000/health
```

## Useful Docker commands

```bash
docker ps
docker logs session-invalidation-lab
docker stop session-invalidation-lab
docker rm session-invalidation-lab
docker rm -f session-invalidation-lab
```

## Reset the database

The lab database is `lab.db` and is ignored by Git.

For a local non-Docker run, delete it and restart the app:

```bash
rm -f lab.db
```

The default users will be recreated.

## Project structure

```text
session-invalidation-lab/
├── app.py
├── Dockerfile
├── requirements.txt
├── .dockerignore
├── .gitignore
├── README.md
├── docs/
│   └── SECURITY_WRITEUP.md
├── static/
│   └── style.css
└── templates/
    ├── accept_invite.html
    ├── base.html
    ├── dashboard.html
    ├── forgot.html
    ├── index.html
    ├── invite.html
    ├── login.html
    ├── reset.html
    └── transfer.html
```

## Important security warning

This repository intentionally contains a vulnerable mode. Do not expose it to the public internet. Use it for local learning, authorized testing, security training, and portfolio demonstrations.

The password hashing, email flow, CSRF handling, and Flask server configuration are simplified for teaching and are not production implementations.

### Disclaimer: This application intentionally contains vulnerable functionality for educational and security testing purposes. Run it only in a controlled local environment. Do not expose it to the public internet or use it with real user credentials.
