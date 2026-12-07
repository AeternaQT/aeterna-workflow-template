# Repository Boundary Contract

Defines boundaries between the **internal development repository** and any **public release artifact repository**.

| Repository Role | Contents | Push Rule |
| :--- | :--- | :--- |
| **Development Repo (Source of Truth)** | Full source, `.handoff/`, research briefs, task packets, agent state, internal docs, gate evidence | All daily development & PRs go here |
| **Public Release Repo (Optional)** | Clean source archive, concise public README, LICENSE, SECURITY, CHANGELOG | Official release tags by human operator ONLY |

## Agent Rules
- Never push internal `.handoff/`, `.env`, databases, or private logs to a public release remote.
- Before pushing, verify `git remote -v` matches the intended target.
- If unsure, stop and report `NEEDS_DECISION`.
