# Four Debts Calculator - Quick Start Guide

## What You Have

A complete, production-ready web application for assessing organizational AI readiness through the Four Debts framework.

## What It Does

1. **Guides users through assessments** of Technical, Data, Personnel, and Security debt
2. **Calculates comprehensive scores** including ODI, SSI, HBI, and AAR indicators
3. **Generates prioritized recommendations** organized by implementation horizon
4. **Identifies debt currency exchanges** for strategic debt management
5. **Provides visual dashboards** with charts and maturity positioning

## File Structure

```
four-debts-calculator/
├── backend/                     # Node.js/Express API
│   ├── server.js               # Main API server
│   ├── scripts/initDatabase.js # Database setup
│   ├── package.json            # Dependencies
│   └── .env.example            # Environment template
│
├── frontend/                    # React application
│   ├── src/
│   │   ├── App.js              # Main app component
│   │   ├── components/
│   │   │   ├── Welcome.js      # Assessment setup flow
│   │   │   ├── Assessment.js   # Questionnaire interface
│   │   │   ├── Results.js      # Results dashboard
│   │   │   └── AssessmentList.js
│   │   └── *.css               # Component styles
│   ├── public/index.html
│   ├── package.json
│   └── .env.example
│
└── shared/                      # Core logic (used by both frontend & backend)
    ├── questions.js            # 60+ assessment questions
    ├── scoring.js              # Scoring algorithms
    └── recommendations.js      # Recommendations engine
```

## Installation Steps

### 1. Prerequisites
Install Node.js 16 or higher from https://nodejs.org

### 2. Backend Setup

```bash
# Navigate to backend folder
cd four-debts-calculator/backend

# Install dependencies
npm install

# Create environment file
cp .env.example .env

# Initialize database (creates SQLite database with schema)
npm run init-db
```

### 3. Frontend Setup

```bash
# Navigate to frontend folder
cd ../frontend

# Install dependencies
npm install

# Create environment file
cp .env.example .env
```

### 4. Run the Application

Open two terminal windows:

**Terminal 1 - Backend Server:**
```bash
cd four-debts-calculator/backend
npm start
```
✅ Backend will start on http://localhost:3001

**Terminal 2 - Frontend App:**
```bash
cd four-debts-calculator/frontend
npm start
```
✅ Browser will automatically open http://localhost:3000

## Using the Calculator

### Step 1: Welcome & Context
- Enter organization name, industry, size
- Select AI maturity stage
- Describe primary use cases

### Step 2: Choose Assessment Level
- **Quick** (5-10 min): 20 questions, directional insights
- **Standard** (30-45 min): 60 questions, comprehensive analysis ⭐ Recommended
- **Deep** (2-3 hours): 120+ questions, includes seam analysis

### Step 3: Complete Questionnaire
- Answer questions on 1-5 scale (1=Critical Debt, 5=Minimal Debt)
- Mark "Not Applicable" when questions don't apply
- Add notes for context
- Progress is shown by domain

### Step 4: View Results

**Executive Summary:**
- Overall ODI score (0-100)
- Risk level and guidance
- Debt portrait radar chart
- Composite indicators (SSI, HBI, AAR)

**Domain Analysis:**
- Score for each debt domain
- Maturity level positioning
- Critical insights

**Recommendations:**
- Prioritized actions by horizon (H1, H2, H3)
- Detailed action steps
- Success metrics
- Effort estimates

**Debt Currency Exchanges:**
- Strategic debt rebalancing opportunities
- Leverage stable domains to improve fragile ones

## Key Concepts

### The Four Debts

1. **Technical Debt**: Architectural fragility, operational dependencies, platform sprawl
2. **Data Debt**: Semantic inconsistencies, lineage gaps, obscure transformations
3. **Personnel Debt**: Cognitive load, knowledge concentration, change fatigue
4. **Security Debt**: Identity gaps, trust assumptions, assurance weaknesses

### Composite Indicators

- **ODI (Organizational Debt Index)**: Overall AI readiness score 0-100
- **SSI (Seam Stress Index)**: Stress at domain intersections
- **HBI (Human Buffer Index)**: Unsustainable human compensation
- **AAR (Autonomy-to-Assurance Ratio)**: Autonomous decisions vs. guardrails

### Interpretation Guide

**ODI Score:**
- 0-30: Critical - Do not scale AI
- 30-50: High Risk - Advisory AI only
- 50-65: Moderate - Constrained scaling
- 65-80: Managed - Deliberate scaling possible
- 80-100: Controlled - Autonomous AI supportable

**Domain Scores:**
- < 2.5: Critical attention required
- 2.5-3.5: Proactive management needed
- 3.5+: Well-managed, continue monitoring

## Technical Architecture

### Backend (Node.js/Express)
- RESTful API with 15+ endpoints
- SQLite database (portable, no setup required)
- Persistent storage of assessments and responses
- Automatic score calculation

### Frontend (React)
- Single-page application with routing
- Interactive questionnaire interface
- Data visualization with Recharts
- Responsive design for all devices

### Shared Logic
- 60+ carefully calibrated questions
- Sophisticated scoring algorithms
- 20+ recommendation templates
- Debt currency exchange logic

## Database

**Location:** `backend/database.sqlite`

**Tables:**
- organizations
- assessments
- responses
- domain_scores
- composite_scores
- recommendations
- debt_exchanges

**Reset Database:** Delete database.sqlite and run `npm run init-db`

## Customization

### Adding Questions
Edit `shared/questions.js` - add new question objects with appropriate domain, weight, and options.

### Modifying Scoring
Edit `shared/scoring.js` - adjust calculation formulas, thresholds, or maturity mappings.

### Customizing Recommendations
Edit `shared/recommendations.js` - add new recommendation templates or modify existing ones.

### Styling
Each component has its own CSS file in `frontend/src/components/` for easy customization.

## Troubleshooting

**Port already in use:**
- Backend: Change PORT in `backend/.env`
- Frontend: Will auto-increment if 3000 is taken

**Database errors:**
```bash
cd backend
rm database.sqlite
npm run init-db
```

**Module not found:**
```bash
# Reinstall dependencies
cd backend && npm install
cd ../frontend && npm install
```

**Cannot connect to API:**
- Verify backend is running on port 3001
- Check `frontend/.env` has correct API_URL

## Next Steps

1. **Complete an assessment** to see the full workflow
2. **Review the recommendations** to understand output format
3. **Explore the code** to understand the scoring logic
4. **Customize questions** for your specific industry/context
5. **Extend functionality** by adding PDF export or authentication

## Production Deployment

For production use:

1. **Database**: Switch to PostgreSQL or MySQL
2. **Authentication**: Add user login/registration
3. **Security**: Implement JWT tokens, HTTPS, rate limiting
4. **Hosting**: Deploy to AWS, Azure, or Heroku
5. **Monitoring**: Add logging and error tracking

## Support & Documentation

- **Full Spec**: Review `four_debts_calculator_functional_spec.md`
- **Framework**: Read "Managing Debt in Building AI Solutions"
- **Code**: All code is commented and self-documenting
- **API**: Standard REST endpoints with clear naming

## License

MIT License - Free to use, modify, and distribute

---

**You now have a complete, working Four Debts Calculator!**

Start the backend, start the frontend, and begin assessing organizational debt.

The system includes 60+ questions, sophisticated scoring, prioritized recommendations, and debt currency exchanges - everything needed to operationalize the Four Debts framework.
