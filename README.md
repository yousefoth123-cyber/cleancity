# Clean City App - Setup Guide

This application uses modern JavaScript modules and Firebase, so it requires a local web server to run correctly (simply opening the files in a browser will not work due to security policies).

## How to Run

### Option 1: VS Code (Recommended)
1. Install the "Live Server" extension in VS Code.
2. Right-click on `index.html` and select "Open with Live Server".

### Option 2: Node.js
If you have Node.js installed:
1. Open a terminal in this folder.
2. Run `npx http-server .`
3. Click the link shown in the terminal (usually `http://127.0.0.1:8080`).

### Option 3: Python
If you have Python installed:
1. Open a terminal in this folder.
2. Run `python -m http.server`
3. Open your browser to `http://localhost:8000`.

## Features
- **Authentication**: Sign up and login with Email/Password.
- **Reporting**: Take a photo (simulated with file upload on desktop) and get GPS location.
- **Dashboard**: View your submitted reports and their status.
- **Admin**: View all reports from all users and change their status (Pending -> In Progress -> Completed).

## Admin Access
For this prototype, the Admin Dashboard is accessible at `admin.html`. In a production app, you would restrict this to specific users.
