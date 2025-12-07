# AdaptiPlan - Intelligent Employee Task Scheduling System

AdaptiPlan is an AI-powered employee-task scheduling system that combines machine learning predictions with constraint-based optimization to intelligently assign employees to tasks while respecting skills, availability, priorities, and dependencies.

## 🎯 Project Overview

AdaptiPlan uses a hybrid approach:
- **Machine Learning Model**: Predicts valid employee-task assignments based on historical data and features
- **Constraint-Based Optimization**: Uses Google OR-Tools to generate optimal schedules respecting business rules
- **Feedback Loop**: Continuously improves predictions through user feedback and model retraining

## 🏗️ Architecture

The project consists of three main components:

### 1. ML Part (`ML part/`)
Machine learning backend for predicting employee-task assignments.

**Key Files:**
- `ml_predict.py` - Makes predictions using trained model
- `ml_utils.py` - Data preprocessing utilities (MultiLabelBinarizer for skills/availability)
- `model_train.ipynb` / `model_train2.ipynb` - Jupyter notebooks for model training
- `retrain_model.py` - Retrains model with feedback data
- `server.py` - Flask API server for feedback collection and model retraining
- `trained_model.pkl` / `smart_scheduler_model.pkl` - Trained RandomForestClassifier models

**Features:**
- RandomForestClassifier for classification
- Multi-label encoding for skills and availability
- Feature engineering (task duration, priority, etc.)
- Model persistence and loading

### 2. Google OR-Tools (`Google or tools/`)
Constraint programming scheduler using Google OR-Tools CP-SAT solver.

**Key Files:**
- `smart_scheduler.py` - Hourly scheduling with availability constraints
- `smart_scheduler_days.py` - Day-based scheduling for longer tasks
- `basic_scheduler.py` - Basic scheduling implementation
- `dataset/` - JSON datasets with employees, tasks, and rules
- `index.html` / `schedule.html` - Calendar visualization UI

**Constraints Handled:**
- ✅ Skill matching (required skills with minimum levels)
- ✅ Employee availability (weekly patterns, time slots)
- ✅ Task dependencies (precedence relationships)
- ✅ Task priorities (high/medium/low)
- ✅ No overlapping assignments for employees
- ✅ Duration constraints

**Optimization:**
- Maximizes priority-weighted task assignments
- Minimizes unassigned tasks
- Respects all hard constraints

### 3. Feedback Loop (`feedback loop/`)
Continuous learning system that improves model predictions based on user feedback.

**Key Files:**
- `feedback_system.py` - Core feedback collection and model retraining logic
- `model.py` - Model building and training functions
- `preprocessing.py` - Custom MultiHotEncoder for list-based features
- `feedback_history.csv` - Stores user feedback records
- `model_metadata.json` - Tracks retraining history and statistics

**Features:**
- Records user ratings on assignments (valid/invalid)
- Retrains model incorporating feedback data
- Configurable retraining frequency (daily/weekly/monthly/on-demand)
- Metadata tracking for model versioning

## 🔧 Tech Stack

### Backend
- **Python 3.x**
- **Scikit-learn** - RandomForestClassifier for ML predictions
- **Google OR-Tools** - CP-SAT solver for constraint optimization
- **Flask** - REST API for feedback collection and model retraining
- **Pandas** - Data manipulation and preprocessing
- **NumPy** - Numerical computations
- **Joblib** - Model serialization

### Frontend
- **React** - UI components (RetrainModelButton.jsx)
- **HTML/CSS** - Calendar visualization

### Data Storage
- **CSV** - Feedback history, training datasets
- **JSON** - Configuration, datasets, model metadata
- **Pickle** - Serialized models and encoders

## 📁 Project Structure

```
HTF-C13/
├── ML part/                    # Machine learning components
│   ├── ml_predict.py           # Prediction script
│   ├── ml_utils.py             # Preprocessing utilities
│   ├── server.py               # Flask API server
│   ├── retrain_model.py        # Model retraining logic
│   ├── model_train*.ipynb      # Training notebooks
│   ├── trained_model.pkl       # Saved models
│   └── *.pkl                   # Encoders and binarizers
│
├── Google or tools/            # Constraint-based scheduling
│   ├── smart_scheduler.py      # Hourly scheduler
│   ├── smart_scheduler_days.py # Day-based scheduler
│   ├── basic_scheduler.py      # Basic implementation
│   ├── dataset/                # JSON datasets
│   │   ├── data.json
│   │   ├── datafiveempsixtask.json
│   │   └── testdataformodel.json
│   ├── index.html              # Calendar UI
│   └── scheduler-ui/           # React frontend
│
├── feedback loop/              # Feedback and retraining system
│   ├── feedback_system.py      # Main feedback logic
│   ├── model.py                # Model training
│   ├── preprocessing.py        # Custom encoders
│   ├── feedback_history.csv    # Feedback records
│   └── model_metadata.json     # Retraining metadata
│
└── README.md                   # This file
```

## 🚀 Getting Started

### Prerequisites
```bash
pip install pandas numpy scikit-learn flask joblib ortools
```

### Running the ML Prediction Server
```bash
cd "ML part"
python server.py
```
Server runs on `http://localhost:5000`

### API Endpoints

#### POST `/api/feedback`
Collect user feedback on assignments.
```json
{
  "assignment_id": "A1",
  "employee_id": "E1",
  "task_id": "T1",
  "user_rating": 1,
  "feedback_text": "Good match"
}
```

#### POST `/api/retrain`
Trigger model retraining with collected feedback.
```json
{
  "message": "Model retrained successfully!"
}
```

### Running the Scheduler
```bash
cd "Google or tools"
python smart_scheduler.py
# or
python smart_scheduler_days.py
```

### Making Predictions
```bash
cd "ML part"
python ml_predict.py
```

## 📊 Data Format

### Employee Schema
```json
{
  "empId": "E1",
  "name": "Alice",
  "skills": [
    {"skillName": "python", "level": 4}
  ],
  "availabilityPatterns": [
    {
      "type": "weekly",
      "days": [0, 1, 2, 3, 4],
      "startTime": "09:00",
      "endTime": "17:00"
    }
  ],
  "employmentType": "full-time"
}
```

### Task Schema
```json
{
  "taskId": "T1",
  "name": "Develop API",
  "priority": "high",
  "estimatedDurationHours": 8,
  "requiredSkills": [
    {"skillName": "python", "minLevel": 3}
  ],
  "dependencies": ["T0"]
}
```

## 🔄 Workflow

1. **Training**: Train ML model on historical assignment data
2. **Prediction**: Use ML model to predict valid employee-task pairs
3. **Scheduling**: Use OR-Tools to generate optimal schedule respecting constraints
4. **Feedback**: Collect user feedback on assignments
5. **Retraining**: Periodically retrain model with feedback data
6. **Iteration**: Continuously improve predictions

## 🎓 Key Features

✅ **Intelligent Assignment**: ML model learns from patterns in employee-task compatibility  
✅ **Constraint Satisfaction**: Ensures all business rules are respected  
✅ **Priority Optimization**: Maximizes high-priority task assignments  
✅ **Continuous Learning**: Improves over time with user feedback  
✅ **Flexible Scheduling**: Supports both hourly and day-based scheduling  
✅ **Skill Matching**: Ensures employees have required skills at appropriate levels  
✅ **Availability Respect**: Honors employee availability patterns  
✅ **Dependency Handling**: Enforces task precedence relationships  

## 📝 Notes

- Model paths in some files contain hardcoded absolute paths that may need updating
- The feedback system supports configurable retraining frequencies
- Multiple scheduler implementations available for different use cases
- Calendar UI provides visual representation of schedules

## 👤 Developer Role

Developed the AI/ML backend of AdaptiPlan:
- ✅ Designed machine learning model for intelligent employee-task assignment
- ✅ Implemented feedback loop for continuous model improvement
- ✅ Integrated Google OR-Tools for rule-based constraint scheduling
- ✅ Supported frontend calendar logic and API endpoints for real-time interaction
