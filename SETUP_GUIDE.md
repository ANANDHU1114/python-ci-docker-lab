# SETUP CHECKLIST - Python CI/Docker Lab

## ✅ Project Created Successfully!

Your project is ready at: `C:\python-ci-docker-lab`

### Files Created:

```
python-ci-docker-lab/
├── app.py                          ✅ Simple add() function application
├── tests/test_app.py              ✅ pytest unit tests
├── requirements.txt                ✅ pytest==8.3.2
├── Dockerfile                      ✅ Python 3.11-slim image
├── .gitignore                      ✅ Excludes __pycache__, .venv, etc.
├── .github/workflows/ci-dockerhub.yml  ✅ Full CI/CD pipeline
└── README.md                       ✅ Documentation

Git Repository: ✅ Initialized on main branch
```

## 🚀 Next Steps

### 1. Create GitHub Repository
```bash
# Go to https://github.com/new and create a new repo:
# - Name: python-ci-docker-lab
# - Visibility: Public (or Private)
# - Don't initialize with README (we have one)
# - Note the repository URL
```

### 2. Push to GitHub
```bash
cd C:\python-ci-docker-lab

# Add remote (replace with your repo URL)
git remote add origin https://github.com/<YOUR_USERNAME>/python-ci-docker-lab.git

# Push to main branch
git push -u origin main
```

### 3. Add GitHub Secrets

**Go to: GitHub → Your Repo → Settings → Secrets and variables → Actions**

Create two secrets:

```
Name: DOCKERHUB_USERNAME
Value: [your Docker Hub username]

Name: DOCKERHUB_TOKEN
Value: [your Docker Hub access token from https://hub.docker.com/settings/security]
```

### 4. Verify Setup

1. ✅ Go to GitHub → Actions tab
2. ✅ You should see a workflow run (from push to main)
3. ✅ Workflow should execute these steps:
   - Checkout code
   - Set up Python 3.11
   - Install pytest
   - Run tests (should PASS ✓)
   - Build Docker image
   - Push to Docker Hub

### 5. Check Docker Hub

After workflow completes, your images appear at:
```
https://hub.docker.com/r/<DOCKERHUB_USERNAME>/python-ci-lab
```

And can be pulled with:
```bash
docker pull <DOCKERHUB_USERNAME>/python-ci-lab:latest
docker pull <DOCKERHUB_USERNAME>/python-ci-lab:sha-<commit>
```

## 🏷️ Creating a Release Tag (Optional)

To create a tagged release:

```bash
cd C:\python-ci-docker-lab

# Create and push a version tag
git tag v1.0.0
git push origin v1.0.0
```

This will trigger the workflow again and push images tagged as:
- `type=ref` → image tagged as v1.0.0

## 🧪 Local Testing (Optional)

If Python 3.11+ is installed locally:

```bash
cd C:\python-ci-docker-lab

# Install dependencies
pip install -r requirements.txt

# Run tests
pytest -q

# Run app
python app.py
```

Expected output:
```
Hello from Python CI Lab!
2 + 3 = 5
```

## 🐳 Docker Build (Optional)

If Docker Desktop is installed:

```bash
cd C:\python-ci-docker-lab

# Build image
docker build -t test-python-ci:local .

# Run container
docker run --rm test-python-ci:local
```

## 📋 GitHub Actions Workflow Explained

The `.github/workflows/ci-dockerhub.yml` file:

1. **Triggers**: On push to main, on tags, on PRs to main
2. **Jobs**:
   - Checks out code
   - Sets up Python 3.11
   - Installs requirements
   - **Runs pytest** ← Your tests must pass!
   - Generates Docker image metadata
   - Sets up Docker Buildx for multi-arch builds
   - Logs into Docker Hub
   - **Builds and pushes** the Docker image

Tags applied automatically:
- `latest` → on main branch commits
- `sha-<commit>` → short commit hash
- `v*` → on version tags (e.g., v1.0.0)

## ⚠️ Troubleshooting

| Problem | Solution |
|---------|----------|
| "Docker login failed" | Check DOCKERHUB_USERNAME and DOCKERHUB_TOKEN secrets |
| "No images on Docker Hub" | Check Actions logs for build errors |
| "Tests failed in GitHub" | Run `pytest -q` locally to debug |
| "Repository not found" | Ensure git remote URL is correct |

## 🎯 Stretch Goals

After you're comfortable, try adding:

1. **Image Scanning** - Add Trivy action to scan for vulnerabilities
2. **Code Coverage** - Generate coverage reports in pytest
3. **Multiple Registries** - Push to both Docker Hub and GitHub Container Registry
4. **Approval Gates** - Add environment approvals for prod deploys
5. **Notifications** - Slack/email on build success/failure

---

**Status**: Ready to Push to GitHub! 🚀
