# How to Run the Website

This is a static HTML website. Here are several ways to run it:

## Method 1: Simple - Open in Browser (Quickest)

1. Navigate to the project folder: `E:\Abhijitclinic`
2. Double-click on `index.html`
3. It will open in your default web browser

**Note:** Some features may not work perfectly with this method (like form submissions). For best results, use Method 2 or 3.

---

## Method 2: Using Python (Recommended)

If you have Python installed:

1. Open PowerShell or Command Prompt
2. Navigate to the project folder:
   ```powershell
   cd E:\Abhijitclinic
   ```

3. Run the built-in HTTP server:
   ```powershell
   # For Python 3
   python -m http.server 8000
   
   # OR for Python 2
   python -m SimpleHTTPServer 8000
   ```

4. Open your browser and go to:
   ```
   http://localhost:8000
   ```

5. To stop the server, press `Ctrl + C` in the terminal

---

## Method 3: Using Node.js (If you have Node.js installed)

1. Install a simple HTTP server globally:
   ```powershell
   npm install -g http-server
   ```

2. Navigate to the project folder:
   ```powershell
   cd E:\Abhijitclinic
   ```

3. Start the server:
   ```powershell
   http-server
   ```

4. Open your browser and go to the URL shown (usually `http://localhost:8080`)

---

## Method 4: Using VS Code Live Server Extension

If you use Visual Studio Code:

1. Install the "Live Server" extension from the VS Code marketplace
2. Open the project folder in VS Code
3. Right-click on `index.html`
4. Select "Open with Live Server"
5. The website will open automatically in your browser

---

## Method 5: Using PHP (If you have PHP installed)

1. Navigate to the project folder in PowerShell:
   ```powershell
   cd E:\Abhijitclinic
   ```

2. Run PHP's built-in server:
   ```powershell
   php -S localhost:8000
   ```

3. Open your browser and go to:
   ```
   http://localhost:8000
   ```

---

## Quick Start (Easiest)

**For Windows users, the simplest way:**

1. Open File Explorer
2. Go to `E:\Abhijitclinic`
3. Right-click on `index.html`
4. Select "Open with" → Choose your web browser (Chrome, Firefox, Edge, etc.)

---

## Testing the Website

Once running, you can:
- Navigate between pages (Home, Services, Videos, About, Contact)
- Test the mobile menu (resize browser window or use browser dev tools)
- Try the contact form (it will redirect to WhatsApp)
- Test the video category filters on the Videos page

---

## Deploying Online (Hosting for POC)

**📖 See [DEPLOYMENT.md](DEPLOYMENT.md) for complete step-by-step instructions!**

Quick options:

1. **GitHub Pages** (Recommended - Free)
   - Upload to GitHub repository
   - Enable GitHub Pages in settings
   - Your site: `https://yourusername.github.io/repository-name`

2. **Netlify** (Free - Drag & Drop)
   - Go to netlify.com
   - Drag and drop your folder
   - Instant live URL

3. **Vercel** (Free)
   - Connect GitHub repository
   - Automatic deployments

**For detailed instructions, see [DEPLOYMENT.md](DEPLOYMENT.md)**

---

## Troubleshooting

**Images not showing?**
- Make sure `assets/images/doctor.jpg` exists
- Check file paths are correct

**Styles not loading?**
- Make sure you're using a local server (Method 2-5)
- Check browser console for errors (F12)

**JavaScript not working?**
- Open browser console (F12) to check for errors
- Make sure all files are in the correct folders

---

## Recommended: Use Method 2 (Python)

This is the easiest and most reliable method if you have Python installed (most Windows 10/11 systems do).

Just run:
```powershell
cd E:\Abhijitclinic
python -m http.server 8000
```

Then visit: `http://localhost:8000`

