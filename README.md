# ML Engineering Playbook

My personal engineering reference — built from hands-on learning, not copy-paste.

Every entry here is something I figured out, struggled with, or needed more than 10 minutes to understand. Written in my own words so I never have to re-learn it.

## How I Use This

- **While building:** I check here BEFORE Googling
- **After learning:** I add new entries the same day
- **Before interviews:** I review sections I haven't touched recently

---

## Table of Contents

- [Python & Pandas](#python--pandas)
- [Machine Learning Concepts](#machine-learning-concepts)
- [Scikit-Learn](#scikit-learn)
- [SQL for ML](#sql-for-ml)
- [FastAPI](#fastapi)
- [Docker](#docker)
- [Git](#git)
- [CI/CD](#cicd)
- [Cloud (AWS)](#cloud-aws)
- [MLOps Tools](#mlops-tools)
- [LLMs & AI Agents](#llms--ai-agents)
- [Debugging & Errors I Solved](#debugging--errors-i-solved)
- [Concepts I Can Explain Out Loud](#concepts-i-can-explain-out-loud)

---

## Python & Pandas

<!-- Example entry:
### How to handle missing values in pandas
- `df.isnull().sum()` shows count of nulls per column
- `df.fillna(value)` replaces nulls
- `df.dropna()` removes rows with nulls
- **When to use which:** If less than 5% of data is missing, dropping is fine. If more, fill with median (numbers) or mode (categories). Never fill with mean if data is skewed.
-->

---

## Machine Learning Concepts

<!-- Example entry:
### What is overfitting and how to spot it
- Training accuracy is high but test accuracy is low
- The model memorized the training data instead of learning patterns
- Fix: simpler model, more data, regularization, cross-validation
-->

---

## Scikit-Learn

<!-- Example entry:
### Train a model and evaluate it (basic pattern)
```python
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_squared_error
import numpy as np

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
model = LinearRegression()
model.fit(X_train, y_train)
predictions = model.predict(X_test)
rmse = np.sqrt(mean_squared_error(y_test, predictions))
```
-->

---

## SQL for ML

---

## FastAPI

---

## Docker

---

## Git

---

## CI/CD

---

## Cloud (AWS)

---

## MLOps Tools

---

## LLMs & AI Agents

---

## Debugging & Errors I Solved

<!-- This is the most valuable section. Every time you hit an error that takes more than 10 minutes to solve, write it here.

### Example: Docker build fails with "no module named pandas"
- **Error:** ModuleNotFoundError: No module named 'pandas'
- **Why:** requirements.txt wasn't copied into the Docker image before pip install
- **Fix:** Make sure COPY requirements.txt comes BEFORE RUN pip install in Dockerfile
-->

---

## Concepts I Can Explain Out Loud

Use this as a self-test. If you can't explain it simply, you don't understand it yet.

- [ ] What is regression?
- [ ] What is classification?
- [ ] What is train/test split and why do we need it?
- [ ] What is RMSE? What is R²?
- [ ] What is precision vs recall?
- [ ] What is overfitting?
- [ ] What is a Dockerfile?
- [ ] What is docker-compose?
- [ ] What is CI/CD?
- [ ] What is an API endpoint?

<!-- Add more as you learn -->
