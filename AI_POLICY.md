# AI Policy

AI tools are welcome here. This policy exists so that reviewers can trust that a person understands every change, and so contributors know what we expect up front. It follows the approach of projects such as [sagent's AI_POLICY.md](https://github.com/rekursiv-ai/sagent/blob/main/AI_POLICY.md).

## What we expect

- **A human opens the pull request, except as allowed below, and answers review questions in their own words.** AI tools (Copilot, Claude, Cursor, ChatGPT, and similar) may help write code, tests, comments and docs; the human behind the PR remains responsible for what ships.
- **Disclose meaningful AI help in the pull request description.** A one-line note is enough, e.g. AI-assisted: Claude drafted the test scaffolding; I reviewed and rewrote the assertions.
- **AI-generated text in comments goes in a quote block**, marked as AI-generated, not presented as your own prose.
- **No pull requests or comments opened autonomously by agents.** A human creates them and stands behind them. Exception: an agent working on a task the repository owner assigned may open the pull request, under [`AGENTS.md`](AGENTS.md); the owner stands behind it.
- **At most 2 open pull requests per contributor per repository at a time**, so reviews stay fast.
- **Maintainers may close pull requests that don't follow this policy**, with a short note explaining why and what would make the PR acceptable.

## Not in scope

- Banning AI tools - they are welcome and used by this organization itself.
- Dependency bots and CI automation.
- Repository visibility, access or settings changes.

## Disclosure

Add a line like this to the PR description when AI meaningfully contributed:

    AI-assisted: <tool> was used for <what>; I reviewed and tested the result.

## Scope

This policy applies to every public AIKitLLC repository by default. A repository may adopt a stricter policy in its own AGENTS.md or CONTRIBUTING.md; stricter policies win for that repository.
