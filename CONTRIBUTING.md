# Contributing to bolt.gives (Alpha)

`bolt.gives` is an **alpha testing mirror** of the upstream project `stackblitz-labs/bolt.diy`.

We use this repo to test larger or riskier changes in isolation, then upstream the results as focused pull requests to the official project.

- Upstream (official): https://github.com/stackblitz-labs/bolt.diy
- Alpha repo (this): https://github.com/embire2/bolt.gives

## How Contributions Work

Contributions are welcome and follow the same workflow as `bolt.diy`:

1. Fork the repository.
2. Create a feature or fix branch.
3. Write code and tests.
4. Open a pull request (PR) back to `embire2/bolt.gives`.

Direct pushes to `main` should be reserved for repository maintenance.

## Pull Request Requirements

### 1. One feature/bug per PR

Keep PRs focused. Bundling unrelated changes slows review and makes it hard to revert/bisect.

### 2. PR title must use Conventional Commits

This repo uses semantic PR title checks. Use a conventional prefix:

- `fix: ...`
- `feat: ...`
- `docs: ...`
- `refactor: ...`
- `test: ...`
- `chore: ...`

Use a **lowercase** prefix and a **lowercase** first letter after the colon (example: `fix: improve xyz`, not `Fix: Improve xyz`).

### 3. Tests are required

At minimum, run:

```bash
pnpm run typecheck
pnpm run lint
pnpm test
```

If your change touches core user flows (chat streaming, providers, file actions, deployments, etc.), also run an **end-to-end smoke test** locally (see below).

## Local Development Setup

### 1. Fork + clone

1. Fork `embire2/bolt.gives` to your GitHub account.
2. Clone your fork:

```bash
git clone https://github.com/<your-username>/bolt.gives.git
cd bolt.gives
```

3. Add the alpha repo as `upstream` and fetch it:

```bash
git remote add upstream https://github.com/embire2/bolt.gives.git
git fetch upstream
```

### 2. Create a branch

Create your branch from `upstream/main`:

```bash
git checkout -b feat/<short-name> upstream/main
```

Use `fix/<short-name>` for bug fixes.

### 3. Install dependencies

```bash
pnpm install
```

### 4. Configure environment

Create your local env file and add provider keys:

```bash
cp .env.example .env.local
```

Edit `.env.local` and add your keys (example for OpenAI):

```bash
OPENAI_API_KEY=...
```

Do not commit `.env.local` (it is gitignored).

### 5. Run the dev server

```bash
pnpm run dev
```

## End-to-End Smoke Test (Required For Core Changes)

If your PR affects chat streaming, LLM providers, or anything user-facing in the build/discuss flow:

1. Set at least one provider key in `.env.local` (example: `OPENAI_API_KEY`).
2. Start the dev server: `pnpm run dev`
3. Open the app at `http://localhost:5173`
4. Select the provider/model you configured and send a simple prompt (example: "Reply with OK").
5. Confirm the response renders and streaming completes without errors.

If you prefer a command-line smoke test, you can POST to `/api/chat` while the dev server is running, but do not paste API keys into issue threads, PRs, or commit messages.

## Submitting Your PR

1. Push your branch:

```bash
git push -u origin HEAD
```

2. Open a PR from your fork to `embire2/bolt.gives` (`main`).
3. In the PR description, include:
   - What changed and why
   - Any new settings/env vars
   - How you tested (commands + what you verified)

## Keeping Your Fork Up To Date

```bash
git fetch upstream
git checkout main
git merge upstream/main
git push origin main
```

Or use `rebase` if that is your preferred workflow.
