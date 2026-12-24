# reefstack
Reef Stack: an original undersea falling-block game, built through a software factory

House rules for humans and agents are in [`CODING_STANDARDS.md`](CODING_STANDARDS.md).
Run `npm run dev` to start the app and `npm run check` before a pull request.

## The factory

Labels start agents in GitHub Actions. A person always does the merge.

| Label | What happens |
|---|---|
| `agent:explore` (issue) | An agent explores every issue with this label, closes duplicates, and adds `easy-call` or `needs-a-human`. |
| `agent:implement` (issue) | An agent builds it, opens a draft PR and adds `agent:review`. |
| `agent:review` (PR) | A fresh agent reviews the PR, fixes what it can and posts a verdict, with a list of things to check by hand. |
| `agent:smoke` (issue) | An agent replies and changes nothing. It tests the setup. |

To retry a run, add its label again. If the repo variable `FACTORY_AUTO_IMPLEMENT` is
`true`, easy calls go straight to `agent:implement`; otherwise they wait for you.

Each agent lives in `.sandcastle/agent-workflows/<name>/`. Agents never get a GitHub token;
only the workflow steps around them do.
