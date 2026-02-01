# Google Sign-In Setup Guide

## 🔐 Setting Up Google Authentication

To enable Google Sign-In for your Habit Tracker, follow these steps:

---

## Step 1: Create Google Cloud Project

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Click **"Create Project"** or select an existing project
3. Give your project a name (e.g., "Habit Tracker")
4. Click **"Create"**

---

## Step 2: Enable Google Sign-In API

1. In your project, go to **"APIs & Services" > "Library"**
2. Search for **"Google Identity"** or **"Google+ API"**
3. Click on **"Google Identity"**
4. Click **"Enable"**

---

## Step 3: Create OAuth 2.0 Client ID

1. Go to **"APIs & Services" > "Credentials"**
2. Click **"Create Credentials"** > **"OAuth client ID"**
3. If prompted, configure the OAuth consent screen:
   - User Type: **External** (for testing) or **Internal** (for organization)
   - App name: **Habit Tracker**
   - User support email: Your email
   - Developer contact: Your email
   - Click **"Save and Continue"**
   - Scopes: Add **email** and **profile** (basic info)
   - Click **"Save and Continue"**
   - Test users: Add your email address
   - Click **"Save and Continue"**

4. Now create the OAuth Client ID:
   - Application type: **Web application**
   - Name: **Habit Tracker Web Client**
   - Authorized JavaScript origins:
     - `http://localhost:5500` (for local testing with Live Server)
     - `http://127.0.0.1:5500`
     - `http://localhost:8080`
     - Add your production domain when deployed
   - Authorized redirect URIs:
     - `http://localhost:5500/login.html`
     - `http://127.0.0.1:5500/login.html`
     - Add production URLs when deployed
   - Click **"Create"**

5. **Copy your Client ID** - it will look like:
   ```
   123456789012-abcdefghijklmnopqrstuvwxyz123456.apps.googleusercontent.com
   ```

---

## Step 4: Add Client ID to Your Code

1. Open `login.html`
2. Find this line (around line 167):
   ```javascript
   const GOOGLE_CLIENT_ID = 'YOUR_GOOGLE_CLIENT_ID_HERE';
   ```

3. Replace `YOUR_GOOGLE_CLIENT_ID_HERE` with your actual Client ID:
   ```javascript
   const GOOGLE_CLIENT_ID = '123456789012-abcdefghijklmnopqrstuvwxyz123456.apps.googleusercontent.com';
   ```

4. Save the file

---

## Step 5: Test Locally

### Option A: Using Live Server (VS Code)

1. Install **"Live Server"** extension in VS Code
2. Right-click on `login.html`
3. Click **"Open with Live Server"**
4. Your app will open at `http://localhost:5500` or `http://127.0.0.1:5500`
5. Click **"Continue with Google"**
6. Sign in with your Google account

### Option B: Using Python HTTP Server

```bash
# In your project directory
python -m http.server 8080

# Or with Python 3
python3 -m http.server 8080
```

Then open `http://localhost:8080/login.html`

### Option C: Using Node.js HTTP Server

```bash
# Install http-server globally
npm install -g http-server

# Run in project directory
http-server -p 8080

# Open
# http://localhost:8080/login.html
```

---

## Step 6: Verify It Works

1. Open your login page
2. Click **"Continue with Google"**
3. You should see the Google Sign-In popup
4. Sign in with your Google account
5. You'll be redirected to the main habit tracker page
6. Your Google profile picture should appear in the header
7. Click profile to see your info

---

## ⚠️ Important

> **Note about Google AI Studio API Key**: The Google AI Studio API key is different from the OAuth Client ID. For Google Sign-In, you ONLY need the **OAuth Client ID**, not the AI Studio API key.

---

## 🔒 Security Best Practices

1. **Never commit your Client ID to public repositories** if you're using sensitive redirect URIs
2. For production:
   - Use your actual domain in authorized origins
   - Enable HTTPS
   - Restrict Client ID to specific domains
3. Keep your OAuth consent screen updated
4. Regularly review authorized applications in your Google Account

---

## 🚀 Deployment (When Ready)

When deploying to production (e.g., Netlify, Vercel, GitHub Pages):

1. Go back to Google Cloud Console
2. Edit your OAuth Client ID
3. Add production URLs to:
   - **Authorized JavaScript origins**: `https://yourdomain.com`
   - **Authorized redirect URIs**: `https://yourdomain.com/login.html`
4. Update the Client ID in your deployed `login.html`

---

## Troubleshooting

### "redirect_uri_mismatch" Error
- Make sure the URL in browser matches exactly what's in authorized redirect URIs
- Include http/https correctly
- Include port number if using one

### "popup_closed_by_user" Error
- User closed the popup - this is normal, let them try again

### "idpiframe_initialization_failed" Error
- Make sure you're accessing via a proper URL (not `file://`)
- Use localhost or a web server
- Check browser console for CORS errors

### Google Sign-In Button Not Appearing
- Check browser console for errors
- Make sure Google Identity Services script is loading
- Check internet connection

---

## 📱 Features Included

With Google Sign-In enabled, users get:

✅ Sign in with Google account
✅ Profile picture from Google
✅ Name automatically populated
✅ Email displayed in profile
✅ Secure authentication
✅ Can still use Guest mode
✅ Sign out functionality

---

## Support

If you encounter issues:
1. Check browser console for errors (F12)
2. Verify Client ID is correct
3. Check authorized origins and redirect URIs
4. Make sure you're using a web server (not opening file directly)
5. Try in incognito mode to rule out cache issues

---

**Happy tracking! 🎉**
