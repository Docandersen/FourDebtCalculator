# Four Debts Calculator

A comprehensive web-based assessment tool for measuring organizational AI readiness by quantifying four critical forms of organizational debt: **Technical**, **Data**, **Personnel**, and **Security**.

Based on the framework from "Managing Debt in Building AI Solutions."

## 📋 Overview

The Four Debts Calculator helps organizations:

- **Assess AI Readiness**: Quantify organizational debt across four domains
- **Identify Risks**: Predict likely failure modes before scaling AI
- **Prioritize Actions**: Generate actionable recommendations with impact estimates
- **Manage Debt Strategically**: Discover debt currency exchange opportunities
- **Track Progress**: Monitor debt reduction over time

### Key Features

✅ **Multi-Level Assessments**: Quick (5-10 min), Standard (30-45 min), Deep (2-3 hours)  
✅ **Comprehensive Scoring**: ODI, SSI, HBI, AAR composite indicators  
✅ **Maturity Mapping**: Position your organization on debt maturity curves  
✅ **Smart Recommendations**: Prioritized actions organized by horizon  
✅ **Debt Currency Model**: Strategic exchanges between stable and fragile domains  
✅ **Visual Dashboards**: Interactive charts and domain portraits  

## 🏗️ Architecture

**Frontend:** React 18 + Recharts  
**Backend:** Node.js + Express + SQLite  
**Shared:** Scoring engine + Recommendations system

## 🚀 Quick Start

### Prerequisites
- Node.js 16+
- npm

### Installation

```bash
# Install backend dependencies
cd backend
npm install
cp .env.example .env

# Initialize database
npm run init-db

# Install frontend dependencies
cd ../frontend
npm install
cp .env.example .env
```

### Running

**Terminal 1 - Backend:**
```bash
cd backend
npm start
# Runs on http://localhost:3001
```

**Terminal 2 - Frontend:**
```bash
cd frontend
npm start
# Opens http://localhost:3000
```

## 📖 Using the Calculator

### 1. Setup Assessment
- Enter organization details
- Choose assessment level (Quick/Standard/Deep)
- Provide AI maturity context

### 2. Answer Questions
- Rate on 1-5 scale
- Mark "Not Applicable" if needed
- Add contextual notes

### 3. Review Results
- **ODI Score** (0-100): Overall AI readiness
- **Domain Scores**: Technical, Data, Personnel, Security
- **Composite Indicators**: SSI, HBI, AAR
- **Recommendations**: Prioritized action plan
- **Debt Exchanges**: Strategic opportunities

## 📊 Understanding Scores

### ODI (Organizational Debt Index)
- **0-30**: Critical - Do not scale
- **30-50**: High Risk - Advisory AI only
- **50-65**: Moderate - Constrained scaling
- **65-80**: Managed - Deliberate scaling OK
- **80-100**: Controlled - Autonomous AI supportable

### Domain Scores (1-5)
- **< 2.5**: Critical attention required
- **2.5-3.5**: Proactive management needed
- **3.5+**: Well-managed

## 🗂️ Project Structure

```
four-debts-calculator/
├── backend/          # Express API + SQLite
├── frontend/         # React application
└── shared/           # Questions + Scoring + Recommendations
```

## 🔧 API Endpoints

- `POST /api/organizations` - Create organization
- `POST /api/assessments` - Start assessment
- `POST /api/responses` - Save answers
- `POST /api/assessments/:id/calculate` - Generate results
- `GET /api/assessments/:id/results` - Retrieve results

## 🎯 Roadmap

- [x] MVP with standard assessment
- [ ] PDF report export
- [ ] User authentication
- [ ] Assessment history
- [ ] Continuous monitoring API
- [ ] Industry benchmarks

## 📄 License

MIT License

## 📚 Learn More

Review the functional specification document for complete framework details.

---

**Built with the Four Debts Framework**  
*Making organizational debt visible before AI fails*
