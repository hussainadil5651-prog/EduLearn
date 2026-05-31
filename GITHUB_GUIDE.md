# GitHub Upload Guide for EduLearn React Project

## Step 1: Create a GitHub Repository
1. Go to https://github.com and sign in
2. Click the "+" icon (top right) → "New repository"
3. Repository name: `webdev-assignment-3` (or any name)
4. Keep it Public
5. Do NOT check "Add a README" or ".gitignore"
6. Click "Create repository"

## Step 2: Upload Files via Git Commands

Open Terminal/Command Prompt in the project folder:
```bash
cd "C:\Users\FA21-BSCS-0035\Desktop\Assignment 3"
```

Initialize Git and push:
```bash
git init
git add .
git commit -m "Initial commit - EduLearn React project"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/webdev-assignment-3.git
git push -u origin main
```

Replace `YOUR_USERNAME` with your GitHub username.

## Step 3: Alternative - Manual Upload
1. On your GitHub repository page, click "Add file" → "Upload files"
2. Drag and drop ALL project files (EXCEPT node_modules and dist folders)
3. Add commit message: "Initial commit"
4. Click "Commit changes"

## Step 4: Share the Link
- Your repository URL will be: `https://github.com/YOUR_USERNAME/webdev-assignment-3`
- Copy this link and add it to your project report

## Important Notes
- Do NOT upload `node_modules/` or `dist/` folders
- The `.gitignore` file already excludes them
- Make sure all 19 source files are included
