# 🚀 GitHub & Railway Deployment Instructions

## Part 1: Push to GitHub

Your code is ready but needs authentication for GitHub.

### Option A: GitHub Desktop (Recommended - Easiest)

1. **Download GitHub Desktop** (if not installed)
   - Visit: https://desktop.github.com
   - Install and sign in with your GitHub account

2. **Add Repository**
   - File → Add Local Repository
   - Choose: `d:\task management`
   - GitHub Desktop will detect your repository

3. **Commit Changes**
   - You'll see all files ready to commit
   - Commit message is already set: "Complete Django backend with PostgreSQL integration and Railway deployment"
   - Click "Commit to main"

4. **Publish Repository**
   - Click "Publish repository"
   - Repository name: `task-management`
   - Make sure it's public (or private, your choice)
   - Click "Publish repository"

✅ Done! Your code is now on GitHub.

### Option B: Command Line with Token

1. **Generate Personal Access Token**
   - Go to: https://github.com/settings/tokens
   - Click "Generate new token (classic)"
   - Select scopes: `repo` (full control)
   - Copy the token (save it securely!)

2. **Push to GitHub**
   ```bash
   cd "d:\task management"
   
   # Use this format with your token
   git push -u origin main
   # When prompted for username: MandelaDoondiUshasri
   # When prompted for password: paste your token
   ```

### Option C: SSH Key

1. **Generate SSH Key** (if you don't have one)
   ```bash
   ssh-keygen -t ed25519 -C "mandelaushasri@gmail.com"
   ```

2. **Add SSH Key to GitHub**
   - Copy: `cat ~/.ssh/id_ed25519.pub`
   - Go to: https://github.com/settings/keys
   - Click "New SSH key"
   - Paste and save

3. **Update Remote URL**
   ```bash
   cd "d:\task management"
   git remote set-url origin git@github.com:MandelaDoondiUshasri/task-management.git
   git push -u origin main
   ```

---

## Part 2: Deploy to Railway

Once your code is on GitHub, follow these steps:

### Step 1: Access Railway

1. **Go to Railway**: https://railway.app
2. **Sign in** (use GitHub account for easy integration)

### Step 2: Create New Project

1. Click **"New Project"**
2. Select **"Deploy from GitHub repo"**
3. If prompted, authorize Railway to access your GitHub
4. Search and select: **`MandelaDoondiUshasri/task-management`**

### Step 3: Configure Deployment

Railway will auto-detect your Django app. Now configure it:

#### 3.1 Set Root Directory

1. Click on your service name
2. Go to **Settings**
3. Under **"Root Directory"**, enter: `backend`
4. Click **"Save"**

#### 3.2 Add Environment Variables

1. Go to **"Variables"** tab
2. Click **"+ New Variable"**
3. Add these variables one by one:

| Variable Name | Value |
|---------------|-------|
| `SECRET_KEY` | Generate using: `python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"` |
| `DEBUG` | `False` |
| `ALLOWED_HOSTS` | `.railway.app` |
| `DATABASE_URL` | `postgresql://postgres:GqiOFAOqWGLEtYNnfeKIBUmYtgaSkpiM@switchback.proxy.rlwy.net:46277/railway` |
| `CORS_ALLOWED_ORIGINS` | `http://localhost:3000` (update later with your Vercel URL) |

**To generate SECRET_KEY:**
```bash
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

### Step 4: Deploy

1. Click **"Deploy"** or wait for auto-deploy
2. Railway will:
   - ✅ Build your Django app
   - ✅ Install dependencies from requirements.txt
   - ✅ Run migrations (via Procfile)
   - ✅ Start gunicorn server

3. **Monitor Deployment**
   - Go to **"Deployments"** tab
   - Watch the build logs
   - Wait for status to show "Success"

### Step 5: Get Your URL

1. After successful deployment, go to **"Settings"**
2. Click **"Generate Domain"**
3. Your API will be available at: `https://your-app.railway.app`

### Step 6: Seed Database

Run this command to populate with sample data:

1. Click on your service
2. Go to **"Settings"** → **"Connect"**
3. Or use Railway CLI:
   ```bash
   npm install -g @railway/cli
   railway login
   railway link
   railway run python manage.py seed_tasks
   ```

### Step 7: Test Your API

Visit these URLs (replace with your Railway URL):

- `https://your-app.railway.app/api/tasks/` - List all tasks
- `https://your-app.railway.app/api/tasks/stats/` - Statistics
- `https://your-app.railway.app/admin/` - Django admin

---

## Quick Verification Checklist

After deployment:

- [ ] GitHub repository updated with all code
- [ ] Railway project created and deployed
- [ ] Environment variables set correctly
- [ ] Database migrations ran successfully
- [ ] API endpoints are accessible
- [ ] Database seeded with sample data
- [ ] Django admin accessible

---

## Troubleshooting

### If Build Fails:

1. Check **"Deployments"** → **"View Logs"**
2. Common issues:
   - Missing environment variables
   - Incorrect root directory
   - Python version mismatch

### If Database Connection Fails:

1. Verify `DATABASE_URL` is correct
2. Check Railway PostgreSQL service is running
3. Run migrations manually:
   ```bash
   railway run python manage.py migrate
   ```

### If CORS Errors:

1. Update `CORS_ALLOWED_ORIGINS` in Railway variables
2. Add your frontend URL
3. Redeploy the service

---

## Next Steps After Deployment

1. **Update Frontend**
   - Set `NEXT_PUBLIC_API_URL` to your Railway URL
   - Deploy frontend to Vercel

2. **Update CORS**
   - Add your Vercel frontend URL to `CORS_ALLOWED_ORIGINS`
   - Redeploy Railway service

3. **Monitor**
   - Check Railway logs regularly
   - Set up monitoring if needed

---

## Useful Commands

```bash
# Railway CLI
railway login
railway link
railway logs
railway run python manage.py <command>
railway open  # Opens Railway dashboard
railway variables  # List environment variables

# Git Commands
git status
git log
git remote -v
```

---

## Summary

1. ✅ Code is ready in `d:\task management`
2. ⏳ Push to GitHub (use one of the 3 options above)
3. ⏳ Deploy to Railway (follow Part 2 steps)
4. ⏳ Test API endpoints
5. ⏳ Update frontend with API URL
6. ⏳ Deploy frontend to Vercel

**Your Railway database is already set up and ready to use!** 🎉
