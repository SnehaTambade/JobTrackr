# JobTrackr — Job Application Tracker

A simple full‑stack project to track your job applications. Built with **.NET 6 Web API**, **React + TypeScript (Vite)**, **EF Core**, and **Clean-ish** layering.

## ✨ Features
- Create, read, update, delete job applications
- Fields: Job Title, Company, Status, Applied Date, Notes
- Filter by status and sort by most recent
- Simple analytics chart (by status)
- CORS-enabled API for local frontend dev
- Swagger UI for quick testing

## 🧱 Project Layout
```
JobTrackr/
├─ backend/                  # .NET 6 Web API
│  ├─ JobTrackr.API/
│  ├─ JobTrackr.Domain/
│  ├─ JobTrackr.Infrastructure/
│  └─ JobTrackr.Application/ (placeholder)
└─ frontend/                 # React + TS (Vite)
```

---

## 🚀 Getting Started (Backend)

### 1) Prerequisites
- .NET 6 SDK
- SQL Server (local) or change the connection string to use SQLite

### 2) Configure DB
The default connection string points to a local SQL Server instance:
```
backend/JobTrackr.API/appsettings.json
```
Adjust as needed.

### 3) Restore & Run
From the `backend/JobTrackr.API` folder:
```bash
dotnet restore
dotnet run
```
- Swagger should be available at: `https://localhost:5001/swagger` or `http://localhost:5000/swagger`

> Optional: Create EF Core migrations  
> From `backend/JobTrackr.API`:
> ```bash
> dotnet tool install --global dotnet-ef
> dotnet ef migrations add InitialCreate -p ../JobTrackr.Infrastructure -s .
> dotnet ef database update -p ../JobTrackr.Infrastructure -s .
> ```

---

## 💻 Getting Started (Frontend)

### 1) Prerequisites
- Node 18+ and npm (or pnpm/yarn)

### 2) Install & Run
From the `frontend` folder:
```bash
npm install
npm run dev
```

The frontend reads `VITE_API_BASE_URL` from `.env.development`. Default is `http://localhost:5000`.

If your API runs on a different URL/port, create/edit:
```
frontend/.env.development
VITE_API_BASE_URL=http://localhost:5000
```

---

## 🔗 CORS Note
The API enables CORS for `http://localhost:5173` (Vite default).  
If your frontend runs elsewhere, update `Program.cs`.

---

## 📦 Build
- Backend: `dotnet publish -c Release`
- Frontend: `npm run build`

---

## 🧪 API Quick Test (curl)
```bash
curl -X POST http://localhost:5000/api/jobapplications   -H "Content-Type: application/json"   -d '{"jobTitle":"SDE","company":"Acme","status":"Applied","notes":"Referred"}'
```

---

## 🖼 Screenshots (add your own later)
- Add screenshots of list, create form, and chart for a polished README.

---

## 🔐 About AI usage
This code is provided to you. There is no metadata in the repository that says it came from an AI tool. Make this your own:
- Customize README (add your story, decisions, tradeoffs)
- Tweak UI, add a small feature, and create a sensible commit history
```