# Step-by-Step Guide to Writing `.gitlab-ci.yml`

This guide explains how to construct a robust, optimized GitLab CI/CD pipeline configuration from scratch.

---

## 1. Define Pipeline Stages

Stages run sequentially. All jobs in a stage run in parallel, and if any job fails, the pipeline halts (unless `allow_failure` is set).

```yaml
stages:
  - lint     # Syntax, styling, and static analysis
  - test     # Unit, integration, and end-to-end tests
  - build    # Compiling binaries or building docker images
  - deploy   # Deployment to various environments
```

---

## 2. Declare Global Variables

Store configuration options, image versions, and environmental switches centrally to make updates easy.

```yaml
variables:
  PYTHON_VERSION: "3.12"
  UV_VERSION: "0.5.7"
  PIP_DISABLE_PIP_VERSION_CHECK: "1"
  PIP_NO_CACHE_DIR: "1"
```

---

## 3. Establish Defaults

Configure settings that apply to all jobs by default. This avoids repeating base images or setup logic.

```yaml
default:
  image: python:${PYTHON_VERSION}-slim
  before_script:
    - pip install --quiet uv==${UV_VERSION}
    - uv sync --all-extras --frozen 2>/dev/null || uv sync --all-extras
```

---

## 4. Write Linting Jobs

Place fast static checks first in the linting stage to catch style and type bugs before running heavy tests.

```yaml
ruff:
  stage: lint
  script:
    - uv run ruff check .
    - uv run ruff format --check .

mypy:
  stage: lint
  script:
    - uv run mypy packages
  allow_failure: false
```

---

## 5. Implement Tests and Services

Set up your test suits. When a database is required for integration tests, declare a sidecar **service** (like PostgreSQL).

```yaml
unit-tests:
  stage: test
  script:
    - uv run pytest -m 'not integration' --cov=packages --cov-report=xml
  artifacts:
    reports:
      coverage_report:
        coverage_format: cobertura
        path: coverage.xml
    paths:
      - coverage.xml
    expire_in: 1 week

integration-tests:
  stage: test
  services:
    - name: postgres:16
      alias: postgres
      variables:
        POSTGRES_USER: gyco
        POSTGRES_PASSWORD: gyco
        POSTGRES_DB: gyco_test
  variables:
    DATABASE_URL: "postgresql://gyco:gyco@postgres:5432/gyco_test"
  script:
    - uv run pytest -m integration
```

---

## 6. Control Execution with Rules

Use `rules` to determine when jobs are added to the pipeline (e.g., only running integration tests on Merge Requests or the main branch).

```yaml
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == "main"
```

---

## 7. Build and Deploy Placeholders

Complete the pipeline setup with build and deployment definitions. You can use manual triggers for deployments using `when: manual`.

```yaml
build-api-image:
  stage: build
  image: docker:25
  services:
    - docker:25-dind
  script:
    - echo "Build steps go here..."

deploy-dev:
  stage: deploy
  script:
    - echo "Deploy steps go here..."
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
      when: manual
```
