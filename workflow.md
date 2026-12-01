# Workflow: Spec-Driven Development

- Every project uses OpenSpec, managed with Claude Code: `openspec init --tools claude`.
- Spec before code: do not create service folders or write code before there is a proposal for it.
- Flow: explore (think it through) → propose (proposal, specs, design, tasks) → apply (implement) → archive (merge into specs).
- On archive, always sync the change's delta specs into the main specs; do not ask whether to sync. Stop and ask only when a capability cannot be synced (for example, a MODIFIED requirement with no main spec).
- Keep each change small: one service or one feature per proposal.
- The first change of every new repo is `<repo>-init`: only the empty repo (`.gitignore`, `README.md`, Graphify setup), with `skip_specs: true`. Project files and code come in later changes.
- Build in small reviewable steps, each its own change and commit: empty project that builds, then dockerize, then one feature at a time with its tests. Stop after each step for my review.
- Add only what the current change needs. No tools, infrastructure, services, or code written in advance "for later".
- When a step is done, suggest the next step as a short, ready-to-paste `/opsx:*` command. I never type the `NNN-` number; the assistant computes it and adds it to the change name.
- Every change goes through all four steps in order: `/opsx:explore`, `/opsx:propose`, `/opsx:apply`, `/opsx:archive`. When suggesting a new change, always suggest `/opsx:explore` first, never jump straight to `/opsx:propose`.
- Change names start with a three-digit sequence number in creation order, counted across the whole project: `001-<name>`, `002-<name>`. On archive the number stays after the date: `YYYY-MM-DD-NNN-<name>`, so archives sort in the order the work was done. Capabilities in `openspec/specs/` are not numbered.
- Constraints the assistant cannot infer from the code (naming, stack, repo layout, database decisions, scope) go in the project's `openspec/config.yaml` under `context`.

## Multi-repo projects

- A project with several repos keeps them side by side in one local folder named after the project (for example `~/Desktop/<Project>/`).
- A central `<project>-specs` repo in that folder holds OpenSpec for the whole project: specs, changes, and `config.yaml` for every repo.
- Code repos hold code only. Changes are proposed and archived in `<project>-specs`; `apply` writes code into the target repo.
- After `apply`, I review the code repo's changes; after my approval it is committed (see [git.md](git.md)).
- `<project>-specs` is committed only once per change, after `archive`. Propose, apply, and archive edits to it stay uncommitted until then.
