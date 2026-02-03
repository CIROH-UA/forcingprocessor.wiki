# Docker Build and Push Workflow

Builds and pushes `forcingprocessor` and `forcingprocessor-deps` Docker images to Docker Hub with multi-architecture support (x86 and ARM64).

## How to Trigger a Build

### Option 1: Update versions.yml (Recommended)

Update the version in `versions.yml` and merge to main:

```yaml
forcingprocessor: "2.0.0"        # Change this to trigger fp build
forcingprocessor-deps: "latest"  # Change this to trigger deps build
```

### Option 2: Manual Trigger

1. Go to **Actions** → **Build and Push FP** → **Run workflow**
2. Enter version tag in `force_build_fp` or `force_build_deps`
3. Click **Run workflow**

The manual trigger provides a safety net for scenarios like GitHub Actions outages or infrastructure failures, allowing re-pushes without another PR.
