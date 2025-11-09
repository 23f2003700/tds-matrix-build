# GitHub Actions Matrix Build - Visual Guide

## Workflow Execution Flow

```
┌─────────────────────────────────────────────────────────┐
│          PUSH TO MAIN BRANCH / MANUAL TRIGGER           │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│              MATRIX BUILD WORKFLOW STARTS               │
│         (3 jobs run in parallel automatically)          │
└─────────────────────────────────────────────────────────┘
                     │
        ┌────────────┼────────────┐
        ▼            ▼            ▼
┌──────────┐  ┌──────────┐  ┌──────────┐
│ Python   │  │ Python   │  │ Python   │
│  3.9     │  │  3.10    │  │  3.11    │
└────┬─────┘  └────┬─────┘  └────┬─────┘
     │             │             │
     ▼             ▼             ▼
┌──────────────────────────────────────┐
│  1. Checkout code                    │
│  2. matrix-939bd23 (identifier step) │
│  3. Setup Python version             │
│  4. Display Python version           │
│  5. Generate build artifact          │
│  6. Create additional build files    │
│  7. Upload artifact ⬆                │
│  8. Verify artifact                  │
└──────────────────────────────────────┘
                     │
        ┌────────────┼────────────┐
        ▼            ▼            ▼
┌──────────────┐ ┌──────────────┐ ┌──────────────┐
│  Artifact 1  │ │  Artifact 2  │ │  Artifact 3  │
│              │ │              │ │              │
│ build-939bd23│ │ build-939bd23│ │ build-939bd23│
│ -python3.9   │ │ -python3.10  │ │ -python3.11  │
└──────────────┘ └──────────────┘ └──────────────┘
```

## Artifact Contents

Each artifact contains the following files:

```
build-939bd23-python{VERSION}/
├── output.txt              # Build information and logs
├── build-output.json       # Structured metadata (JSON)
└── version_info.py         # Python version info script
```

### Example `build-output.json`:
```json
{
  "build_id": "939bd23",
  "python_version": "3.10",
  "runner_os": "Linux",
  "timestamp": "2025-11-09T12:00:00Z",
  "github_sha": "abc123...",
  "github_ref": "refs/heads/main",
  "workflow_run": "42",
  "build_status": "success"
}
```

### Example `output.txt`:
```
Build output for Python 3.10
Build completed at Sat Nov 9 12:00:00 UTC 2025
Runner OS: Linux
Python version: 3.10
Python version: 3.10.15 (main, Nov  9 2025, 12:00:00)
Platform: Linux-6.5.0-1025-azure-x86_64-with-glibc2.35
Machine: x86_64
```

## Matrix Configuration Explained

```yaml
strategy:
  matrix:
    python-version: ['3.9', '3.10', '3.11']
```

This creates **3 parallel jobs**:
- Job 1: `matrix.python-version = '3.9'`
- Job 2: `matrix.python-version = '3.10'`
- Job 3: `matrix.python-version = '3.11'`

## Key Features

### ✅ Requirement: Matrix Strategy
- **Location**: Lines 15-17 in `matrix-build.yml`
- **Implementation**: 3 Python versions

### ✅ Requirement: Parallel Execution
- **How**: GitHub Actions automatically parallelizes matrix jobs
- **Result**: All 3 jobs run simultaneously

### ✅ Requirement: Build Artifacts
- **Step**: "Upload artifact" (lines 75-80)
- **Action**: `actions/upload-artifact@v4`
- **Naming**: `build-939bd23-python${{ matrix.python-version }}`

### ✅ Requirement: Step Identifier
- **Location**: Line 23
- **Name**: `matrix-939bd23`

### ✅ Requirement: README with Email
- **File**: `README.md`
- **Email**: `23f2003700@ds.study.iitm.ac.in`

## Timeline Example

```
00:00 ─ Workflow triggered (push to main)
00:01 ─ Matrix jobs start in parallel
        ├─ Python 3.9 job starts
        ├─ Python 3.10 job starts  
        └─ Python 3.11 job starts
00:02 ─ All jobs: Checkout code
00:03 ─ All jobs: Setup Python
00:04 ─ All jobs: Generate artifacts
00:05 ─ All jobs: Upload artifacts
        ├─ build-939bd23-python3.9 ✓
        ├─ build-939bd23-python3.10 ✓
        └─ build-939bd23-python3.11 ✓
00:06 ─ Workflow complete ✓
```

## How to Verify Success

1. **Navigate to Actions tab** on GitHub
2. **Click on the latest workflow run**
3. **Check the summary**:
   - 3 green checkmarks ✓
   - "All jobs completed successfully"
4. **Scroll to "Artifacts" section**:
   - Should see 3 artifacts listed
   - Each with prefix `build-939bd23-`
5. **Download an artifact** (optional):
   - Click on artifact name
   - Unzip the downloaded file
   - Verify contents (output.txt, build-output.json, version_info.py)

## Alternative Workflow

A second workflow file (`advanced-matrix-build.yml`) demonstrates:
- **Cross-platform builds**: Linux, Windows, macOS
- **Manual trigger only**: `workflow_dispatch`
- **Matrix includes**: Custom artifact suffixes

This is optional but shows more advanced matrix capabilities.
