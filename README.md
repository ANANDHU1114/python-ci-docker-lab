# Python CI/Docker Lab

A minimal Python application with CI/CD pipeline using GitHub Actions, pytest, and Docker Hub.

## Project Structure

```
python-ci-docker-lab/
├── app.py                              # Main application
├── tests/
│   └── test_app.py                    # Unit tests
├── requirements.txt                    # Python dependencies
├── Dockerfile                          # Docker image configuration
├── .gitignore                          # Git ignore rules
└── .github/
    └── workflows/
        └── ci-dockerhub.yml           # GitHub Actions workflow
```

## Features

✅ **Automated Testing** - Runs pytest on every push and PR  
✅ **Docker Build & Push** - Builds multi-arch images and pushes to Docker Hub  
✅ **Release Tags** - Automatically tags images with commit SHA and version tags  
✅ **Multi-platform Support** - Builds for linux/amd64  

## Prerequisites

- GitHub account (for pushing code)
- Docker Hub account (for pushing images)
- Git installed locally
- Python 3.11+ (for local testing)

## Getting Started

### Step 1: Connect to GitHub

```bash
cd /python-ci-docker-lab

# Add your GitHub repository
git remote add origin https://github.com/<YOUR_USERNAME>/python-ci-docker-lab.git

# Push to GitHub
git push -u origin main
```

### Step 2: Add GitHub Secrets

Go to your GitHub repository → Settings → Secrets and variables → Actions → New repository secret

Add these secrets:
- **DOCKERHUB_USERNAME**: Your Docker Hub username
- **DOCKERHUB_TOKEN**: Your Docker Hub access token (generate at https://hub.docker.com/settings/security)

### Step 3: Verify Workflow

1. Go to your GitHub repo → Actions tab
2. Select the **ci-dockerhub** workflow
3. View logs for each step (tests, build, push)

### Step 4: Check Docker Hub

Your images will be available at:
```
docker.io/<DOCKERHUB_USERNAME>/python-ci-lab
```

## Local Testing (Optional)

### Test the application
```bash
python app.py
```

### Run pytest
```bash
pip install -r requirements.txt
pytest -q
```

### Build Docker image locally
```bash
docker build -t <yourusername>/python-ci-lab:local .
docker run --rm <yourusername>/python-ci-lab:local
```

## Creating a Release

Tag a commit to trigger a release image:

```bash
git tag v1.0.0
git push origin v1.0.0
```

This will create an image tagged with the version number.

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Docker login failed | Verify DOCKERHUB_USERNAME and DOCKERHUB_TOKEN in GitHub secrets |
| Tests failing | Run `pytest -q` locally to debug |
| No image on Docker Hub | Check GitHub Actions logs for build errors |
| Image not pushed | Ensure Docker Hub secrets are set correctly |

## Stretch Goals

- Add staging/prod environments with approvals
- Publish to GitHub Container Registry (GHCR)
- Add image vulnerability scanning
- Deploy to Kubernetes (AKS/EKS)
- Add code coverage reporting

## License

MIT
