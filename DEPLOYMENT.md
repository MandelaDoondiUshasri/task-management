# 🚀 Quick Deployment Guide

## Prerequisites Checklist
- ✅ PostgreSQL database on Railway (already configured)
- ✅ Django backend code complete
- ✅ Environment variables configured
- ⬜ GitHub repository setup
- ⬜ Railway project created

## Step 1: Setup Local Environment

### Create .env file in backend directory

Copy the `.env.example` file and create `.env`:

```bash
cd backend
copy .env.example .env
```

Edit `.env` with your actual credentials:
```env
SECRET_KEY=django-insecure-dev-key-change-this-in-production
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1,.railway.app

# Railway PostgreSQL Database
DATABASE_URL=postgresql://postgres:GqiOFAOqWGLEtYNnfeKIBUmYtgaSkpiM@switchback.proxy.rlwy.net:46277/railway

# Frontend CORS
CORS_ALLOWED_ORIGINS=http://localhost:3000
```

## Step 2: Test Locally

### Install dependencies
```bash
pip install -r requirements.txt
```

### Run migrations
```bash
python manage.py makemigrations
python manage.py migrate
```

### Create superuser (optional)
```bash
python manage.py createsuperuser
```

### Seed database with sample data
```bash
python manage.py seed_tasks
```

### Start server
```bash
python manage.py runserver
```

Test the API:
- Visit: http://localhost:8000/api/tasks/
- Admin: http://localhost:8000/admin/

## Step 3: Push to GitHub

```bash
# From root directory (d:\task management)
git init
git add .
git commit -m "Complete Django backend with PostgreSQL integration"

# Add remote
git remote add origin https://github.com/MandelaDoondiUshasri/task-management.git

# Push to GitHub
git branch -M main
git push -u origin main
```

## Step 4: Deploy to Railway

### Option A: Via Railway CLI
```bash
npm install -g @railway/cli
railway login
railway link
railway up
```

### Option B: Via Railway Dashboard (Recommended)

1. **Go to Railway Dashboard**
   - Visit: https://railway.app/dashboard
   - Click "New Project"

2. **Connect GitHub Repository**
   - Select "Deploy from GitHub repo"
   - Choose: `MandelaDoondiUshasri/task-management`
   - Railway will auto-detect Django

3. **Configure Settings**
   - **Root Directory**: Set to `backend`
   - **Build Command**: `pip install -r requirements.txt`
   - **Start Command**: `gunicorn task_management.wsgi --log-file -`

4. **Set Environment Variables**
   
   In Railway dashboard, add these variables:
   
   | Variable | Value |
   |----------|-------|
   | `SECRET_KEY` | Generate a new one: `python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"` |
   | `DEBUG` | `False` |
   | `ALLOWED_HOSTS` | `.railway.app` |
   | `DATABASE_URL` | `${{Postgres.DATABASE_URL}}` (reference your existing Postgres service) |
   | `CORS_ALLOWED_ORIGINS` | Your frontend URL (e.g., `https://your-app.vercel.app`) |

5. **Link PostgreSQL Database**
   - In Railway, click "New" → "Database" → "Add PostgreSQL"
   - Or link your existing Railway PostgreSQL service
   - DATABASE_URL will be automatically set

6. **Deploy**
   - Click "Deploy"
   - Railway will:
     - Install dependencies
     - Run migrations (via Procfile release command)
     - Start gunicorn server

7. **Verify Deployment**
   - Click on your deployment URL
   - Add `/api/tasks/` to the URL
   - You should see the Django REST Framework browsable API

## Step 5: Seed Production Database

After deployment, seed the database:

```bash
# Using Railway CLI
railway run python manage.py seed_tasks

# Or via Railway dashboard
# Go to your service → Settings → Connect
# Then run: python manage.py seed_tasks
```

## Step 6: Update Frontend

Update your Next.js `.env.local`:

```env
NEXT_PUBLIC_API_URL=https://your-railway-app.railway.app/api
```

## Troubleshooting

### Database Connection Issues
```bash
# Test database connection
python manage.py check --database default

# View Django logs in Railway dashboard
```

### Migration Issues
```bash
# Reset migrations (CAUTION: destroys data)
railway run python manage.py migrate --run-syncdb

# Or makemigrations if needed
railway run python manage.py makemigrations
railway run python manage.py migrate
```

### CORS Errors
- Make sure your frontend URL is in `CORS_ALLOWED_ORIGINS`
- Restart Railway service after changing environment variables

## Production Checklist

Before going live:

- [ ] Set `DEBUG=False`
- [ ] Use strong `SECRET_KEY`
- [ ] Configure proper `ALLOWED_HOSTS`
- [ ] Set up proper `CORS_ALLOWED_ORIGINS`
- [ ] Run database migrations
- [ ] Seed database with initial data
- [ ] Test all API endpoints
- [ ] Set up monitoring/logging
- [ ] Configure domain (optional)

## Useful Railway Commands

```bash
# View logs
railway logs

# Run Django commands
railway run python manage.py <command>

# Open Railway dashboard
railway open

# Check environment variables
railway variables
```

## API Endpoints Summary

Once deployed, your API will be available at:

```
https://your-app.railway.app/api/tasks/          # List/Create tasks
https://your-app.railway.app/api/tasks/{id}/     # Get/Update/Delete task
https://your-app.railway.app/api/tasks/stats/    # Task statistics
https://your-app.railway.app/admin/              # Django admin
```

## Next Steps

1. ✅ Deploy backend to Railway
2. ✅ Configure environment variables
3. ✅ Run migrations
4. ✅ Seed database
5. ⬜ Update frontend with production API URL
6. ⬜ Deploy frontend to Vercel
7. ⬜ Test end-to-end integration

---

**Need Help?**
- Railway Docs: https://docs.railway.app
- Django Docs: https://docs.djangoproject.com
- DRF Docs: https://www.django-rest-framework.org
