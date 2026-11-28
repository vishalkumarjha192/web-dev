# Lesson 20 – Production Deployment, CI/CD & DevOps for Node.js

> Category: Deployment

## Learning objectives
Understand CI/CD, DevOps lifecycle, GitHub Actions, YAML, automated tests, Docker publishing, secrets, cloud deployment, production configuration, monitoring, rollback, deployment strategies and scaling.

## CI/CD
- Continuous Integration: integrate code frequently and run automated checks.
- Continuous Delivery: build and validate releases so they are ready to deploy.
- Continuous Deployment: automatically deploy eligible changes that pass the pipeline.

## DevOps lifecycle
```text
Plan -> Code -> Build -> Test -> Release
 ^                              |
 |                              v
Monitor <- Operate <- Deploy <---+
```

## GitHub Actions concepts
- Workflow: YAML automation definition.
- Event: trigger such as push or pull request.
- Job: work executed on a runner.
- Step: individual action or command.
- Runner: machine executing jobs.
- Secret: protected value exposed to authorized workflow contexts.

Workflow path: `.github/workflows/ci.yml`.

## CI example
```yaml
name: Node CI
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v7
        with:
          node-version: '22'
          cache: npm
      - run: npm ci
      - run: npm test
```
Review action versions; high-assurance workflows can pin third-party actions to reviewed full commit SHAs.

## Docker publishing
Pipeline: checkout → tests → build image → authenticate → push image. Registries include Docker Hub and GHCR. Grant least-privilege permissions such as `packages: write` only to the publishing job.

## GitHub Secrets
Store credentials in repository/environment secrets and reference with `${{ secrets.NAME }}`. Never echo secrets, commit `.env` or expose backend keys through frontend build variables.

## Deployment
Render supports Git-based deployment and deploy hooks. Railway supports CLI and configured service deployment. Ensure only the intended pipeline controls production; avoid duplicate triggers.

## Production configuration
Keep development, test and production settings separate. Configure database URLs, JWT keys, AI keys and logging settings outside source code.

## Logging, monitoring and observability
- Logs: event records.
- Metrics: request rate, latency, error rate, CPU/memory.
- Traces: a request journey across services.
Use structured logs (e.g. Pino) and never log passwords, tokens or API keys.

## Health checks and shutdown
- Liveness: is the process alive?
- Readiness: can it serve traffic, including required dependencies?
Graceful shutdown stops new traffic, allows active requests to finish where possible, closes DB/resources and exits within a bounded timeout.

## Deployment strategies
- Recreate: stop old, start new.
- Rolling: replace instances gradually.
- Blue-green: maintain two environments and switch traffic.
- Canary: send a small share of traffic to the new release first.

## Rollback
Restore a previous known-good release. It does not automatically reverse database migrations or external side effects. Use backward-compatible schema changes and explicit recovery plans.

## Scaling
- Vertical: increase resources on one instance.
- Horizontal: add instances.
- Load balancer: distributes traffic.
- Connection pool: reuses database connections.
- Multi-instance Socket.IO may need a shared adapter such as Redis and appropriate transport/session configuration.

## AI Student Assistant CI/CD architecture
```text
Developer -> GitHub -> Actions -> Jest/Supertest
                         |             |
                         +---- tests pass
                                      |
                                Docker build
                                      |
                                GHCR / Hub
                                      |
                               Render / Railway
                                      |
                                Production API
                              /       |        \
                          MongoDB   AI API   Socket.IO
                                      |
                                     RAG
```

## Post-deployment verification
Test health endpoints, DB connectivity, registration/login, protected routes, CRUD, AI calls, RAG retrieval/citations, Socket.IO, logs and latency.

## Interview / viva
1. CI vs Delivery vs Deployment?
2. Explain workflow/job/step/runner.
3. Why use npm ci?
4. What is GHCR?
5. How do GitHub Secrets work?
6. Liveness vs readiness?
7. What is graceful shutdown?
8. Explain rolling, blue-green and canary.
9. What is rollback?
10. Vertical vs horizontal scaling?
11. What does a load balancer do?
12. Why use Redis for distributed Socket.IO?

## Assignments
1. Create GitHub Actions workflow for Jest.
2. Build and publish Docker image to GHCR.
3. Configure GitHub deployment secrets.
4. Deploy a test-gated backend to Render or Railway.
5. Add structured logging and health checks.
6. Document rollback procedure.
7. Draw the full AI Student Assistant CI/CD architecture.
