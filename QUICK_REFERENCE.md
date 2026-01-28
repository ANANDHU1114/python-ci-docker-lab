# QUICK REFERENCE

## Project Location
```
C:\python-ci-docker-lab
```

## Key Files

| File | Purpose |
|------|---------|
| `app.py` | Main application with simple `add()` function |
| `tests/test_app.py` | Unit tests (2 assertions) |
| `requirements.txt` | Dependencies: pytest==8.3.2 |
| `Dockerfile` | Builds Python 3.11-slim image |
| `.github/workflows/ci-dockerhub.yml` | Complete CI/CD pipeline |
| `README.md` | Full documentation |
| `SETUP_GUIDE.md` | Step-by-step setup instructions |

## One-Time Setup Commands

```bash
# Navigate to project
cd C:\python-ci-docker-lab

# Create repo on GitHub at: https://github.com/new

# Add remote (replace with YOUR URL)
git remote add origin https://github.com/YOUR_USERNAME/python-ci-docker-lab.git

# Push to GitHub
git push -u origin main
```

## GitHub Secrets to Add

Go to: **GitHub → Your Repo → Settings → Secrets and variables → Actions**

```
DOCKERHUB_USERNAME = [your username]
DOCKERHUB_TOKEN    = [from https://hub.docker.com/settings/security]
```

## What Happens After Push

1. ✅ GitHub Actions automatically runs the workflow
2. ✅ Tests run with pytest
3. ✅ Docker image builds
4. ✅ Image pushed to Docker Hub with tags:
   - `latest` (from main branch)
   - `sha-XXXXXX` (commit hash)
   - `v1.0.0` (if you tag with version)

## Verify Everything Works

### On GitHub
- Go to Actions tab → see workflow run → check status

### On Docker Hub
- Visit: `https://hub.docker.com/r/YOUR_USERNAME/python-ci-lab`
- Should see images with tags like `latest`, `sha-abc1234`, etc.

## Pull the Image

```bash
docker pull YOUR_USERNAME/python-ci-lab:latest
docker run YOUR_USERNAME/python-ci-lab:latest
```

## Create a Release

```bash
cd C:\python-ci-docker-lab
git tag v1.0.0
git push origin v1.0.0
```

Image will be tagged as `v1.0.0` on Docker Hub.

---

That's it! Your CI/CD pipeline is ready. 🚀
