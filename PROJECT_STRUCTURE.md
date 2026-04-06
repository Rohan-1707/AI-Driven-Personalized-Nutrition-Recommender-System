# 🥗 AI-Driven Personalized Nutrition Recommender System
## Complete Project Structure

```
nutrition-recommender/
├── backend/
│   ├── main.py                    # FastAPI app entry point
│   ├── config.py                  # Environment configuration
│   ├── database.py                # DB connection & session
│   ├── requirements.txt           # Python dependencies
│   ├── .env.example               # Environment variable template
│   │
│   ├── auth/
│   │   ├── __init__.py
│   │   ├── router.py              # /auth/signup, /auth/login
│   │   ├── models.py              # SQLAlchemy User model
│   │   ├── schemas.py             # Pydantic request/response schemas
│   │   └── utils.py               # JWT, password hashing
│   │
│   ├── users/
│   │   ├── __init__.py
│   │   ├── router.py              # /user/profile GET & POST
│   │   ├── models.py              # UserProfile SQLAlchemy model
│   │   └── schemas.py             # Pydantic schemas
│   │
│   ├── recommendations/
│   │   ├── __init__.py
│   │   ├── router.py              # /recommendation GET
│   │   ├── engine.py              # Recommendation logic
│   │   └── meal_plans.py          # Meal plan database/generator
│   │
│   ├── admin/
│   │   ├── __init__.py
│   │   └── router.py              # /admin/users, /admin/retrain
│   │
│   └── ml/
│       ├── __init__.py
│       ├── model.py               # ML model class
│       ├── train.py               # Training script
│       ├── data_processor.py      # Feature engineering
│       └── models/                # Saved model files (joblib)
│           └── .gitkeep
│
├── frontend/
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   │
│   └── src/
│       ├── main.jsx               # App entry point
│       ├── App.jsx                # Root component + routing
│       ├── index.css              # Global styles + Tailwind
│       │
│       ├── api/
│       │   ├── axios.js           # Axios instance + interceptors
│       │   ├── authApi.js         # Auth API calls
│       │   ├── userApi.js         # User/profile API calls
│       │   └── adminApi.js        # Admin API calls
│       │
│       ├── context/
│       │   ├── AuthContext.jsx    # Auth state + JWT management
│       │   └── ThemeContext.jsx   # Dark/light mode
│       │
│       ├── hooks/
│       │   ├── useAuth.js         # Auth hook
│       │   └── useRecommendation.js
│       │
│       ├── pages/
│       │   ├── Login.jsx
│       │   ├── Signup.jsx
│       │   ├── Dashboard.jsx      # Main user dashboard
│       │   ├── Profile.jsx        # Profile input form
│       │   ├── MealPlanner.jsx    # Meal plan view
│       │   └── admin/
│       │       ├── AdminDashboard.jsx
│       │       └── AdminUsers.jsx
│       │
│       └── components/
│           ├── layout/
│           │   ├── Navbar.jsx
│           │   ├── Sidebar.jsx
│           │   └── ProtectedRoute.jsx
│           ├── dashboard/
│           │   ├── CalorieCard.jsx
│           │   ├── MacroChart.jsx
│           │   ├── ProgressRing.jsx
│           │   └── RecommendationCard.jsx
│           ├── meals/
│           │   ├── MealCard.jsx
│           │   └── NutrientBadge.jsx
│           └── ui/
│               ├── Button.jsx
│               ├── Input.jsx
│               ├── Card.jsx
│               └── Spinner.jsx
│
├── database/
│   └── schema.sql                 # PostgreSQL schema
│
├── docker-compose.yml             # Full stack orchestration
├── README.md
└── .gitignore
```
