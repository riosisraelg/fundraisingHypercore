# JMJ Seoul 2027 Fundraising Platform - Setup Guide

This guide describes how to install the binary and environment dependencies for the **JMJ Seoul 2027 Fundraising Platform** (both Frontend and Backend). All dependencies are gitignored to keep the repository lightweight.

---

## Prerequisites
- **Python 3.9+** (accessible via `python3`)
- **Git**
- **Node.js v20.18+** & **npm v10+** (can be installed system-wide or locally)

---

## 1. Local Node.js Installation (If not available on system)

If you do not have Node.js installed on your system or cannot install it globally, you can set it up locally within the workspace directory:

```bash
# 1. Download Node.js v20.18.3 binary package for macOS (adjust for Apple Silicon or Intel)
# For Apple Silicon (M1/M2/M3/M4):
curl -fsSL https://nodejs.org/dist/v20.18.3/node-v20.18.3-darwin-arm64.tar.gz -o node.tar.gz

# OR for Intel Macs:
# curl -fsSL https://nodejs.org/dist/v20.18.3/node-v20.18.3-darwin-x64.tar.gz -o node.tar.gz

# 2. Extract to a local directory `.node/`
mkdir -p .node
tar -xzf node.tar.gz -C .node --strip-components=1
rm node.tar.gz

# 3. Add the local Node.js binaries to your path
export PATH="$(pwd)/.node/bin:$PATH"

# 4. Verify installation
node -v
npm -v
```

> **Tip:** You will need to run `export PATH="$(pwd)/.node/bin:$PATH"` in each new terminal session if you are using the local Node installation.

---

## 2. Frontend Setup (Vite + React)

With Node.js and npm available in your path:

```bash
# Install frontend packages
npm install
```

### Environment Config
Ensure you have the environment variables configured.
- Development: `.env.development` contains `VITE_API_URL=http://localhost:8000/api`
- Production: `.env.production` contains `VITE_API_URL=https://jmj-fundraising.onrender.com/api`

---

## 3. Backend Setup (Django + DRF)

The Django backend lives inside the `backend/` directory.

```bash
# 1. Navigate to the backend directory
cd backend

# 2. Create a Python virtual environment named 'venv'
python3 -m venv venv

# 3. Activate the virtual environment
source venv/bin/activate

# 4. Install backend dependencies
pip install -r requirements.txt
```

### Environment Config
Copy the example environment file and configure the settings (e.g., Supabase database URL, keys, settings):
```bash
cp .env.example .env
```
Open `.env` and fill in:
- `DJANGO_SECRET_KEY`: A strong secure key.
- `DATABASE_URL`: PostgreSQL connection string (e.g., from Supabase).
- Other options as described in the file.

### Database Migrations & Seeds
Run these commands within the activated virtual environment inside the `backend/` directory:

```bash
# 1. Run migrations
python manage.py migrate

# 2. Seed default categories (Income/Expense categories)
python manage.py seed_categories

# 3. Create the initial admin users
python manage.py create_initial_users
```
*Note: The default credentials created are:*
- Username: `admin`
- Password: `JMJ2027Admin!`

---

## 4. Running the Development Servers

### Start Frontend Server
From the project root:
```bash
# Ensure local node path is exported if using local Node.js
export PATH="$(pwd)/.node/bin:$PATH"

npm run dev
```
By default, the frontend runs on `http://localhost:5173`.

### Start Backend Server
From the `backend/` directory:
```bash
source venv/bin/activate
python manage.py runserver 8000
```
The backend API runs on `http://localhost:8000`.
