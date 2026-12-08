# Ackana agent

A task handed over in [Ackana](https://ackana.com) (*Předat agentovi*) starts an AI agent in your own CI: Claude Code or Codex, in GitHub Actions or GitLab CI. The agent reads the task, its comments and the documentation through Ackana's MCP server, creates a branch named after the task, opens a pull or merge request and writes back to the task what it did. If something is unclear, it asks on the task and stops instead of guessing.

The agent runs in your CI, on your key. Ackana never sees the key: it only starts the job and sees the pull request.

[Česky](README.cs.md)

## What you need

- A token from Ackana: *Settings › AI access*, access *Read and write*.
- An API key: Anthropic (Claude Console) for Claude Code, OpenAI for Codex. Usage is billed to the key's owner, the company.

**No subscription in CI.** Ackana starts the job by itself, and Anthropic does not allow an application to route requests through a Claude subscription on its users' behalf; OpenAI allows ChatGPT sign-in in CI only on private runners. So the jobs take API keys only. Your subscription works where you use it yourself: in your own Claude Code, claude.ai, ChatGPT or Codex, connected to Ackana through MCP (*Settings › AI access*).
- The repository connected to the project in Ackana: *Project settings › Repositories*.

## GitHub Actions

1. *Settings › Secrets and variables › Actions*: add `ANTHROPIC_API_KEY` for Claude Code, `CODEX_API_KEY` for Codex, and `ACKANA_MCP_TOKEN`.
2. Add `.github/workflows/ackana-agent.yml` to the branch you hand tasks over from. Ackana shows the file with your installation's address under *Project settings › Repositories*, or:

   ```yaml
   name: Ackana agent
   on:
     repository_dispatch:
       types: [ackana-task]
   permissions:
     contents: write
     pull-requests: write
     id-token: write
   jobs:
     agent:
       uses: ackana/ackana-agent/.github/workflows/claude.yml@v1
       secrets:
         ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
         ACKANA_MCP_TOKEN: ${{ secrets.ACKANA_MCP_TOKEN }}
   ```

   For Codex: `codex.yml`, with `CODEX_API_KEY`, `ACKANA_MCP_TOKEN` and optionally `ACKANA_GITHUB_TOKEN`, and without `id-token`.
3. *Settings › Actions › General › Workflow permissions*: tick *Allow GitHub Actions to create and approve pull requests*.

Inputs (`with:`): `mcp_url`, the Ackana MCP endpoint (default `https://app.ackana.com/mcp`), and for Claude Code `allowed_bots`, the app that hands tasks over (default `ackana[bot]`).

## GitLab CI

1. *Settings › CI/CD › Variables*, masked: `ANTHROPIC_API_KEY` or `CODEX_API_KEY`, and `ACKANA_MCP_TOKEN`. Optionally `ACKANA_GIT_TOKEN`, a project access token with `write_repository`: a push with the job token starts no pipeline.
2. Include the job in `.gitlab-ci.yml`:

   ```yaml
   include:
     - remote: 'https://raw.githubusercontent.com/ackana/ackana-agent/v1/gitlab/claude.yml'
       inputs:
         stage: test
   ```

   For Codex: `gitlab/codex.yml`. Inputs: `stage` (default `test`) and `mcp_url`. Your other jobs run in the agent's pipeline too; leave them out with the rule `$ACKANA_TASK == null`.
3. *Settings › CI/CD › Job token permissions*: turn on *Allow Git push requests to the repository* (GitLab 18.4 and later). The agent opens the merge request with push options.

## Versions

`v1` moves with fixes that keep its inputs and secrets. To freeze the job, use a commit SHA instead of `v1`.

## Be careful with

- The task's text, comments and documentation are the agent's brief and can contain instructions it follows (prompt injection): whoever may write to the project's tasks influences what the agent does.
- Pass the agent only the secrets it needs. The examples above name them one by one rather than `secrets: inherit`.
- The agent does not close the task. A person reviews its pull or merge request.

## License

[MIT](LICENSE)
