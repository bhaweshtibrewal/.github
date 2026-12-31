# How to help

Thank you. You do not need to be a programmer: most of what is here is plain text. If this repository has its own guide, follow that one.

## Where does it go?

| You want to | Do this |
|---|---|
| Say that something is wrong or broken | **Issues** tab of the repository where you saw it, then **New issue**. Pick a form |
| Suggest something new | The same place, form "Suggest an agent or a skill" |
| Fix it yourself | Open the file, press the pencil, change it, press the green button |
| Find something small to do | [Good first issues](https://github.com/bhaweshtibrewal/ai-agents/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22good%20first%20issue%22) |
| Report a security problem | **Security** tab, then "Report a vulnerability". Never a public issue |

There is no wrong door. If it belongs somewhere else, we move it.

## Fix the text of an AI agent in your browser

1. Open the agent's repository and go to `skills/<name of the agent>/SKILL.md`. Its page has a direct link under "Make this agent better".
2. Press the pencil. GitHub offers to make your own copy: say yes.
3. Change the words. One thing at a time is best.
4. Press **Commit changes**, then **Propose changes**, then **Create pull request**. Say in one or two sentences what was wrong.

You do not have to install anything, run anything or change a second file. We do the rest: the same words in the other files, the changelog and the next version. Your name goes on the agent's page.

Three files are the same in many agents: `references/crew.md`, `scripts/check_draft.py` and `tools/check_repo.py`. For those please open an issue, because a change has to reach all of them.

## Change a program

You need Python 3.9 or later and nothing else. A Mac asks once to install it when you type `python3`. In the folder of an agent:

```bash
python3 tests/run_all.py
```

It ends with `0 failed` after a few seconds, for some agents after half a minute. Add a small test that fails without your change. Repositories with a `package.json` use `npm ci`, then `npm test`.

## What happens next

- **The checks wait.** On your first pull request GitHub waits until one of us starts them. That is a safety setting and says nothing about your change.
- **"Lint skipped" is normal.** One check needs a private word list. We run it for you.
- **An answer:** every issue gets an answer or a fix within 15 days. We look at pull requests within a few days.
- **We read every line** before we merge. If we say no, we say why.

## Two rules

- Everything here is public. No passwords, keys, customer data or real people's details. Made-up examples are welcome.
- Send only what you wrote or have the right to share. Your work is released under the licence of the repository you send it to.
