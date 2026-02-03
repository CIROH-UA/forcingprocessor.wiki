# Docker Build and Push Workflow

The `build_push_fp.yaml` workflow builds and pushes Docker images for `forcingprocessor` and `forcingprocessor-deps` to Docker Hub with multi-architecture support (x86 and ARM64).

## Triggers

| Trigger | Behavior |
|---------|----------|
| **Push to main** | Builds only if `versions.yml` changed |
| **Pull Request** | Builds for testing (no push) |
| **Manual dispatch** | Builds with custom version tags (force build) |

## Version Detection

The workflow detects which images to build by comparing `versions.yml` with the previous commit:

```yaml
# versions.yml
forcingprocessor: "1.0.2"
forcingprocessor-deps: "latest"
```

- If `forcingprocessor` version changes → builds `forcingprocessor`
- If `forcingprocessor-deps` version changes → builds `forcingprocessor-deps`

## Manual Trigger with Custom Tags

The manual trigger option provides a safety net for scenarios like GitHub Actions outages after a PR merge or infrastructure-related failures, allowing us to re-push images without needing another PR while preserving the existing version file-based trigger mechanism.

### Usage

1. Go to **Actions** → **Build and Push FP** → **Run workflow**
2. Select branch (usually `main`)
3. Enter version tag in:
   - `force_build_fp` - e.g., `2.0.0` to build forcingprocessor
   - `force_build_deps` - e.g., `1.0.0` to build forcingprocessor-deps
4. Click **Run workflow**

### Example

To rebuild `forcingprocessor:2.0.0`:
- Leave `force_build_deps` empty
- Enter `2.0.0` in `force_build_fp`

## Architecture

### X86 Build (GitHub Actions)
- Runs on `ubuntu-latest`
- Uses Docker Buildx for building
- Pushes to Docker Hub after successful build

### ARM64 Build (AWS EC2)
- Spins up ARM EC2 instance via AWS Step Functions
- Builds natively on ARM architecture
- Pushes to Docker Hub via `docker_loginNpush.sh`

## Workflow Jobs

```
detect-changes
    ↓
build-test-push-docker-x86  ←──┐
    ↓                          │ (parallel)
build-test-push-docker-arm  ←──┘
    ↓
create-and-push-manifest
```

1. **detect-changes**: Determines which images need building
2. **build-test-push-docker-x86**: Builds x86 images on GitHub runners
3. **build-test-push-docker-arm**: Builds ARM images on AWS EC2
4. **create-and-push-manifest**: Creates multi-arch manifest on Docker Hub

## Docker Hub Images

| Image | Tags |
|-------|------|
| `awiciroh/forcingprocessor` | `<version>`, `latest`, `<version>-arm64`, `latest-arm64` |
| `awiciroh/forcingprocessor-deps` | `<version>`, `latest`, `<version>-arm64`, `latest-arm64` |

## Troubleshooting

### ARM Build Fails
1. Check Step Function execution logs in the workflow artifacts
2. Check S3 logs at `s3://ciroh-community-ngen-datastream/forcingprocessor/test/`
   - `docker_build_log.txt` - Build output
   - `docker_push_log.txt` - Push output
   - `datastream_test_output.txt` - Test output

### Build Doesn't Trigger on PR Merge
Use the manual trigger to re-run the build with the desired version tag.

### Permission Errors in ARM Build
The `docker_loginNpush.sh` script uses a dedicated log file to avoid permission conflicts. If issues persist, check the S3 logs.
