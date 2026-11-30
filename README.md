# Student Study Portal (Python + Flask)

A beginner-friendly final-year project. Students can register, log in, browse subjects, and download study materials. An admin can manage subjects and upload/delete study materials. SQLite stores the application data.

## 1. Requirements
- Windows 10/11, macOS, or Linux
- Python 3.10 or newer (Python 3.11 or 3.12 recommended)
- VS Code (recommended)

## 2. Run on Windows
1. Extract the ZIP file.
2. Open the `student_study_portal` folder in VS Code.
3. Open Terminal > New Terminal.
4. Create a virtual environment:
   ```powershell
   py -3 -m venv venv
   ```
5. Activate it:
   ```powershell
   .\\venv\\Scripts\\Activate.ps1
   ```
   If PowerShell blocks activation, run this once in that terminal:
   ```powershell
   Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
   .\\venv\\Scripts\\Activate.ps1
   ```
   Or use Command Prompt:
   ```cmd
   venv\\Scripts\\activate.bat
   ```
6. Install packages:
   ```bash
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   ```
7. Start the application:
   ```bash
   python app.py
   ```
8. Open the address printed in the terminal, normally `http://127.0.0.1:5000`.

## 3. First admin login
- Email: `admin@portal.com`
- Password: `Admin@123`

Change this demo password and the Flask secret key before using the app beyond a local classroom demo. The seeded admin account is created automatically the first time the app starts.

## 4. Student workflow
1. Select Register and create a student account.
2. Log in with that account.
3. Open Dashboard.
4. Choose a subject and download available notes.

## 5. Admin workflow
1. Log in using the demo admin credentials.
2. Open Admin.
3. Add a subject using the subject form.
4. Upload a study file (PDF, DOC, DOCX, PPT, PPTX, or TXT; maximum 16 MB).
5. Students can now see and download the material.

## 6. Database
SQLite database file `portal.db` is created automatically in the project folder when `app.py` first starts. Tables:
- `user`: student/admin account information
- `subject`: subject names and descriptions
- `note`: study material metadata and file references

Uploaded files are stored in the `uploads/` folder.

## 7. Project folder structure
```text
student_study_portal/
├── app.py
├── models.py
├── requirements.txt
├── README.md
├── portal.db              # created on first run
├── uploads/               # uploaded files are stored here
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   ├── dashboard.html
│   ├── subject.html
│   ├── admin.html
│   ├── 403.html
│   └── 404.html
└── static/
    └── style.css
```

## 8. Common problems
- `python is not recognized`: install Python and select "Add Python to PATH", then reopen VS Code.
- `No module named flask`: activate the venv and run `pip install -r requirements.txt`.
- PowerShell activation error: use the process-scoped command shown in step 5, or activate from Command Prompt.
- Port 5000 already in use: change the final line in `app.py` to `app.run(debug=True, port=5001)` and visit `http://127.0.0.1:5001`.
- Database reset for a fresh demo: stop Flask, delete `portal.db`, then start `python app.py` again. This deletes local app accounts and metadata; back up first if needed.

## 9. Academic project note
This is a local demonstration project, not a production deployment. It does not include email verification, password reset, cloud storage, or public hosting. Explain these as possible future enhancements rather than claiming they are implemented.
