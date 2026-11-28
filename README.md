# Northstar student registration

A responsive, accessible student application form with no external dependencies.

## Project files

- `index.html` — registration form and client-side validation.
- `style.css` — external stylesheet linked from the HTML `<head>`, including paragraph spacing.
- `README.md` — project URLs and setup instructions.

## Student details

- **Name:** Kanoti Ogutu
- **Registration number:** SCF/B/01-O6022/2025

## Project URLs

- **Production website (GitHub Pages):** [https://aceogutu001.github.io/student-registration/](https://aceogutu001.github.io/student-registration/)
- **GitHub source repository:** [https://github.com/Aceogutu001/student-registration](https://github.com/Aceogutu001/student-registration)
- **Local XAMPP / Apache:** [http://localhost/student-registration/](http://localhost/student-registration/)
- **Other devices on the same network:** `http://<your-computer's-LAN-IP>/student-registration/` (for example, `http://192.168.1.20/student-registration/`; Apache must be reachable through the firewall).

## Run with XAMPP / Apache

1. Start **Apache** in the XAMPP Control Panel.
2. Copy this folder into XAMPP's `htdocs` directory and name it `student-registration`.
   - Windows: `C:\\xampp\\htdocs\\student-registration\\`
   - macOS: `/Applications/XAMPP/htdocs/student-registration/`
   - Linux: `/opt/lampp/htdocs/student-registration/`
3. Open [http://localhost/student-registration/](http://localhost/student-registration/) in your browser.

Copy both `index.html` and `style.css` into `htdocs/student-registration/` so Apache can load the stylesheet.

## Important

This is a front-end demonstration. Submitting the form validates the entries and displays a message, but does not store or transmit student information. To accept real registrations, connect it to a secure backend (for example, PHP with MySQL) and add server-side validation and appropriate privacy protections.
