# OpenCode + Groq GitHub Actions Setup

This repository can run an autonomous coding task in a GitHub-hosted runner. The workflow uses OpenCode CLI with Groq's OpenAI-compatible API and creates a pull request from a dedicated branch. It never merges or deploys.

## One-time setup

1. Open the repository's **Settings → Secrets and variables → Actions**.
2. Create a repository secret named `GROQ_API_KEY` and paste the Groq API key.
3. Ensure GitHub Actions are enabled for the repository.
4. Review `.github/workflows/opencode-agent.yml` and `opencode.json`.

Do not put the API key in source files, workflow YAML, issues, or commit messages.

## Run from an iPhone or browser

### From an Issue

1. Open or create an Issue in this repository.
2. Add a comment beginning with `/oc ` followed by the task, for example:

   `/oc Continue the implementation from project/BUILD_STATUS.md. Follow prompts/00-START-HERE.md and execute the next incomplete phase. Update status, decisions, risks, and traceability. Run all relevant checks.`

3. The workflow accepts Issue commands only from the repository owner. It ignores comments from other users and comments on pull requests.
4. Open **Actions → K3RITO Autonomous Coding Agent** to monitor execution.
5. When complete, the workflow pushes a new `opencode/*` branch and opens a pull request against the repository's default branch.

### From Actions (manual dispatch)

1. Open **Actions → K3RITO Autonomous Coding Agent**.
2. Select **Run workflow**.
3. Enter the development task and start the workflow.
4. Review the generated pull request when it finishes.

## Safety boundaries

- The workflow is limited to commands from the repository owner when triggered by an Issue.
- Every run works on a new branch; it does not push directly to the default branch.
- The workflow opens a pull request but never merges it or deploys the application.
- Review all changes and CI results before merging.
- The Groq key is supplied only as a GitHub Actions secret.
- Groq Free Tier limits and model availability are controlled by Groq and can change. When the free quota is exhausted, a run may fail until the quota resets. No paid fallback is configured.

## Model configuration

The root `opencode.json` defines Groq's OpenAI-compatible endpoint and the following model IDs:

- Primary: `openai/gpt-oss-120b`
- Smaller fallback available for manual selection: `openai/gpt-oss-20b`

The workflow currently selects the primary model. Change the workflow model explicitly if the primary model becomes unavailable or your Groq account has different model access.
