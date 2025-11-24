# How to Deploy/Host the Website

This guide will help you deploy the website to GitHub Pages or other hosting platforms.

## Method 1: GitHub Pages (Recommended - Free)

GitHub Pages is perfect for static websites and is completely free.

### Step 1: Create a GitHub Account
1. Go to [github.com](https://github.com) and sign up (if you don't have an account)

### Step 2: Create a New Repository
1. Click the "+" icon in the top right → "New repository"
2. Repository name: `abhijit-clinic` (or any name you prefer)
3. Description: "Dr. Abhijit Khadtare - Cardiology Clinic Website"
4. Make it **Public** (required for free GitHub Pages)
5. **DO NOT** initialize with README, .gitignore, or license
6. Click "Create repository"

### Step 3: Initialize Git in Your Project
Open PowerShell or Command Prompt in your project folder:

```powershell
cd E:\Abhijitclinic

# Initialize git repository
git init

# Add all files
git add .

# Create first commit
git commit -m "Initial commit - Cardiology clinic website"
```

### Step 4: Connect to GitHub and Push
```powershell
# Add your GitHub repository (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/abhijit-clinic.git

# Rename branch to main (if needed)
git branch -M main

# Push to GitHub
git push -u origin main
```

**Note:** You'll be prompted for your GitHub username and password (use a Personal Access Token, not your password).

### Step 5: Enable GitHub Pages
1. Go to your repository on GitHub
2. Click **Settings** (top menu)
3. Scroll down to **Pages** (left sidebar)
4. Under "Source", select:
   - Branch: `main`
   - Folder: `/ (root)`
5. Click **Save**

### Step 6: Access Your Website
- Your website will be live at: `https://YOUR_USERNAME.github.io/abhijit-clinic/`
- It may take 1-2 minutes to go live
- GitHub will show you the URL in the Pages settings

### Step 7: Update Files (Future Changes)
Whenever you make changes:

```powershell
cd E:\Abhijitclinic
git add .
git commit -m "Description of changes"
git push
```

Your website will automatically update in 1-2 minutes.

---

## Method 2: Netlify (Alternative - Free)

Netlify is another excellent free hosting option with drag-and-drop deployment.

### Option A: Drag and Drop
1. Go to [netlify.com](https://www.netlify.com) and sign up
2. Drag and drop your entire `E:\Abhijitclinic` folder onto Netlify
3. Your site will be live instantly with a random URL
4. You can customize the domain name in settings

### Option B: Git Integration
1. Sign up at [netlify.com](https://www.netlify.com)
2. Click "New site from Git"
3. Connect your GitHub account
4. Select your repository
5. Deploy settings:
   - Build command: (leave empty)
   - Publish directory: `/` (root)
6. Click "Deploy site"

---

## Method 3: Vercel (Alternative - Free)

1. Go to [vercel.com](https://vercel.com) and sign up
2. Click "New Project"
3. Import your GitHub repository (or upload files)
4. Framework Preset: "Other"
5. Click "Deploy"
6. Your site will be live instantly

---

## Method 4: Traditional Web Hosting

If you have a web hosting account (like cPanel, Bluehost, etc.):

1. **Upload via FTP:**
   - Use FileZilla or similar FTP client
   - Upload all files to `public_html` or `www` folder
   - Keep the folder structure intact

2. **Upload via cPanel File Manager:**
   - Log into cPanel
   - Open File Manager
   - Navigate to `public_html`
   - Upload all files
   - Extract if uploaded as ZIP

---

## Important Notes Before Deploying

### 1. Update WhatsApp Number
Before deploying, make sure to replace the placeholder WhatsApp number:

**Files to update:**
- `index.html` - Search for `91XXXXXXXXXX` and replace
- `about.html` - Search for `91XXXXXXXXXX` and replace
- `services.html` - Search for `91XXXXXXXXXX` and replace
- `videos.html` - Search for `91XXXXXXXXXX` and replace
- `contact.html` - Search for `91XXXXXXXXXX` and replace

**How to find your WhatsApp number:**
- Format: `91XXXXXXXXXX` (country code + 10-digit number)
- Example: `919876543210` for Indian number 9876543210

### 2. Test Locally First
Always test your website locally before deploying:
```powershell
cd E:\Abhijitclinic
python -m http.server 8000
```
Then visit `http://localhost:8000` to check everything works.

### 3. Check All Links
- Make sure all internal links work
- Test navigation between pages
- Verify images load correctly

---

## Quick GitHub Pages Setup (Summary)

```powershell
# 1. Navigate to project
cd E:\Abhijitclinic

# 2. Initialize git
git init
git add .
git commit -m "Initial commit"

# 3. Connect to GitHub (replace YOUR_USERNAME)
git remote add origin https://github.com/YOUR_USERNAME/abhijit-clinic.git
git branch -M main
git push -u origin main

# 4. Enable GitHub Pages in repository Settings → Pages
# 5. Your site: https://YOUR_USERNAME.github.io/abhijit-clinic/
```

---

## Custom Domain (Optional)

### GitHub Pages Custom Domain:
1. In repository Settings → Pages
2. Enter your custom domain (e.g., `drkhadtare.com`)
3. Update DNS records as instructed by GitHub

### Netlify Custom Domain:
1. Go to Site settings → Domain management
2. Add your custom domain
3. Follow DNS configuration instructions

---

## Troubleshooting

**Website not loading?**
- Wait 2-3 minutes after first deployment
- Check repository is Public (for free GitHub Pages)
- Verify branch is `main` and folder is `/ (root)`

**Changes not showing?**
- Clear browser cache (Ctrl + F5)
- Wait 1-2 minutes for GitHub to rebuild
- Check if files were committed and pushed

**Images not loading?**
- Check image paths are correct
- Ensure `assets/images/doctor.jpg` exists
- Use relative paths (not absolute)

**404 errors?**
- Make sure `index.html` is in the root folder
- Check file names match exactly (case-sensitive on some servers)

---

## Recommended: GitHub Pages

For a POC, **GitHub Pages is the best choice** because:
- ✅ Completely free
- ✅ Easy to set up
- ✅ Automatic HTTPS
- ✅ Easy to update (just push changes)
- ✅ Professional URL
- ✅ No server maintenance needed

---

## Need Help?

If you encounter any issues:
1. Check GitHub Pages documentation: https://docs.github.com/en/pages
2. Verify all files are committed: `git status`
3. Check repository is public
4. Ensure `index.html` is in the root directory

