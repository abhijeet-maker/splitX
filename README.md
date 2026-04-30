# SplitX - Expense Sharing Application

A full-stack web application for tracking and splitting shared expenses among friends and groups. Built with Flask (Backend), React (Frontend), and PostgreSQL (Database).

## 🎯 Features

- ✅ User authentication with JWT tokens
- ✅ Create and manage expense groups
- ✅ Add members to groups
- ✅ Track shared expenses with flexible splitting
- ✅ Automatic balance calculation
- ✅ Settle payments between friends
- ✅ Activity logging and expense history
- ✅ Friend management with balance tracking
- ✅ Real-time balance updates

## 📋 Project Structure

```
SplitX/
├── backend/                    # Flask REST API
│   ├── app/
│   │   ├── models/             # Database models
│   │   ├── routes/             # API endpoints (Blueprints)
│   │   ├── services/           # Business logic
│   │   ├── middleware/         # Middleware & error handling
│   │   └── __init__.py         # App factory
│   ├── config.py               # Configuration
│   ├── run.py                  # Entry point
│   └── requirements.txt        # Python dependencies
│
├── frontend/                   # React + Vite
│   ├── src/
│   │   ├── services/           # API client
│   │   ├── components/         # Reusable components
│   │   ├── pages/              # Page components
│   │   ├── hooks/              # Custom hooks
│   │   ├── context/            # Context API
│   │   ├── App.jsx             # Root component
│   │   └── main.jsx            # Entry point
│   ├── public/                 # Static assets
│   ├── package.json            # Dependencies
│   ├── vite.config.js          # Vite configuration
│   └── tailwind.config.js      # Tailwind config
│
├── docs/                       # Documentation
│   ├── API.md                  # API documentation
│   ├── DATABASE.md             # Database schema
│   └── SETUP.md                # Setup instructions
│
└── docker-compose.yml          # Docker setup (optional)
```

## 🚀 Quick Start

### Prerequisites

- Python 3.9+
- Node.js 16+
- PostgreSQL 12+
- pip & npm

### Backend Setup

```bash
cd backend

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Create .env file
cp .env.example .env

# Configure your database in .env
# DATABASE_URL=postgresql://user:password@localhost:5432/splitx

# Initialize database
flask db upgrade

# Run server
python run.py
```

Backend will be available at `http://localhost:5000`

### Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Create .env file
echo "VITE_API_BASE_URL=http://localhost:5000" > .env.local

# Run development server
npm run dev
```

Frontend will be available at `http://localhost:5173`

## 📚 API Documentation

See [docs/API.md](docs/API.md) for complete API documentation.

### Key Endpoints

```
Authentication:
  POST   /api/auth/register        # Register new user
  POST   /api/auth/login           # Login user
  GET    /api/auth/me              # Get current user (protected)
  POST   /api/auth/refresh         # Refresh token
  POST   /api/auth/logout          # Logout

Groups:
  GET    /api/groups               # List user's groups
  POST   /api/groups               # Create group
  GET    /api/groups/<id>          # Get group details
  PUT    /api/groups/<id>          # Update group
  DELETE /api/groups/<id>          # Delete group
  GET    /api/groups/<id>/balance  # Get group balances

Members:
  GET    /api/groups/<id>/members           # List group members
  POST   /api/groups/<id>/members           # Add member
  DELETE /api/groups/<id>/members/<mid>    # Remove member

Expenses:
  GET    /api/groups/<id>/expenses         # List expenses
  POST   /api/groups/<id>/expenses         # Add expense
  PUT    /api/groups/<id>/expenses/<eid>  # Update expense
  DELETE /api/groups/<id>/expenses/<eid>  # Delete expense

Friends:
  GET    /api/friends              # List friends
  POST   /api/friends              # Add friend
  DELETE /api/friends/<id>         # Remove friend

Activity:
  GET    /api/activities           # List activities
```

## 📖 Database Schema

See [docs/DATABASE.md](docs/DATABASE.md) for detailed schema.

### Core Models

- **User**: Authentication & profiles
- **Group**: Expense groups (Home, Trip, Other)
- **Member**: Group participants
- **Expense**: Shared expenses with split details
- **Activity**: Action logging for transparency
- **Friend**: Direct user relationships with balance tracking

## 🔐 Authentication

- JWT token-based authentication
- Secure password hashing with Werkzeug
- Protected endpoints require valid JWT token
- Token refresh mechanism
- CORS support for frontend

## 📊 Balance Calculation

The system uses a straightforward algorithm:

```
User Balance = Σ(Expenses Paid) - Σ(User's Share)

Positive balance: User is owed money
Negative balance: User owes money
```

## 🛠️ Development

### Running Tests

```bash
cd backend
pytest
```

### Code Style

```bash
# Backend
cd backend
black .
flake8 app/

# Frontend
cd frontend
npm run lint
npm run format
```

### Environment Variables

**Backend (.env)**
```
FLASK_ENV=development
FLASK_DEBUG=True
DATABASE_URL=postgresql://user:password@localhost:5432/splitx
JWT_SECRET_KEY=your-secret-key-here
JWT_ALGORITHM=HS256
```

**Frontend (.env.local)**
```
VITE_API_BASE_URL=http://localhost:5000
```

## 📦 Dependencies

### Backend
- Flask 3.0.0
- Flask-CORS 4.0.0
- Flask-SQLAlchemy 3.1.1
- Flask-JWT-Extended 4.5.3
- Flask-Migrate 4.0.5
- psycopg2-binary 2.9.9
- python-dotenv 1.0.0
- Werkzeug 3.0.0

### Frontend
- React 18.x
- Vite 5.x
- Tailwind CSS 3.x
- Axios
- React Router v6

## 🚢 Deployment

See [docs/SETUP.md](docs/SETUP.md) for deployment instructions.

### Quick Deployment

**Docker**:
```bash
docker-compose up -d
```

**Heroku**:
```bash
heroku create splitx-app
heroku addons:create heroku-postgresql:hobby-dev
git push heroku main
```

## 🐛 Troubleshooting

### Database Connection Error
```bash
# Check PostgreSQL is running
# Update DATABASE_URL in .env
# Create database: createdb splitx
```

### Port Already in Use
```bash
# Backend (port 5000)
lsof -i :5000
kill -9 <PID>

# Frontend (port 5173)
lsof -i :5173
kill -9 <PID>
```

### CORS Issues
```bash
# Ensure backend has CORS enabled
# Check VITE_API_BASE_URL in frontend .env.local
```

## 📖 Documentation

- [API Documentation](docs/API.md)
- [Database Schema](docs/DATABASE.md)
- [Setup Guide](docs/SETUP.md)
- [Contributing Guidelines](CONTRIBUTING.md)

## 📝 License

MIT License - see LICENSE file for details

## 👥 Authors

- **Abhijeet** - Initial development

## 🤝 Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) first.

## 📞 Support

For issues and questions, please:
1. Check existing GitHub issues
2. Create a new issue with detailed description
3. Include steps to reproduce
4. Attach relevant logs or screenshots

---

**Happy Expense Splitting! 💰**
