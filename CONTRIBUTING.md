# Contributing

Thanks for helping. Bug reports, ideas and pull requests are welcome.

This is the shared guide. If a repo has its own contributing guide, follow that one.

## Before you share anything

Issues and pull requests are public. Never include passwords, API keys, tokens, client data or personal data.
Replace real values with made-up ones. Report security problems in private: see the repo's security policy.

## Suggest a change

- **Something is broken.** Open an issue with the bug form.
- **A small fix.** Open a pull request.
- **A large change.** Open an issue first, so we can agree on it before you spend time.

## Improve an AI crew agent

This part is only for the agents in [the AI crew](https://github.com/bhaweshtibrewal/xtarvrse-skills). Pick one way:

1. **From your AI tool.** Connect the [crew MCP server](https://github.com/bhaweshtibrewal/bhaweshtibrewal-crew) and
   ask your AI tool to use `suggest_improvement`. It shows you the exact text first. Nothing is sent until you
   approve it. What you send becomes a public pull request.
2. **On GitHub.** Open a pull request in that agent's repo or use the "Improve an agent" issue form.

Keep each suggestion general, so it helps everyone who uses the agent. Leave out names, companies and project details.

## Open a pull request

1. Fork the repo and make a branch.
2. Change one thing at a time.
3. Run the repo's checks (below).
4. Open the pull request. Say what changed, why and how you tested it.

## Run the checks

Each repo is a little different. Look in its README and in `.github/workflows/`, which lists the checks that run on
a pull request. Common ones:

| If the repo has | Run |
|---|---|
| `tests/run_all.py` | `python3 tests/run_all.py` |
| `package.json` | `npm ci`, then the scripts it lists, such as `npm test` |
| Any files at all | `gitleaks detect --source .` to look for secrets |

Some checks need a private setting and are skipped on forks. A maintainer runs those before merging.

## Licence

By contributing you agree that your work is released under the licence of the repo you contribute to. Only send work
you wrote or have the right to share.
