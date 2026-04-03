# ACEest Fitness – Assignment‑1 (v2.1.2)

## Overview
This project is a Flask‑based web implementation of **Aceestver‑2.1.2**, packaged with a complete CI/CD pipeline using Pytest, Docker, GitHub Actions, and Jenkins.

## Application Features
- Program selection: Fat Loss, Muscle Gain, Beginner
- Detailed workout and diet information per program
- Clean and responsive dark UI
- Flask application‑factory architecture

## Run Locally
```bash
pip install -r requirements.txt
python run.py
```

Open browser at:
```
http://localhost:5000
```

## Testing
```bash
pytest
```

## Docker Usage
```bash
docker build -t aceest-fitness:2.1.2 .
docker run -p 5000:5000 aceest-fitness:2.1.2
```

## CI/CD Pipeline
- **GitHub Actions:** Runs test suite and Docker build on push/pull_request
- **Jenkins:** Performs build‑time quality gate with virtualenv isolation
