# Fidelat Support Website - GitHub & Netlify Deployment Guide

## ✅ What's Been Done
- Git repository initialized
- All files committed
- Ready to push to GitHub

## 📋 Step-by-Step Instructions

### Step 1: Create GitHub Repository

1. Go to **https://github.com**
2. Click the **"+"** icon (top right) → **"New repository"**
3. Fill in:
   - **Repository name**: `fidelat-support`
   - **Description**: "Support website for Fidelat educational app"
   - **Visibility**: Choose **Public** or **Private** (both work with Netlify)
   - ⚠️ **DO NOT** check "Initialize with README" (we already have files)
4. Click **"Create repository"**

### Step 2: Push Code to GitHub

After creating the repository, GitHub will show you commands. Use these:

```bash
cd /path/to/fidelat-support
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/fidelat-support.git
git push -u origin main
```

**Or if you prefer SSH:**
```bash
git remote add origin git@github.com:YOUR-USERNAME/fidelat-support.git
git push -u origin main
```

### Step 3: Deploy to Netlify

1. Go to **https://www.netlify.com**
2. Sign up or log in (you can use your GitHub account)
3. Click **"Add new site"** → **"Import an existing project"**
4. Click **"Deploy with GitHub"**
5. Authorize Netlify to access your GitHub account
6. Select the **`fidelat-support`** repository
7. Configure build settings:
   - **Branch to deploy**: `main`
   - **Build command**: Leave empty
   - **Publish directory**: Leave empty (or put `/`)
8. Click **"Deploy site"**

### Step 4: Get Your URL

After deployment (takes ~30 seconds):
- Netlify will give you a random URL like: `https://gorgeous-macaron-123abc.netlify.app`
- You can customize this! Click **"Site settings"** → **"Change site name"**
- Choose something like: `fidelat-support` → Your URL becomes: `https://fidelat-support.netlify.app`

### Step 5: Optional - Custom Domain

If you own a domain (like `fidelat.app`):
1. In Netlify, go to **"Domain settings"**
2. Click **"Add custom domain"**
3. Enter your domain
4. Follow DNS configuration instructions
5. Netlify provides free SSL certificate automatically

## 🎯 What to Use in App Store Connect

Once deployed, use these URLs:

- **Support URL**: `https://fidelat-support.netlify.app` (or your custom domain)
- **Privacy Policy URL**: `https://fidelat-support.netlify.app/privacy.html`

## 🔄 Future Updates

When you need to update the website:

```bash
# Make your changes to the HTML files
git add .
git commit -m "Update website content"
git push
```

Netlify will automatically redeploy within seconds!

## 📧 Don't Forget!

Before deploying, update these in the HTML files:
1. Replace `support@fidelat.app` with your actual email address
2. Add your App Store and Google Play URLs once published

## 🆘 Troubleshooting

**Problem**: Git asks for credentials when pushing
**Solution**: Use a GitHub personal access token or set up SSH keys

**Problem**: Netlify build fails
**Solution**: This is a static site with no build process, so it shouldn't fail. Check that you selected the correct repository.

**Problem**: Site deployed but shows 404
**Solution**: Make sure `index.html` is in the root of your repository (not in a subfolder)

## ✨ You're All Set!

Your support website will be:
- ✅ Professional and mobile-friendly
- ✅ Fast loading
- ✅ Free SSL certificate (HTTPS)
- ✅ Auto-deploys on every git push
- ✅ No maintenance required
