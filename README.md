# 🥗 NutriAI — AI-Driven Personalized Nutrition Recommender

A full-stack web application that provides personalized diet and nutrition recommendations using machine learning.

---

## 🛠 Tech Stack

| Layer      | Technology                                      |
|------------|-------------------------------------------------|
| Frontend   | React 18, Vite, Tailwind CSS, Framer Motion, Chart.js |
| Backend    | Python 3.11, FastAPI, SQLAlchemy                |
| ML         | scikit-learn, NumPy, Pandas, Joblib             |
| Database   | SQLite (dev) / PostgreSQL (prod)                |
| Auth       | JWT (python-jose + passlib/bcrypt)              |
| Deploy     | Docker + docker-compose                         |

---

## 🚀 Quick Start (Local Dev — No Docker)

### 1. Clone & navigate
```bash
git clone <repo-url>
cd nutrition-recommender
```

### 2. Backend setup
```bash
cd backend

# Create a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Copy env file and edit if needed
cp .env.example .env

# Train the initial ML model (takes ~30s)
python -m ml.train

# Start FastAPI server
uvicorn main:app --reload --port 8000
```

API docs will be available at: http://localhost:8000/docs

### 3. Frontend setup
```bash
cd frontend

# Install Node dependencies
npm install

# Start Vite dev server
npm run dev
```

App will be available at: http://localhost:5173

---

## 🐳 Docker Compose (Recommended)

```bash
# Build and start all services (DB + Backend + Frontend)
docker-compose up --build

# Run in background
docker-compose up -d --build

# Stop all services
docker-compose down

# Stop and remove volumes (reset DB)
docker-compose down -v
```

Services:
- Frontend:  http://localhost:5173
- Backend:   http://localhost:8000
- API Docs:  http://localhost:8000/docs
- DB:        localhost:5432

---

## 🔑 Default Credentials

After setup, create an admin user by either:

**Option A — via API (signup then manually set role in DB):**
```bash
curl -X POST http://localhost:8000/auth/signup \
  -H "Content-Type: application/json" \
  -d '{"name":"Admin","email":"admin@nutriai.com","password":"Admin@1234"}'

# Then update role in SQLite:
sqlite3 nutriai.db "UPDATE users SET role='admin' WHERE email='admin@nutriai.com';"
```

**Option B — PostgreSQL:**
```sql
UPDATE users SET role = 'admin' WHERE email = 'admin@nutriai.com';
```

---

## 📁 Project Structure

```
nutrition-recommender/
├── backend/
│   ├── main.py           # FastAPI app
│   ├── config.py         # Settings
│   ├── database.py       # SQLAlchemy setup
│   ├── auth/             # JWT auth
│   ├── users/            # Profile CRUD
│   ├── recommendations/  # AI engine + meal plans
│   ├── admin/            # Admin routes
│   └── ml/               # ML model training & inference
├── frontend/
│   └── src/
│       ├── pages/        # Route pages
│       ├── components/   # Reusable UI
│       ├── context/      # Auth + Theme state
│       └── api/          # Axios client
└── database/
    └── schema.sql        # PostgreSQL schema
```

---

## 🔌 API Endpoints

| Method | Path                  | Auth     | Description                    |
|--------|-----------------------|----------|--------------------------------|
| POST   | /auth/signup          | Public   | Register new user              |
| POST   | /auth/login           | Public   | Login, returns JWT             |
| GET    | /user/profile         | User     | Get health profile             |
| POST   | /user/profile         | User     | Create/update health profile   |
| GET    | /recommendation       | User     | Get AI nutrition recommendation|
| GET    | /admin/users          | Admin    | List all users                 |
| GET    | /admin/stats          | Admin    | Aggregate stats                |
| POST   | /admin/retrain        | Admin    | Retrain ML model               |
| DELETE | /admin/users/{id}     | Admin    | Deactivate user                |

---

## 🤖 ML Pipeline

```
User Profile Input
      │
      ▼
Feature Engineering (ml/data_processor.py)
  • BMI = weight / height²
  • BMR = Mifflin-St Jeor equation
  • TDEE = BMR × activity multiplier
  • Target calories = TDEE ± goal delta
  • Feature vector: [age, gender, weight, height, BMI, BMR, TDEE, activity, goal]
      │
      ▼
StandardScaler (ml/models/scaler.joblib)
      │
      ├──▶ Random Forest Classifier → Meal Tier (light / standard / high-performance)
      │
      └──▶ Gradient Boosting Regressor → Fine-tuned calorie target
      │
      ▼
Blended Output (70% formula + 30% ML)
      │
      ▼
Macro Breakdown + Meal Plan Selection
```

---

## 🎨 UI Features

- ✅ Dark mode (default) with light mode toggle
- ✅ Animated page transitions (Framer Motion)
- ✅ Responsive sidebar layout
- ✅ Live BMI preview on profile form
- ✅ Doughnut chart for macro breakdown
- ✅ Bar chart for weekly calorie tracking
- ✅ BMI gauge ring
- ✅ Meal planner with refresh (random selection)
- ✅ Admin user table with search & deactivate
- ✅ Admin ML retrain with live metrics

---

## 🔒 Security Notes

For production deployment:
1. Change `SECRET_KEY` in `.env` to a long random string
2. Use PostgreSQL instead of SQLite
3. Set `DEBUG=False`
4. Configure HTTPS and proper CORS origins
5. Use environment variables for all secrets (never commit `.env`)
6. Add rate limiting to auth endpoints
7. Consider Celery for async ML retraining

---

## 📄 License

MIT
