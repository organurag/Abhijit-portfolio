# How to Push Code to GitHub Repository

## Your Repository
**URL:** https://github.com/organurag/Abhijit-portfolio.git

## Step-by-Step Instructions

### Step 1: Open PowerShell/Command Prompt
Navigate to your project folder:
```powershell
cd E:\Abhijitclinic
```

### Step 2: Initialize Git (if not already done)
```powershell
git init
```

### Step 3: Add All Files
```powershell
git add .
```

### Step 4: Create First Commit
```powershell
git commit -m "Initial commit - Cardiology clinic website"
```

### Step 5: Add Remote Repository
```powershell
git remote add origin https://github.com/organurag/Abhijit-portfolio.git
```

### Step 6: Rename Branch to Main (if needed)
```powershell
git branch -M main
```

### Step 7: Push to GitHub
```powershell
git push -u origin main
```

**Note:** You'll be prompted for your GitHub username and password. 
- **Username:** Your GitHub username
- **Password:** Use a Personal Access Token (not your GitHub password)

## If You Get Authentication Error

### Create Personal Access Token:
1. Go to GitHub.com → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Click "Generate new token (classic)"
3. Give it a name (e.g., "Abhijit Portfolio")
4. Select scopes: Check `repo` (full control of private repositories)
5. Click "Generate token"
6. **Copy the token immediately** (you won't see it again)
7. Use this token as your password when pushing

## Quick Command Summary

```powershell
cd E:\Abhijitclinic
git init
git add .
git commit -m "Initial commit - Cardiology clinic website"
git remote add origin https://github.com/organurag/Abhijit-portfolio.git
git branch -M main
git push -u origin main
```

## If Remote Already Exists

If you get an error saying "remote origin already exists", use:
```powershell
git remote set-url origin https://github.com/organurag/Abhijit-portfolio.git
```

## After Pushing

1. Go to https://github.com/organurag/Abhijit-portfolio
2. You should see all your files
3. Enable GitHub Pages (Settings → Pages → Select `main` branch → Save)
4. Your site will be live at: `https://organurag.github.io/Abhijit-portfolio/`

## Future Updates

Whenever you make changes:
```powershell
cd E:\Abhijitclinic
git add .
git commit -m "Description of your changes"
git push
```

