# Java Interview Answers

**Category 25: Git, Build Tools & CI/CD (15 Questions)**

# Questions

This set has **15 questions**, ordered from basic to advanced. The answers follow in the same order and use the same question numbers.

## Basic questions

**Q1.** What is a Maven build, and what steps are involved in turning Java source code into a deployable artifact?

**Q2.** What is a Git branching strategy, and why does a team need one?

**Q3.** What does git cherry-pick do, and when would you use it?

**Q4.** How do continuous integration, continuous delivery, and continuous deployment differ?

**Q5.** What is a CI/CD pipeline, and what are its typical stages?

**Q6.** How does a Jenkins pipeline work?

## Intermediate questions

**Q7.** What happens from a developer pushing code to Git until a Spring Boot application is deployed to production?

**Q8.** How would you design a GitLab CI/CD pipeline for building, testing, packaging, and deploying a Java application?

**Q9.** How would you choose a branching strategy that supports feature development, releases, and urgent production fixes?

**Q10.** How would you configure a Jenkins pipeline to run Selenium tests and publish their results?

**Q11.** How would you organize build artifacts and environment-specific configuration so the same tested application version can be promoted between environments?

## Advanced and scenario-based questions

**Q12.** A GitLab CI/CD pipeline fails. How would you identify whether the failure comes from source code, dependencies, runner configuration, credentials, or the deployment environment?

**Q13.** A build succeeds locally but fails in CI. How would you compare tool versions, dependency resolution, environment variables, and build commands?

**Q14.** Automated tests fail intermittently in CI but pass when rerun. How would you investigate flaky tests without allowing retries to hide genuine defects?

**Q15.** How would you design a pipeline for safe production releases, including validation gates, deployment checks, artifact traceability, and rollback?

---

# Part 1: Basic Questions

Versions used in this file: **Java 21/25**, **Maven 3.9.x** (the Maven Wrapper `mvnw` pins the version per project), **Spring Boot 3.5 / 4.0**, **Git 2.4x**, **Jenkins LTS** with declarative pipelines, and **GitLab CI/CD**. Running example: an `orders-service` Spring Boot application in a Git repository, built into a container image and deployed to Kubernetes through staging to production.

## Q1. What is a Maven build, and what steps are involved in turning Java source code into a deployable artifact?

### Meaning

**Maven** is a build tool driven by a **`pom.xml`**: it declares the project's coordinates (`groupId:artifactId:version`), dependencies and plugins. Running a build executes a **lifecycle**: an ordered list of **phases**; each phase runs the **plugin goals** bound to it. Running a phase runs all phases before it.

### The default lifecycle (main phases)

| Phase | What happens | Plugin (default) |
|---|---|---|
| `validate` | Checks the project is correct, required info available | (enforcer rules if configured) |
| `compile` | Compiles `src/main/java` to `target/classes` | maven-compiler-plugin |
| `test-compile` | Compiles test sources | maven-compiler-plugin |
| `test` | Runs **unit tests** | maven-surefire-plugin |
| `package` | Creates the JAR/WAR in `target/` | maven-jar-plugin (+ spring-boot-maven-plugin `repackage` for an executable fat JAR) |
| `integration-test`, `verify` | Runs **integration tests** and checks (coverage thresholds, static analysis) | maven-failsafe-plugin, JaCoCo |
| `install` | Copies the artifact to the local repository (`~/.m2`) | maven-install-plugin |
| `deploy` | Publishes the artifact to a remote repository (Nexus/Artifactory/GitHub Packages) | maven-deploy-plugin |

Before compiling, Maven **resolves dependencies** (direct and transitive) from repositories into `~/.m2/repository`, and processes resources (`src/main/resources`, with optional filtering).

### Example

```bash
./mvnw clean verify          # clean target/, compile, unit tests, package, ITs, checks
./mvnw -DskipTests package   # quick local package (not for CI)
./mvnw deploy                # publish versioned artifact (CI only)
```

```xml
<build>
  <plugins>
    <plugin>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-maven-plugin</artifactId>   <!-- repackage: executable JAR -->
    </plugin>
    <plugin>
      <groupId>org.apache.maven.plugins</groupId>
      <artifactId>maven-failsafe-plugin</artifactId>      <!-- *IT.java in verify -->
    </plugin>
  </plugins>
</build>
```

### From source to deployable artifact

```text
git checkout -> ./mvnw verify (compile, test, package, IT, quality checks)
   -> target/orders-service-1.4.2.jar (executable Spring Boot JAR)
   -> container image built from it (Dockerfile/buildpacks/Jib), tagged 1.4.2 + git SHA
   -> pushed to a registry -> deployed
```

### Good practices

- Use the **Maven Wrapper** so everyone and CI use the same Maven version.
- Manage versions with a **BOM** (`spring-boot-dependencies` via the parent or `dependencyManagement`) and the **enforcer plugin** (`requireJavaVersion`, `dependencyConvergence`, ban `SNAPSHOT` dependencies in releases).
- Keep unit tests fast (`test`) and integration tests (Testcontainers) in `verify`.

## Q2. What is a Git branching strategy, and why does a team need one?

### Meaning

A **branching strategy** is the team's agreement on **which branches exist, what they are for, how work flows between them, and how releases and fixes are made**.

### Why a team needs one

- Many developers change the same code: without rules, merges become painful and the main line breaks.
- Everyone must know **what is in production**, what is about to be released, and where to fix urgent bugs.
- CI/CD automation depends on it (which branch deploys where).
- It controls risk: code review, tests and approvals happen at defined points.

### Common strategies

| Strategy | How it works | Fits |
|---|---|---|
| **Trunk-based development** | Everyone integrates small changes into `main` at least daily via short-lived branches (hours to 1–2 days); incomplete features behind **feature flags**; `main` is always releasable | Teams with strong automated tests and CD; the approach most associated with high delivery performance |
| **GitHub Flow** | Branch from `main`, open a pull request, review + CI, merge, deploy from `main` | Web services with continuous deployment |
| **GitLab Flow / environment branches** | `main` plus release or environment branches (`pre-production`, `production`) | Teams needing controlled promotion |
| **Git Flow** | `develop` + `main` + `feature/*`, `release/*`, `hotfix/*` branches | Versioned products with scheduled releases and multiple supported versions; heavy for web services |
| **Release branches** | `main` for development; cut `release/1.4` for stabilisation; fixes cherry-picked | Products supporting several versions in parallel |

### Example rule set for `orders-service`

- `main` protected: changes only via merge requests with 1 approval and green CI; linear history (squash or rebase merges).
- Short-lived `feature/ORD-123-refund-api` branches, merged within 2 days.
- Each merge to `main` builds an artifact deployed automatically to staging; production deploys are promoted versions (Q11).
- Hotfixes: branch from the production tag, fix, merge to `main` (Q9).

## Q3. What does git cherry-pick do, and when would you use it?

### Meaning

`git cherry-pick <commit>` takes the **changes introduced by an existing commit** and applies them as a **new commit** on the current branch. The new commit has the same changes and message but a different hash and parent.

```text
main:          A---B---C---D (D = fix for refund rounding)
release/1.4:   A---B---R1
git checkout release/1.4 && git cherry-pick -x D
release/1.4:   A---B---R1---D'   (D' contains D's changes; -x adds "cherry picked from D")
```

### When to use it

- **Back-porting a fix** to a release or maintenance branch (`release/1.4`) without merging all other changes from `main`.
- **Hotfix flow**: fix on `main` first, cherry-pick to the production release branch (or the reverse, then cherry-pick to `main` so the fix isn't lost).
- **Rescuing a commit** made on the wrong branch.
- Picking one change out of an abandoned branch.

### Commands

```bash
git cherry-pick -x 9f3c2a1                 # one commit, record its origin
git cherry-pick -x 9f3c2a1^..4b7d8e0       # a range (inclusive)
git cherry-pick --continue                 # after resolving conflicts
git cherry-pick --abort                    # give up
git cherry-pick -m 1 <merge-commit>        # pick a merge commit relative to parent 1
```

### Cautions

- **Duplicate commits** with different hashes can cause confusing history and later conflicts when branches are merged.
- The picked change may depend on **earlier commits** not present on the target branch: compile and test after picking.
- Prefer **fix on main, then cherry-pick to release** so `main` never misses a fix; track which fixes were back-ported (the `-x` note, issue links).
- For many commits, a merge or rebase may be cleaner than many cherry-picks.

## Q4. How do continuous integration, continuous delivery, and continuous deployment differ?

| | Continuous Integration (CI) | Continuous Delivery | Continuous Deployment |
|---|---|---|---|
| **Goal** | Integrate code often and detect problems fast | Every change is **releasable** at any time | Every change that passes the pipeline **goes to production automatically** |
| **What happens** | Every push/merge triggers build + automated tests | CI + automated deployment to test/staging environments + release artifacts ready | Continuous delivery + automatic production deployment |
| **Production release** | Not covered | **Manual decision** (one click/approval) | **Automatic**, no human gate |
| **Requires** | Automated build and tests, small frequent merges | Reliable pipeline, environment automation, deployment automation | Very strong automated tests, monitoring, progressive delivery and automatic rollback |

### Example for `orders-service`

- **CI**: every merge request runs compile, unit tests, integration tests with Testcontainers, static analysis; a broken build is fixed immediately.
- **Continuous delivery**: every merge to `main` produces a versioned image, deployed automatically to dev and staging, with acceptance tests; the product owner clicks "promote to production" during business hours.
- **Continuous deployment**: after staging tests pass, the pipeline automatically starts a canary in production and promotes it if metrics are healthy.

Regulated environments (banks) often use continuous **delivery** with an automated approval record (change ticket created by the pipeline), rather than fully automatic deployment for every service.

## Q5. What is a CI/CD pipeline, and what are its typical stages?

### Meaning

A **CI/CD pipeline** is an automated, versioned sequence of steps that takes a code change from commit to a running deployment, with **quality gates** that stop bad changes early. It is usually defined as code in the repository (`Jenkinsfile`, `.gitlab-ci.yml`, GitHub Actions workflows).

### Typical stages

```text
Commit/MR --> 1 Build --> 2 Unit tests --> 3 Static analysis & security --> 4 Package
          --> 5 Integration/contract tests --> 6 Publish artifact/image
          --> 7 Deploy to dev/test --> 8 Acceptance/E2E/performance tests
          --> 9 Deploy to staging --> 10 Approval (if required)
          --> 11 Production deploy (progressive) --> 12 Post-deploy verification
```

| Stage | Example tools/checks |
|---|---|
| Build | `./mvnw compile` with cached dependencies |
| Unit tests | JUnit 5, Mockito; coverage with JaCoCo |
| Static analysis | SonarQube quality gate, Checkstyle/SpotBugs/Error Prone |
| Security | Dependency scanning (OWASP Dependency-Check, Snyk, GitLab SCA), secret detection, SAST |
| Package | Executable JAR, container image (Jib/buildpacks/Dockerfile), SBOM generation |
| Integration/contract | Testcontainers (PostgreSQL, Kafka), Spring Cloud Contract/Pact |
| Publish | Nexus/Artifactory for JARs; container registry (image signed, e.g. cosign) |
| Deploy | Helm/Kustomize/Argo CD; database migrations as a separate step |
| Acceptance/E2E | API tests, Selenium/Playwright UI tests, smoke tests |
| Performance | Gatling/k6 against staging for key endpoints |
| Approval | Manual gate or change-management integration |
| Production | Rolling/canary/blue-green with automated analysis |
| Verification | Smoke tests, SLO checks, automatic rollback |

### Principles

- **Fail fast**: cheap checks first.
- **Build once, deploy many**: the same artifact is promoted through environments (Q11).
- **Everything as code**, reproducible, with logs and traceability from commit to deployment.

## Q6. How does a Jenkins pipeline work?

### Meaning

A **Jenkins pipeline** is a build process defined as code in a **`Jenkinsfile`** (Groovy-based DSL) stored in the repository. Jenkins reads it, schedules the work on **agents** (machines or containers), and runs **stages** made of **steps**, recording logs, test results and artifacts.

### Key concepts

| Concept | Meaning |
|---|---|
| **Controller** | The Jenkins server: UI, scheduling, configuration, plugins |
| **Agent** | Where stages actually run (static nodes, Docker containers, Kubernetes pods) |
| **Declarative pipeline** | Structured syntax (`pipeline { agent ... stages { ... } }`): recommended |
| **Scripted pipeline** | Free-form Groovy (`node { ... }`): more flexible, harder to maintain |
| **Stage / step** | Logical phase / individual action (`sh`, `junit`, `archiveArtifacts`) |
| **Multibranch pipeline** | Automatically creates a pipeline for each branch and pull request |
| **Shared libraries** | Reusable pipeline code across many repositories |
| **Credentials** | Stored in Jenkins (or Vault) and injected with `withCredentials` / `credentials()` |
| **post** | Actions after stages: always, success, failure (notifications, cleanup) |

### Example Jenkinsfile

```groovy
pipeline {
  agent { kubernetes { yamlFile 'ci/build-pod.yaml' } }   // Maven + Docker containers
  options {
    timeout(time: 30, unit: 'MINUTES')
    buildDiscarder(logRotator(numToKeepStr: '30'))
  }
  environment { IMAGE = "registry.example.com/orders-service:${env.GIT_COMMIT.take(8)}" }
  stages {
    stage('Build & unit test') {
      steps { container('maven') { sh './mvnw -B verify' } }
      post { always { junit '**/target/surefire-reports/*.xml' } }
    }
    stage('Quality gate') {
      steps {
        container('maven') { withSonarQubeEnv('sonar') { sh './mvnw -B sonar:sonar' } }
        timeout(time: 5, unit: 'MINUTES') { waitForQualityGate abortPipeline: true }
      }
    }
    stage('Image') {
      when { branch 'main' }
      steps { container('maven') { sh "./mvnw -B jib:build -Dimage=${IMAGE}" } }
    }
    stage('Deploy to staging') {
      when { branch 'main' }
      steps {
        sh "helm upgrade --install orders charts/orders --set image=${IMAGE} -n staging"
      }
    }
    stage('Approve production') {
      when { branch 'main' }
      steps { input message: 'Deploy to production?', submitter: 'release-managers' }
    }
  }
  post { failure { slackSend channel: '#orders-ci', message: "Failed: ${env.BUILD_URL}" } }
}
```

### Flow

A push or merge request triggers the multibranch job (webhook) → Jenkins checks out the code → reads the Jenkinsfile → allocates an agent → runs stages in order (with `parallel` blocks where useful) → publishes results → runs `post` actions. Failures stop the pipeline at the failing stage.

# Part 2: Intermediate Questions

## Q7. What happens from a developer pushing code to Git until a Spring Boot application is deployed to production?

### End-to-end flow

```text
1  Developer: branch, code, local tests, commit, push feature branch
2  Merge request: CI runs (build, unit + integration tests, static/security scans)
3  Code review + approvals; branch protection requires green pipeline
4  Merge to main -> main pipeline: build once, version, package JAR + image, SBOM, sign
5  Publish: image to registry (tag = version + git SHA), JAR to artifact repository
6  Deploy to dev/test automatically; DB migrations run (Flyway Job)
7  Automated acceptance/E2E/contract tests
8  Promote the same image to staging; smoke + performance tests
9  Release approval (manual or automated change record)
10 Production deploy: GitOps commit updates image digest -> Argo CD syncs ->
   canary/rolling rollout with health and metric checks
11 Post-deploy verification, monitoring, automatic rollback if SLOs degrade
12 Release recorded: version, commit, tickets, who approved, when
```

### Details at each step

**Local**: tests and formatting run locally (pre-commit hooks, `./mvnw verify`); Testcontainers spins up PostgreSQL/Kafka.

**Merge request CI** (fast feedback, < 10–15 min): compile, unit tests, integration tests, SonarQube quality gate, dependency/secret scanning; results shown in the MR.

**Build once**: the version is derived from the commit (e.g. `1.4.2+sha.4f2a9c1` or semantic version from tags); the image is built **once** and its **digest** is what gets promoted.

**Configuration**: environment-specific values live outside the image (Helm values/Kustomize overlays, ConfigMaps, Secrets from Vault/Secrets Manager) (Q11).

**Database migrations**: backward-compatible (expand/contract), run before the new version receives traffic.

**Production rollout**: progressive (canary 5% → 100%) with automated analysis of error rate and latency; old version kept for fast rollback.

**Observability**: dashboards and alerts by version; deployment markers on graphs.

**Traceability**: from the running pod you can find the image digest → pipeline run → commit → merge request → ticket.

## Q8. How would you design a GitLab CI/CD pipeline for building, testing, packaging, and deploying a Java application?

### Design

- Stages: `build` → `test` → `quality` → `package` → `deploy-staging` → `verify` → `deploy-production`.
- Merge request pipelines run fast checks; `main` pipelines also package and deploy.
- Cache Maven dependencies; pass artifacts between jobs; use `needs` for a DAG so jobs start as soon as their inputs are ready.
- Use GitLab **environments** (with deployment history and rollback), **protected environments** (approvals for production) and **protected variables** for credentials (or OIDC to cloud/Vault, no stored keys).

### Example `.gitlab-ci.yml`

```yaml
stages: [build, test, quality, package, deploy-staging, verify, deploy-production]

default:
  image: eclipse-temurin:21-jdk
  cache:
    key: { files: [pom.xml] }
    paths: [.m2/repository]

variables:
  MAVEN_OPTS: "-Dmaven.repo.local=$CI_PROJECT_DIR/.m2/repository"
  MVN: "./mvnw -B -ntp"
  IMAGE: "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA"

workflow:
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

build:
  stage: build
  script: [ "$MVN compile" ]

unit-tests:
  stage: test
  needs: [build]
  script: [ "$MVN test" ]
  artifacts:
    when: always
    reports: { junit: target/surefire-reports/TEST-*.xml }

integration-tests:
  stage: test
  needs: [build]
  services: [ { name: "docker:27-dind", alias: docker } ]   # Testcontainers
  variables: { DOCKER_HOST: "tcp://docker:2375", DOCKER_TLS_CERTDIR: "" }
  script: [ "$MVN verify -DskipUnitTests" ]
  artifacts:
    when: always
    reports: { junit: target/failsafe-reports/TEST-*.xml }

sonar:
  stage: quality
  needs: [unit-tests]
  script: [ "$MVN sonar:sonar -Dsonar.qualitygate.wait=true" ]

include:
  - template: Jobs/Dependency-Scanning.gitlab-ci.yml
  - template: Jobs/Secret-Detection.gitlab-ci.yml

package-image:
  stage: package
  needs: [unit-tests, integration-tests]
  rules: [ { if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH } ]
  script:
    - $MVN -DskipTests package jib:build -Djib.to.image=$IMAGE
        -Djib.to.auth.username=$CI_REGISTRY_USER
        -Djib.to.auth.password=$CI_REGISTRY_PASSWORD

deploy-staging:
  stage: deploy-staging
  image: alpine/helm:3
  needs: [package-image]
  rules: [ { if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH } ]
  environment: { name: staging, url: https://staging.example.com }
  script:
    - helm upgrade --install orders charts/orders -n orders
        -f deploy/values-staging.yaml --set image.tag=$CI_COMMIT_SHORT_SHA --wait

smoke-tests:
  stage: verify
  needs: [deploy-staging]
  script: [ "$MVN -Psmoke verify -Dbase.url=https://staging.example.com" ]

deploy-production:
  stage: deploy-production
  image: alpine/helm:3
  needs: [smoke-tests]
  rules: [ { if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH, when: manual } ]
  environment: { name: production, url: https://www.example.com }
  resource_group: production            # one production deploy at a time
  script:
    - helm upgrade --install orders charts/orders -n orders
        -f deploy/values-prod.yaml --set image.tag=$CI_COMMIT_SHORT_SHA --wait --atomic
```

### Notes

- `production` is a **protected environment** requiring approval from release managers; `--atomic` rolls back the Helm release if the rollout fails.
- `resource_group` prevents two production deployments running at once.
- Many teams replace the Helm deploy jobs with a **GitOps** step (commit the new image tag to a deployment repository; Argo CD/Flux syncs it).
- Reusable job templates go into a shared CI project (`include: project:`) or **CI/CD components**.

## Q9. How would you choose a branching strategy that supports feature development, releases, and urgent production fixes?

### Decide based on how you release

| Situation | Recommended strategy |
|---|---|
| Web service, deploy many times a day, strong tests | **Trunk-based** with short-lived branches and feature flags |
| Regular releases (every 2 weeks) of one production version | Trunk-based + **release branches** cut for stabilisation |
| Several versions supported in parallel (on-premises products, mobile apps, libraries) | Release branches per version (`release/1.4`, `release/1.5`), fixes back-ported |
| Strict regulated release process with long stabilisation | Release branches with formal gates; still keep `main` integrated daily |

### A practical model (trunk + release branches + hotfixes)

```text
main      : o--o--o--o--o--o--o--o--o   (always integrated, CI green)
feature/* :    \_o_o/   \_o/            (hours to 2 days, merged via MR)
release/1.4:            \--o--o--(tag v1.4.0)--o(tag v1.4.1 hotfix)
```

- **Feature development**: short-lived branches from `main`; incomplete features hidden behind flags; no long-lived feature branches (they cause merge pain and late integration).
- **Releases**: cut `release/1.4` from `main` when ready (or release directly from a tag on `main` for continuous delivery); only bug fixes go into the release branch; tag each release (`v1.4.0`).
- **Urgent production fixes (hotfix)**:
  - fix on `main` first (merge request, tests), then **cherry-pick** to `release/1.4`, tag `v1.4.1`, deploy;
  - if `main` has moved far or the fix is release-specific, branch `hotfix/1.4.1` from tag `v1.4.0`, fix, release, then **merge or cherry-pick back to `main`** immediately so the bug doesn't return in the next release.
- Hotfixes go through the same pipeline (possibly with an expedited path), never manual patches on servers.

### Rules that make it work

Protected branches, mandatory reviews and CI, small merge requests, release tags as the source of truth for what was deployed, automated changelogs, and regular deletion of merged branches.

## Q10. How would you configure a Jenkins pipeline to run Selenium tests and publish their results?

### Approach

1. Deploy the application to a test environment (or start it inside the pipeline).
2. Run Selenium tests against it using browsers from a **Selenium Grid** (or containers via Testcontainers / Selenium Docker images), headless.
3. Publish **JUnit XML** results, screenshots, videos and an HTML report (Allure/Extent); mark the build unstable or failed based on results.

### Example Jenkinsfile stage

```groovy
stage('UI tests') {
  // maven + selenium standalone chrome
  agent { kubernetes { yamlFile 'ci/ui-test-pod.yaml' } }
  environment { BASE_URL = 'https://staging.example.com' }
  steps {
    container('maven') {
      sh '''./mvnw -B -Pui-tests verify \
              -Dselenium.remote.url=http://localhost:4444 \
              -Dbase.url=$BASE_URL -Dbrowser=chrome -Dheadless=true'''
    }
  }
  post {
    always {
      junit testResults: '**/target/failsafe-reports/*.xml', allowEmptyResults: false
      archiveArtifacts artifacts: 'target/screenshots/**, target/videos/**',
                       allowEmptyArchive: true
      allure includeProperties: false, results: [[path: 'target/allure-results']]
    }
  }
}
```

The pod definition includes a `selenium/standalone-chrome` container (shared memory volume for the browser), so tests talk to `http://localhost:4444`. For many tests, use a Selenium Grid (or a cloud browser service) and run test classes **in parallel** (JUnit 5 parallel execution or Failsafe forks).

### Test code

```java
@BeforeEach
void setUp() throws MalformedURLException {
    var options = new ChromeOptions()
            .addArguments("--headless=new", "--window-size=1920,1080");
    driver = new RemoteWebDriver(URI.create(System.getProperty("selenium.remote.url"))
            .toURL(), options);
}

@AfterEach
void tearDown(TestInfo info) {
    if (failed) saveScreenshot(info.getDisplayName());   // e.g. via a JUnit extension
    driver.quit();
}
```

### Practices for reliable UI tests

- Use **explicit waits** (`WebDriverWait` with conditions), never `Thread.sleep`.
- Page Object pattern; stable selectors (`data-testid`).
- Independent test data per test (created via APIs), clean-up after.
- Keep the UI suite focused on critical journeys (login, checkout); cover the rest with API and unit tests.
- Track flaky tests separately (Q14); publish trends (Allure history, Jenkins test result trends).
- Notifications with links to the report and failed screenshots.

## Q11. How would you organize build artifacts and environment-specific configuration so the same tested application version can be promoted between environments?

### Principle: build once, configure per environment

The artifact (JAR/image) that passed tests in staging must be **byte-for-byte the same** artifact deployed to production. Only **configuration** differs, and it comes from outside the artifact.

### Artifacts

| Practice | How |
|---|---|
| Immutable versions | Image tag = semantic version + commit SHA; deploy by **digest**; never overwrite tags |
| One repository per artifact type | Container registry (images), Nexus/Artifactory (JARs, Helm charts) |
| Promotion, not rebuild | Promote by re-tagging/copying the same digest to a "prod" repository or by updating the deployed digest in the prod GitOps folder |
| Provenance | SBOM, signature (cosign/Sigstore), build metadata (commit, pipeline ID); admission policies allow only signed images in production |
| Retention | Keep released versions; clean up old snapshots |

### Configuration

| Type | Where |
|---|---|
| Defaults (same everywhere) | `application.yml` inside the artifact |
| Environment-specific non-secret values (URLs, pool sizes, feature defaults) | Helm values / Kustomize overlays per environment in Git → ConfigMaps; or a config server/AppConfig |
| Secrets | Vault / cloud secret manager via External Secrets or CSI driver; never in Git or the image |
| Feature flags | Flag service with per-environment targeting |

```text
deploy/
  base/                 deployment.yaml, service.yaml (image digest placeholder)
  overlays/staging/     kustomization.yaml: replicas 2, configmap: DB_URL=staging-db...
  overlays/production/  kustomization.yaml: replicas 6, configmap: DB_URL=prod-db...,
                        image digest sha256:4f2a... (promoted from staging)
```

Spring Boot reads them through environment variables and profiles (`SPRING_PROFILES_ACTIVE=prod` only for genuinely different behaviour; avoid profile-specific logic proliferation).

### Promotion flow

```text
CI builds image sha256:4f2a... -> deployed to dev (auto) -> tests pass
  -> pipeline opens MR updating overlays/staging digest -> tests pass
  -> release MR updates overlays/production digest -> approval -> Argo CD syncs
```

### Avoid

Rebuilding for each environment (different dependencies may be resolved), environment-specific Maven profiles that change code, config baked into images, and "latest" tags.

# Part 3: Advanced and Scenario-Based Questions

Q12–Q14 are troubleshooting scenarios. Q15 is a design question and follows the five-step design format.

## Q12. A GitLab CI/CD pipeline fails. How would you identify whether the failure comes from source code, dependencies, runner configuration, credentials, or the deployment environment?

### Step 1: Locate the failing job and read the log from the first error

Which **stage** and **job** failed, and what is the **first** error (later errors are often consequences)? Check the exit code and whether the job timed out.

### Step 2: Classify with quick questions

| Question | If yes, suspect |
|---|---|
| Did the same pipeline pass on the previous commit? Does reverting the commit fix it? | **Source code** change |
| Does it fail on `main` too, without code changes? | Environment, dependencies, runners, credentials |
| Does a retry pass? | Flaky test, network, runner capacity (Q14) |
| Does it fail only on certain runners (tags)? | **Runner configuration** |
| Does the log show 401/403/`denied`/`unauthorized`? | **Credentials/permissions** |
| Does it fail only in deploy jobs, after build and tests pass? | **Deployment environment** |

### Step 3: Typical signatures

| Category | Typical log evidence | Checks |
|---|---|---|
| **Source code** | Compilation errors, failing assertions, Checkstyle/Sonar gate failures | Reproduce locally with the same command; look at the MR diff |
| **Dependencies** | `Could not resolve artifact`, checksum mismatch, `401` from Nexus, changed SNAPSHOT, new transitive version | Repository availability, mirror settings (`settings.xml`), lock versions, cache key/stale cache (`clear runner caches`) |
| **Runner configuration** | `docker: command not found`, out of disk/memory, `exec format error` (ARM vs x86), missing JDK version, Docker-in-Docker not privileged, job stuck "pending" | Runner tags, executor type, image used, runner logs, resource limits, concurrent job limits |
| **Credentials** | `401 Unauthorized`, `access denied` to registry/cluster/cloud, expired token | CI/CD variables (protected variables only available on **protected branches/tags**!), masked variable values, expired deploy tokens, OIDC trust/role conditions (project path, branch) |
| **Deployment environment** | `helm upgrade` timeout, `ImagePullBackOff`, readiness never true, quota exceeded, failed DB migration | `kubectl describe`/events in the target namespace, cluster capacity, environment config/secrets, migration logs, external dependency health |
| **Pipeline definition** | YAML errors, rules not matching, `needs` referencing missing jobs | CI Lint / pipeline editor, `rules` evaluation, included template changes |
| **External services** | Timeouts reaching Sonar, registry, package mirrors, rate limits (Docker Hub pulls) | Status pages, retry, use mirrors/proxies |

### Step 4: Reproduce in isolation

- Run the job's image locally with the same command (`docker run ... ./mvnw -B verify`).
- Use the **same runner tags**, or start a debug session (GitLab interactive web terminal for supported runners).
- Add temporary diagnostic output (`env | sort` with care for secrets, `java -version`, `df -h`).

### Step 5: Fix the cause and harden

Pin tool and image versions, use dependency proxies, make credentials short-lived via OIDC with clear branch conditions, add pre-deployment checks (cluster reachable, quota), and keep pipeline changes reviewed like code.

### Example

The deploy job failed only on a release tag pipeline with `401` from the container registry. The variable `PROD_REGISTRY_TOKEN` was **protected**, and the new tag pattern `rel-*` wasn't a protected tag, so the variable was empty. Fix: protect the tag pattern (and align release naming with `v*`).

## Q13. A build succeeds locally but fails in CI. How would you compare tool versions, dependency resolution, environment variables, and build commands?

### Compare systematically

| Area | Local | CI | How to compare |
|---|---|---|---|
| **JDK** | Version/vendor on the developer's PATH | Image's JDK | `java -version` and `./mvnw -v` in both; enforce with `maven-enforcer` `requireJavaVersion`, toolchains |
| **Maven/Gradle** | Global `mvn` | Wrapper or image's Maven | Always use `./mvnw`; commit `.mvn/wrapper/maven-wrapper.properties` |
| **Dependencies** | Cached `~/.m2` with old artifacts or locally installed SNAPSHOTs | Fresh or differently cached repository; different mirror | `./mvnw dependency:tree` in both and diff; build locally with an empty repo (`-Dmaven.repo.local=/tmp/m2`); avoid SNAPSHOT/version ranges; check `settings.xml` mirrors |
| **Build command** | `mvn package -DskipTests` or IDE build | `./mvnw -B verify` with extra profiles/flags | Run exactly the CI command locally |
| **Environment variables and properties** | Local env, `~/.mavenrc`, IDE run configs, `.env` files | CI variables | Print effective settings (`./mvnw help:effective-pom`, `help:effective-settings`); list env vars (secrets masked) |
| **OS and file system** | macOS/Windows (case-insensitive, CRLF line endings) | Linux (case-sensitive) | `ClassName.java` vs `classname.java`, resource path case, `.gitattributes` for line endings, path separators |
| **Locale/time zone** | Developer's locale/TZ | UTC, `POSIX`/`C` locale | Tests formatting dates/numbers; set `-Duser.timezone=UTC` in tests or make tests locale-independent |
| **Resources** | 32 GB laptop, many cores | 2 CPUs, 4 GB container | Out-of-memory in tests/compilation, timeouts in concurrency tests; set `MAVEN_OPTS`/Surefire `argLine` |
| **Services** | Local Docker, local DB | Docker-in-Docker or no Docker | Testcontainers needs Docker access in CI (DinD service or socket) |
| **Uncommitted files** | Files present locally but ignored or not committed | Clean checkout | `git status --ignored`; a clean clone build locally reproduces CI |
| **Test order and parallelism** | IDE runs one test class | Full suite, different order, parallel forks | Shared static state, test interdependence (Q14) |
| **Network** | Corporate VPN, direct internet | Proxy, restricted egress | Dependency downloads, external calls in tests |

### Fast reproduction

```bash
git clone <repo> /tmp/clean && cd /tmp/clean
docker run --rm -v "$PWD":/w -w /w eclipse-temurin:21-jdk ./mvnw -B verify
```

Running the CI image locally on a clean clone reproduces most "works on my machine" differences.

### Make builds reproducible

Maven Wrapper, pinned plugin versions (enforcer `requirePluginVersions`), no SNAPSHOT dependencies in release builds, dependency lock/verification (checksums), dev containers or the same build image locally and in CI, tests independent of locale/time zone/order.

### Example

CI failed with `cannot find symbol: class ConfigLoader`. Locally fine. The file was committed as `configLoader.java` (macOS is case-insensitive, Linux is not). Renamed with `git mv` and added a case-sensitivity check in the pre-commit hook.

## Q14. Automated tests fail intermittently in CI but pass when rerun. How would you investigate flaky tests without allowing retries to hide genuine defects?

### Principle

A flaky test is either a **bad test** or a **real bug that appears only sometimes** (race conditions, timing, ordering). Retries make the pipeline green but can hide real concurrency defects that will happen in production too.

### Step 1: Make flakiness visible

- Record every test result with history (JUnit XML into GitLab/Jenkins test reports, Allure trends, or a flaky-test dashboard); report "passed on retry" as a **separate status**, not as plain success.
- Measure flakiness rate per test; create a ticket automatically for any test that flakes.

### Step 2: Reproduce

- Run the test many times in a loop (`./mvnw -Dtest=OrderServiceIT -Dsurefire.rerunFailingTestsCount=0 test` in a loop, or JUnit `@RepeatedTest` locally).
- Run with the CI's constraints: limited CPU (`docker run --cpus=1`), parallel forks, random test order (JUnit 5 `MethodOrderer.Random`, Surefire `runOrder=random`).
- Capture logs, thread dumps on timeout, screenshots for UI tests.

### Step 3: Common causes

| Cause | Example | Fix |
|---|---|---|
| **Timing assumptions** | `Thread.sleep(500)` then assert async result | Await conditions (Awaitility `await().atMost(5, SECONDS).until(...)`) |
| **Shared state** | Static fields, shared DB rows, Spring context caching with modified beans | Isolate data per test (unique IDs), clean up, `@DirtiesContext` only where needed |
| **Test order dependence** | Test B relies on data created by test A | Each test sets up its own data |
| **Time and dates** | Tests failing around midnight, month end, DST | Inject a `Clock`, fixed time in tests |
| **Randomness** | Random data hitting edge cases | Log seeds, use deterministic data or property-based testing with reproducible seeds |
| **Concurrency bugs in code** | Race condition in a cache or counter | **Fix the code**: this is a genuine defect |
| **External dependencies** | Real third-party APIs, shared test environments | WireMock, Testcontainers, contract tests |
| **Resource limits** | Slow CI runners → timeouts | Realistic timeouts, fewer parallel forks, more runner resources |
| **Async infrastructure** | Kafka consumer not yet assigned partitions when the test sends | Wait for assignment/readiness, use test utilities |
| **UI tests** | Element not yet clickable, animations | Explicit waits, stable selectors, disable animations |

### Step 4: Policy on retries and quarantine

- Retries allowed only as a **temporary** measure, with flaky results reported and counted.
- **Quarantine**: move a known-flaky test into a separate, non-blocking suite with an owner and a deadline (e.g. 2 weeks); it still runs and reports.
- Never quarantine without a ticket; tests in quarantine too long are fixed or deleted (and the coverage gap addressed).
- If investigation shows a real race condition, treat it as a **production bug** with priority.

### Example

`PaymentEventsIT` failed 1 in 30 runs. The test published an event and asserted the DB row after `sleep(1000)`. On slow runners the consumer took 1.5 s because partition assignment was still running. Replaced the sleep with Awaitility and waited for the consumer's partition assignment before publishing. Separately, repeated runs revealed a real bug: duplicate events weren't idempotent under concurrent delivery, which was fixed with a unique constraint.

## Q15. How would you design a pipeline for safe production releases, including validation gates, deployment checks, artifact traceability, and rollback?

### Step 1: Clarify requirements

- **Functional**:
  - Take any merged change of `orders-service` (and 40 sibling services) to production through automated stages.
  - Gates: tests, quality, security, approvals where required; progressive production rollout; automated rollback.
  - Full traceability: from a running pod to its commit, review, tests, approvals and change record.
- **Non-functional**:
  - Lead time from merge to production under 1 day (target: hours).
  - Change failure rate < 10%; time to restore < 30 minutes.
  - Regulated environment: evidence of review, segregation of duties (author can't approve own production release), audit trail retained.

### Step 2: Estimate scale

- 40 services × ~5 merges/day = 200 pipeline runs/day on `main`, plus ~600 merge request pipelines.
- Production deploys: ~50/day across services.
- Build + test time target: < 15 minutes for MR pipelines (parallel jobs, caching).
- **What this tells us:** the pipeline must be **standardised** (shared templates/components) so 40 services get the same gates; manual steps must be minimal, or they become the bottleneck; rollback must be automated because 50 deployments a day can't rely on humans watching dashboards.

### Step 3: High-level design

```text
MR pipeline: build -> unit tests -> integration/contract tests -> SAST, SCA, secrets
             -> Sonar quality gate -> review + approvals (CODEOWNERS) -> merge
Main pipeline (build once):
   package -> image -> SBOM + vulnerability scan -> sign (cosign) + provenance
   -> push to registry (digest) -> record release metadata
Promotion (GitOps repository per environment):
   dev (auto) -> automated acceptance tests
   staging (auto) -> E2E smoke, performance baseline, DB migration dry-run
   production (approval or policy-based auto) -> Argo CD sync
      -> Argo Rollouts canary 5% -> 25% -> 50% -> 100% with metric analysis
      -> auto-rollback on failed analysis; post-deploy smoke tests
Cluster admission policy: only signed images from the trusted registry, with provenance
Release ledger: version, digest, commit, MR, tests, approvals, deploy time, outcome
```

### Step 4: Deep dive

**Validation gates (fail fast, cheap first)**

| Gate | Blocks when |
|---|---|
| Compile + unit tests | Any failure |
| Integration and contract tests | Provider breaks a consumer contract |
| Quality gate | New code coverage < 80%, new critical issues |
| Security | Critical vulnerabilities with a fix available, leaked secrets, licence violations |
| Review | Missing approvals from code owners; author approving own change |
| Staging verification | Smoke/E2E failure, performance regression > 20% on key endpoints |
| Change policy | Freeze windows, missing change record (created automatically from MR data) |

**Database migrations**

Expand/contract only (checked by a migration linter that flags destructive statements); migrations run as a separate step before the rollout; migrations tested against a production-like copy in staging.

**Deployment checks**

- Kubernetes rollout health (readiness, no crash loops, `progressDeadlineSeconds`).
- Canary analysis compares canary vs stable: 5xx rate, p99 latency, business KPIs (orders completed), saturation.
- Post-deploy smoke tests of critical journeys; synthetic monitoring.
- Deployment markers on dashboards; alerts routed to the deploying team.

**Artifact traceability**

- Image tagged with version + commit SHA; deployed **by digest**.
- **SBOM** attached; signed with cosign; **SLSA provenance** (which pipeline built it from which commit).
- Admission controller (Kyverno/Gatekeeper/Sigstore policy controller) rejects unsigned images or images not built by the trusted pipeline.
- Release ledger links digest → commit → MR → tickets → test reports → approvers → deployment times.

**Rollback**

| Situation | Mechanism |
|---|---|
| Canary fails analysis | Automatic: traffic back to stable, canary scaled down |
| Problem found after 100% | One-click: Argo Rollouts abort/undo or GitOps revert to the previous digest (old ReplicaSet kept warm for a period) |
| Behaviour problem in a flagged feature | Turn off the feature flag (no deploy) |
| Schema incompatible | Prevented by expand/contract; otherwise roll forward with a fix |

Rollback is **rehearsed** (game days) and measured (time to restore).

**Segregation of duties and audit**

Production approvals by a different person than the author (or automated policy approval for low-risk changes with full test evidence); all pipeline logs and approvals retained; no direct `kubectl` write access to production for humans (break-glass only, audited).

### Step 5: Trade-offs and bottlenecks

| Decision | Benefit | Cost |
|---|---|---|
| Build once, promote by digest | What was tested is what runs | Registry and GitOps promotion tooling |
| Automated canary analysis | Fast, objective rollback | Needs good metrics and enough traffic |
| Signed images + admission policy | Supply-chain protection, traceability | Key management, policy maintenance |
| Manual approval for production | Compliance, human judgement | Slower lead time; approvals can become rubber stamps (use risk-based approval) |
| Shared pipeline templates | Consistency across 40 services | Central team must evolve them without breaking teams |

**Bottlenecks**: slow test suites (parallelise, test pyramid), flaky tests blocking releases (Q14), approval queues (risk-based automation), shared staging environment contention (ephemeral environments).

### Before/after: how an answer sounds

**Before**

> "Jenkins builds the code, runs tests, and if they pass we deploy to production with a script."

**After**

> "Merge requests must pass build, unit, integration and contract tests, security scans, the Sonar gate and code-owner review. Main builds the image once, attaches an SBOM, signs it with provenance and promotes the same digest through GitOps environments: dev, staging with smoke and performance checks, then production. Production uses an Argo Rollouts canary with automated analysis of errors, latency and business KPIs, and rolls back automatically if the analysis fails. Migrations are expand-and-contract so rollback stays safe, admission policies accept only signed images from the pipeline, and a release ledger links every running digest to its commit, reviews, tests and approvals."

### Remember this

**A safe release pipeline builds once, gates early, deploys progressively with automatic analysis, keeps rollback one step away, and records the whole chain from commit to running pod.**

### Quick self-check

Why deploy production by image digest instead of a tag like `1.4.2`?

*(Answer: A tag can be moved to a different image, but a digest identifies exact content. Deploying by digest guarantees production runs the image that passed staging, and admission policies can verify its signature.)*
