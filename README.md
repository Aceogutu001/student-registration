# Student Registration Page

A self-contained front-end registration page for a student account system.

## Files

- `index.html` — the registration form (HTML + CSS + JS). No external dependencies, works standalone.
- `README.md` — this file.

## Running locally

Just open `index.html` in a browser, or serve it with any static server:

```bash
cd student-registration
python3 -m http.server 8000
# then visit http://localhost:8000
```

## How it works

- Client-side validation (name, email, password match, required fields).
- On submit, the form prints the payload to the browser console and shows a success panel.
- The `password` field is **never stored or transmitted** — this is a static page with no backend. Replace the `console.log` block inside the `submit` handler with a real HTTP call (e.g. `fetch('/api/register', ...)` or a `<form>` POST) and wire it to a backend (PHP, Python/Flask, Node, etc.) to persist records.

## To deploy to Apache

### Option A — Local Apache (this machine)
Copy the project into the Apache document root (requires write access to `/var/www/html`, i.e. root/sudo):

```bash
sudo cp -r /home/kanoti/Projects/student-registration /var/www/html/
# then visit http://localhost/student-registration/
```

### Option B — Remote Apache (SSH/SFTP)
Use your server credentials to push/copy the files to the remote document root, e.g.:

```bash
ssh Aceogutu001@<apache-host> "mkdir -p /var/www/html/student-registration"
scp -r /home/kanoti/Projects/student-registration/* Aceogutu001@<apache-host>:/var/www/html/student-registration/
```

## Git / GitHub

```bash
cd student-registration
git init
git add .
git commit -m "Add student registration page"

# Set the remote and push (replace <repo> with your repo name):
git remote add origin https://github.com/Aceogutu001/<repo>.git
git push -u origin main
```
