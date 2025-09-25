# Backend Setup & DORA Metrics

This page explains how to set up the backend of **DevX360** and how DORA metrics are collected and processed.  

---

## Backend Setup

The backend is built with **Node.js + Express**, connected to **MongoDB** for storage, and uses the **GitHub API** + **OpenAI** for data collection and insights.

### 1. Prerequisites
- Node.js (v18+)
- MongoDB (local or Atlas)
- GitHub Personal Access Token
- OpenAI API Key

### 2. Installation
```bash
# Clone repository
git clone https://github.com/COS301-SE-2025/DevX360.git
cd DevX360/backend

# Install dependencies
npm install

# Run in dev mode
npm run dev

---

## 📂 Database Schema (MongoDB)

The backend uses **MongoDB** to persist metric snapshots and project data.  
Collections currently used:

1. **users**  
   - Stores authentication info (if enabled in future).  
   - Fields: `userId`, `email`, `githubUsername`

2. **repositories**  
   - Tracks connected GitHub repos.  
   - Fields: `repoId`, `name`, `owner`, `lastSynced`

3. **metrics**  
   - Stores calculated DORA metrics over time.  
   - Fields:  
     - `repoId` (linked to repositories)  
     - `deploymentFrequency`  
     - `leadTime`  
     - `meanTimeToRecovery`  
     - `changeFailureRate`  
     - `timestamp`

4. **insights**  
   - AI-generated recommendations based on metric trends.  
   - Fields: `repoId`, `summary`, `recommendations`, `createdAt`

---

This schema allows **historical trend analysis** and keeps the backend extensible for new metrics or AI features.  

##  Troubleshooting

- **MongoDB not connecting** → Check `MONGO_URI` in `.env`.  
- **GitHub API rate limit hit** → Use a personal access token.  
- **OpenAI insights not working** → Verify `OPENAI_API_KEY`.  
- **Port already in use** → Change `PORT` in `.env`.  

##  API Endpoints

| Endpoint               | Method | Description |
|-------------------------|--------|-------------|
| `/api/metrics`         | GET    | Fetch latest DORA metrics |
| `/api/metrics/history` | GET    | Fetch historical metric snapshots |
| `/api/insights`        | GET    | Get AI-driven recommendations |
| `/api/github/sync`     | POST   | Manually trigger GitHub data sync |

**Example:**
```bash
curl http://localhost:5000/api/metrics


##  Future Improvements
- Add authentication & multi-team support  
- Add more metrics (e.g., PR Review Time, Issue Cycle Time)  
- Enhance logging & monitoring (Winston, Prometheus)  
- Improve error handling and retry logic for GitHub API rate limits  

