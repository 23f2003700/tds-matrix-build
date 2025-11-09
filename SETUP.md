# Setup and Deployment Guide

## Prerequisites

- GitHub account: `23f2003700`
- Git installed locally
- Repository name: `tds-matrix-build` (or your preferred name)

## Step-by-Step Setup

### 1. Initialize Git Repository

```bash
# Navigate to the project directory
cd d:\Internet\tds

# Initialize git repository
git init

# Add all files
git add .

# Create initial commit
git commit -m "Initial commit: Matrix build workflow with artifacts"
```

### 2. Create GitHub Repository

1. Go to [GitHub](https://github.com)
2. Sign in with account: `23f2003700`
3. Click the "+" icon → "New repository"
4. Repository name: `tds-matrix-build`
5. Make it **Public**
6. Do NOT initialize with README (we already have one)
7. Click "Create repository"

### 3. Push to GitHub

```bash
# Add remote origin (replace with your actual repository URL)
git remote add origin https://github.com/23f2003700/tds-matrix-build.git

# Rename branch to main (if needed)
git branch -M main

# Push to GitHub
git push -u origin main
```

### 4. Verify Workflow

1. Go to your repository on GitHub
2. Click on the "Actions" tab
3. You should see the workflow running automatically
4. Wait for all 3 matrix jobs to complete (Python 3.9, 3.10, 3.11)

### 5. Check Artifacts

1. In the Actions tab, click on the completed workflow run
2. Scroll down to the "Artifacts" section
3. You should see 3 artifacts:
   - `build-939bd23-python3.9`
   - `build-939bd23-python3.10`
   - `build-939bd23-python3.11`

### 6. Validation Checklist

- ✅ At least 3 successful matrix jobs
- ✅ At least 3 artifacts uploaded with prefix `build-939bd23`
- ✅ All artifacts contain actual content (non-empty)
- ✅ Workflow contains step with identifier `matrix-939bd23`
- ✅ Repository contains README.md with email address

## Repository URL Format

Your final repository URL should be:
```
https://github.com/23f2003700/tds-matrix-build
```

## Triggering the Workflow

The workflow automatically triggers on:
- Push to main branch
- Pull requests to main branch
- Manual trigger (Actions tab → Select workflow → Run workflow)

## Testing Locally

Run the sample application:
```bash
python main.py
```

This will generate a `system-info.json` file with environment details.

## Troubleshooting

### Workflow doesn't appear
- Ensure `.github/workflows/matrix-build.yml` is committed
- Check the Actions tab is enabled in repository settings

### Artifacts not uploading
- Verify the workflow completed successfully
- Check each matrix job individually for errors

### Matrix jobs failing
- Review the job logs in the Actions tab
- Ensure the workflow syntax is correct

## Resources

- [GitHub Actions Documentation](https://docs.github.com/actions)
- [Matrix Build Strategy](https://docs.github.com/actions/using-jobs/using-a-matrix-for-your-jobs)
- [Upload Artifact Action](https://github.com/actions/upload-artifact)
