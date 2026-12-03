# Bedrock AgentCore Workshop

Workspace for the Amazon Bedrock AgentCore workshop labs.

## Workshops

- **Workshop 1:** [Getting Started with Amazon Bedrock AgentCore](https://catalog.workshops.aws/agentcore-getting-started/en-US)
- **Workshop 2:** [Diving Deep with Amazon Bedrock AgentCore](https://catalog.workshops.aws/agentcore-deep-dive/en-US)

## Dev container

Open this folder in VS Code and choose **Reopen in Container**. The container
installs everything the labs need:

| Tool | Why | Minimum version | Check |
| --- | --- | --- | --- |
| Node.js | Runs the AgentCore CLI | 22.x | `node --version` |
| uv | Manages Python environments and dependencies for your agent | 0.4+ | `uv --version` |
| AWS CLI | Authenticates to AWS and verifies your setup | 2.x | `aws --version` |
| Git | Version control (used by `agentcore create`) | 2.x | `git --version` |
| jq | Parses CLI JSON output and streamed `agentcore invoke` responses | 1.6+ | `jq --version` |
| AgentCore CLI | Creates, deploys, and invokes agents | 1.3.0 (pinned) | `agentcore --version` |

The container mounts `~/.aws`, `~/.claude`, `~/.gitconfig`, and `~/.config/gh`
from the host and sets the region to `us-west-2` (`AWS_REGION` and
`AWS_DEFAULT_REGION`).

AWS credentials come from one of two places:

- **Session tokens:** if `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, and
  `AWS_SESSION_TOKEN` are exported in the shell that launches VS Code, they are
  passed into the container and take precedence.
- **Profile:** otherwise the container uses the host's `AWS_PROFILE` (falling
  back to `default`) from the mounted `~/.aws`.

The session-token variables are read when the container starts. When they
expire, export the new values in a container terminal, or export them on the
host and rebuild the container.

### Claude Code

Claude Code in the container uses your claude.ai login, not Bedrock. It reads
the same `~/.claude` folder as your host, so it shares your login, model, and
settings from `~/.claude/settings.json`.

The first time you run `claude` in the container, expect the one-time onboarding
prompts (theme, trust this folder, and so on). The container keeps that state in
`~/.claude/.claude.json` (set by `CLAUDE_CONFIG_DIR`), so later containers and
rebuilds skip it. Your host's Claude Code does not use that file.

If the container asks you to sign in, or your login has expired, run `/login`
once. The host and container share the same credentials file, so signing in on
either one covers both.

## AgentCore CLI

The dev container installs the CLI with:

```bash
npm install -g @aws/agentcore@1.3.0
```

### Stay on the pinned CLI version

The labs are validated against CLI 1.3.0, and upgrading past it can break them.

- Do not run `agentcore update`, `npm install -g @aws/agentcore@latest`, or
  `npm update -g`.
- Ignore the CLI's "Update available" message.
- If `agentcore --version` ever shows a different version, run the install
  command above again.
