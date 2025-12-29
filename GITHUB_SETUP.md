# GitHub Setup Guide

Follow these steps to push your code to GitHub.

## Step 1: Install Git (if not installed)

1. Download Git from: https://git-scm.com/download/win
2. Install with default settings
3. Restart your terminal/command prompt

## Step 2: Configure Git (First time only)

Open PowerShell or Command Prompt and run:

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

## Step 3: Initialize Git Repository

Navigate to your project folder and run:

```bash
cd "c:\Users\tvyas\new app"
git init
```

## Step 4: Add All Files

```bash
git add .
```

## Step 5: Create Initial Commit

```bash
git commit -m "Initial commit: Product Visualizer app"
```

## Step 6: Create GitHub Repository

1. Go to https://github.com
2. Click the "+" icon in the top right
3. Select "New repository"
4. Name it: `product-visualizer` (or any name you prefer)
5. **DO NOT** initialize with README, .gitignore, or license (we already have these)
6. Click "Create repository"

## Step 7: Connect Local Repository to GitHub

After creating the repository, GitHub will show you commands. Use these (replace `YOUR_USERNAME` with your GitHub username):

```bash
git remote add origin https://github.com/YOUR_USERNAME/product-visualizer.git
git branch -M main
git push -u origin main
```

## Alternative: Using GitHub CLI (gh)

If you have GitHub CLI installed:

```bash
gh auth login
gh repo create product-visualizer --public --source=. --remote=origin --push
```

## Step 8: Verify

Visit your GitHub repository URL:
`https://github.com/YOUR_USERNAME/product-visualizer`

You should see all your files there!

## Future Updates

After making changes, use these commands:

```bash
git add .
git commit -m "Description of changes"
git push
```

## Troubleshooting

### "Repository not found" error
- Check your GitHub username is correct
- Verify repository name matches
- Make sure you're logged into GitHub

### "Authentication failed" error
- GitHub no longer accepts passwords for HTTPS
- Use a Personal Access Token instead:
  1. Go to GitHub Settings > Developer settings > Personal access tokens
  2. Generate new token (classic)
  3. Select `repo` scope
  4. Use token as password when pushing

### "Git is not recognized"
- Make sure Git is installed
- Restart your terminal after installation
- Check Git is in your PATH environment variable

