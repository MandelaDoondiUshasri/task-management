# 🚀 Task Management Application

<div align="center">

![Task Management](https://img.shields.io/badge/Task-Management-blue?style=for-the-badge)
![Next.js](https://img.shields.io/badge/Next.js-16.0-black?style=for-the-badge&logo=next.js)
![Django](https://img.shields.io/badge/Django-5.0-green?style=for-the-badge&logo=django)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Railway-blue?style=for-the-badge&logo=postgresql)

**A modern, full-stack task management application with a beautiful UI/UX**

[Features](#-features) • [Tech Stack](#-tech-stack) • [Getting Started](#-getting-started) • [API Documentation](#-api-documentation) • [Deployment](#-deployment)

</div>

---

## ✨ Features

- 📋 **Complete CRUD Operations** - Create, Read, Update, and Delete tasks with ease
- 🎨 **Beautiful UI/UX** - Modern, responsive design built with Next.js and Tailwind CSS
- 🔍 **Advanced Filtering** - Filter tasks by status, priority, and category
- 📊 **Dashboard Analytics** - Real-time statistics and task overview
- 🌓 **Dark Mode** - Seamless dark/light theme switching
- ⚡ **Real-time Updates** - Instant updates with RESTful API
- 🔐 **Secure** - Built with security best practices
- 📱 **Responsive** - Works perfectly on all devices

## 🛠️ Tech Stack

### Frontend
- **Framework:** Next.js 16.0 (React 19.2)
- **Styling:** Tailwind CSS 4.1 with custom animations
- **UI Components:** Radix UI primitives
- **Icons:** Lucide React
- **Forms:** React Hook Form with Zod validation
- **State Management:** React Hooks

### Backend
- **Framework:** Django 5.0
- **API:** Django REST Framework 3.14
- **Database:** PostgreSQL (Railway)
- **CORS:** django-cors-headers
- **Server:** Gunicorn (Production)

### Deployment
- **Backend:** Railway
- **Frontend:** Vercel (Recommended)
- **Database:** Railway PostgreSQL

## 📁 Project Structure

```
task-management/
├── frontend/
│   ├── app/                    # Next.js 16 app directory
│   │   ├── page.tsx           # Dashboard page
│   │   ├── tasks/             # Task management pages
│   │   ├── completed/         # Completed tasks view
│   │   └── settings/          # Settings page
│   ├── components/            # Reusable React components
│   │   ├── ui/               # UI component library
│   │   ├── header.tsx
│   │   ├── sidebar.tsx
│   │   └── task-card.tsx
│   └── lib/                   # Utility functions
│
└── backend/
    ├── task_management/       # Django project settings
    │   ├── settings.py       # Configuration
    │   ├── urls.py           # Root URL routing
    │   └── wsgi.py           # WSGI application
    ├── tasks/                # Tasks Django app
    │   ├── models.py         # Task model
    │   ├── serializers.py    # DRF serializers
    │   ├── views.py          # API viewsets
    │   ├── urls.py           # App routing
    │   └── admin.py          # Admin interface
    ├── requirements.txt      # Python dependencies
    ├── Procfile             # Railway deployment
    └── manage.py            # Django CLI
```

## 🚀 Getting Started

### Prerequisites

- **Node.js** 18+ and pnpm
- **Python** 3.11+
- **PostgreSQL** (or use Railway database)
- **Git**

### Backend Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/MandelaDoondiUshasri/task-management.git
   cd task-management/backend
   ```

2. **Create virtual environment**
   ```bash
   python -m venv venv
   
   # Windows
   venv\Scripts\activate
   
   # macOS/Linux
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables**
   
   Create a `.env` file in the `backend` directory (copy from `.env.example`):
   ```env
   SECRET_KEY=your-secret-key-here
   DEBUG=True
   ALLOWED_HOSTS=localhost,127.0.0.1,.railway.app
   
   # Railway PostgreSQL Database URL
   DATABASE_URL=postgresql://postgres:GqiOFAOqWGLEtYNnfeKIBUmYtgaSkpiM@switchback.proxy.rlwy.net:46277/railway
   
   # Frontend URL for CORS
   CORS_ALLOWED_ORIGINS=http://localhost:3000
   ```

5. **Run database migrations**
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

6. **Create superuser (optional)**
   ```bash
   python manage.py createsuperuser
   ```

7. **Load sample data**
   ```bash
   python manage.py loaddata sample_tasks.json
   ```

8. **Start development server**
   ```bash
   python manage.py runserver
   ```

   Backend API will be available at: `http://localhost:8000`

### Frontend Setup

1. **Navigate to root directory**
   ```bash
   cd ..
   ```

2. **Install dependencies**
   ```bash
   pnpm install
   ```

3. **Configure environment variables**
   
   Create `.env.local` in the root directory:
   ```env
   NEXT_PUBLIC_API_URL=http://localhost:8000/api
   ```

4. **Start development server**
   ```bash
   pnpm dev
   ```

   Frontend will be available at: `http://localhost:3000`

## 📚 API Documentation

### Base URL
```
Development: http://localhost:8000/api
Production: https://your-railway-app.railway.app/api
```

### Endpoints

#### Tasks

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/tasks/` | List all tasks |
| POST | `/tasks/` | Create a new task |
| GET | `/tasks/{id}/` | Get task details |
| PUT | `/tasks/{id}/` | Update a task |
| PATCH | `/tasks/{id}/` | Partial update |
| DELETE | `/tasks/{id}/` | Delete a task |
| GET | `/tasks/stats/` | Get task statistics |

#### Query Parameters (GET /tasks/)

- `status` - Filter by status: `todo`, `in-progress`, `completed`
- `priority` - Filter by priority: `low`, `medium`, `high`
- `category` - Filter by category
- `search` - Search in title and description

#### Example Requests

**List all tasks**
```bash
curl http://localhost:8000/api/tasks/
```

**Filter by status**
```bash
curl http://localhost:8000/api/tasks/?status=in-progress
```

**Create a task**
```bash
curl -X POST http://localhost:8000/api/tasks/ \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Complete project documentation",
    "description": "Write comprehensive README and API docs",
    "status": "todo",
    "priority": "high",
    "due_date": "2025-01-15",
    "category": "Documentation"
  }'
```

**Update a task**
```bash
curl -X PUT http://localhost:8000/api/tasks/{task-id}/ \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Updated task title",
    "status": "completed"
  }'
```

**Delete a task**
```bash
curl -X DELETE http://localhost:8000/api/tasks/{task-id}/
```

**Get statistics**
```bash
curl http://localhost:8000/api/tasks/stats/
```

### Response Format

**Task Object**
```json
{
  "id": "uuid-here",
  "title": "Task title",
  "description": "Task description",
  "status": "todo",
  "priority": "high",
  "due_date": "Dec 31, 2024",
  "category": "Development",
  "created_at": "2024-12-29T10:30:00Z",
  "updated_at": "2024-12-29T10:30:00Z"
}
```

**Stats Object**
```json
{
  "total": 10,
  "in_progress": 3,
  "completed": 5,
  "high_priority": 2
}
```

## 🚢 Deployment

### Deploy Backend to Railway

1. **Push code to GitHub**
   ```bash
   git add .
   git commit -m "Complete Django backend implementation"
   git push origin main
   ```

2. **Create new Railway project**
   - Go to [Railway.app](https://railway.app)
   - Click "New Project"
   - Select "Deploy from GitHub repo"
   - Choose your repository

3. **Configure environment variables in Railway**
   ```
   SECRET_KEY=your-production-secret-key
   DEBUG=False
   ALLOWED_HOSTS=.railway.app
   DATABASE_URL=postgresql://... (already configured)
   CORS_ALLOWED_ORIGINS=https://your-frontend-url.vercel.app
   ```

4. **Set root directory**
   - In Railway settings, set root directory to `backend`

5. **Deploy**
   - Railway will automatically detect Procfile and deploy
   - Migrations will run automatically via the release command

### Deploy Frontend to Vercel

1. **Push to GitHub** (already done)

2. **Import to Vercel**
   - Go to [Vercel](https://vercel.com)
   - Click "New Project"
   - Import your GitHub repository

3. **Configure build settings**
   - Framework Preset: Next.js
   - Root Directory: `.` (root)

4. **Add environment variables**
   ```
   NEXT_PUBLIC_API_URL=https://your-railway-app.railway.app/api
   ```

5. **Deploy**
   - Click "Deploy"
   - Update CORS settings in Railway with your Vercel URL

## 🔧 Configuration

### Environment Variables

#### Backend (.env)
```env
SECRET_KEY=            # Django secret key
DEBUG=                 # True for development, False for production
ALLOWED_HOSTS=         # Comma-separated list of allowed hosts
DATABASE_URL=          # PostgreSQL connection string
CORS_ALLOWED_ORIGINS=  # Comma-separated list of allowed origins
```

#### Frontend (.env.local)
```env
NEXT_PUBLIC_API_URL=   # Backend API base URL
```

## 🧪 Testing

### Backend Tests
```bash
cd backend
python manage.py test tasks
```

### Frontend Tests
```bash
pnpm test
```

## 📝 Database Schema

### Task Model

| Field | Type | Description |
|-------|------|-------------|
| id | UUID | Primary key |
| title | String(200) | Task title |
| description | Text | Task description |
| status | Choice | todo, in-progress, completed |
| priority | Choice | low, medium, high |
| due_date | Date | Task due date |
| category | String(100) | Task category |
| created_at | DateTime | Creation timestamp |
| updated_at | DateTime | Last update timestamp |

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License.

## 👤 Author

**Mandela Doondi Ushasri**
- GitHub: [@MandelaDoondiUshasri](https://github.com/MandelaDoondiUshasri)

## 🙏 Acknowledgments

- Next.js team for the amazing framework
- Django and DRF communities
- Railway for seamless deployment
- Radix UI for accessible components

---

<div align="center">

**⭐ Star this repo if you find it helpful!**

Made with ❤️ using Next.js & Django

</div>
