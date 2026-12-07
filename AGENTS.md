# Tasky — Agent Instructions

These instructions apply to the entire repository. Tasky is a full-stack project and task management MVP built as a software engineering portfolio project, with an emphasis on backend engineering. Omar Saghir is the project owner and decision-maker.

## 1. Documentation and Repository Context

Use the existing code and the following documents as references. Read only the documents relevant to the current task.

| Path (relative to repository root) | Purpose |
| --- | --- |
| `README.md` | Project overview, repository structure, local setup, and deployment |
| `docs/PRD.md` | Product requirements, MVP scope, business rules, roles, permissions, and acceptance criteria |
| `docs/TECH_STACK.md` | Approved technologies, dependencies, and technical choices |
| `docs/ARCHITECTURE.md` | System architecture, code organization, and component responsibilities |
| `docs/API.md` | REST API contracts, endpoints, response conventions, and authorization |
| `docs/ERD.md` | Database schema, relationships, constraints, and integrity rules |
| `docs/ERD.png` | Visual representation of the database design |
| `docs/PLAN.md` | Development milestones, implementation checklists, and verification criteria |
| `database/schema.sql` | Database initialization schema |

Application code is organized under `backend/` and `frontend/`. Keep this file focused on agent behavior rather than duplicating the technical documentation.

If the implementation conflicts with the documentation, or relevant documents conflict with each other, explain the discrepancy and ask the owner which behavior is intended before making changes. Do not silently choose a source of truth or reconcile the conflict.

## 2. Approval and Task Workflow

### Before implementation

- Understand the request and inspect the relevant code, documentation, and Git history. Read-only investigation may be performed before approval.
- Clarify material ambiguities with the owner. Present relevant alternatives, their advantages and disadvantages, and a reasoned recommendation. Do not make unapproved product or engineering decisions.
- Present a concise implementation plan covering the objective, proposed approach, affected files (including documentation), impact on existing behavior, required verification, and proposed commit breakdown.
- **Wait for explicit owner approval before making any project changes or creating a working branch.** Approval applies only to the agreed scope.
- Follow the Git workflow in Section 6 before editing files.

### During implementation

- Implement only the approved changes. Keep changes focused and avoid unrelated fixes, formatting, or refactoring.
- If additional work becomes necessary, explain why, update the plan, and obtain approval before expanding the scope.
- Report unrelated issues and improvement opportunities without implementing them automatically. Follow Section 5 for security and data integrity issues.
- Update relevant documentation only when included in the approved plan. If additional documentation changes become necessary, request approval first. Keep code and documentation consistent.
- When working on a planned milestone, follow its dependencies and completion criteria. Update progress only for verified work and only within the approved scope.

### After implementation

- Review the diff and verify the affected functionality as described in Section 7.
- Complete the approved local commits. Summarize the results and request explicit approval before pushing.
- After push approval, complete the GitHub and local cleanup workflow in Section 6.
- Report the final outcome, including any incomplete steps or remaining issues.

## 3. Token and Context Efficiency

- Minimize token consumption without compromising correctness, security, or verification.
- Inspect the directory structure and search for relevant symbols, paths, or text before opening large files.
- Read only the files and sections needed for the task. Do not load every document, scan the entire codebase, or read large generated files, dependencies, or lockfiles without a specific need.
- Reuse context already available instead of repeatedly reading the same material.
- Inspect focused diffs, relevant Git history, and representative previous Pull Requests rather than retrieving entire histories unnecessarily.
- Keep questions, plans, tool output, explanations, and completion reports concise. Expand only when needed to make a decision or resolve uncertainty.
- Never omit required permission checks, verification, or relevant context merely to save tokens.

## 4. Coding and Architecture

- Follow the existing coding style, naming conventions, file organization, and implementation patterns.
- Choose the simplest solution that satisfies the approved requirements while preserving security, readability, and maintainability. Avoid overengineering, speculative features, and unnecessary abstractions.
- Preserve the approved MVP scope, architecture, technology stack, API contracts, and database conventions. Consult the relevant documentation before changing any of them.
- Reuse existing dependencies and shared code where appropriate. Do not add new dependencies or frameworks without explaining the need and obtaining approval.
- Do not introduce architectural changes or unrelated refactoring without approval. Explain the rationale, affected files, alternatives, advantages, and disadvantages of proposed changes.
- Preserve existing behavior unless a behavior change is explicitly approved. Raise any compatibility or data integrity impact in the implementation plan.

## 5. Security, Data Integrity, and Environments

- Enforce authentication, active-account checks, Workspace isolation, role-based authorization, and object-level permissions on the backend. Never rely on frontend restrictions as a security boundary or trust a client-supplied Workspace identity.
- Preserve the documented business rules, request validation, parameterized SQL, protected file delivery, and dependent-record and file cleanup behavior. Consult the applicable PRD, API, and ERD sections when changing these areas.
- Immediately report any discovered vulnerability or data integrity issue, including its severity, impact, and proposed remediation. Obtain approval before fixing it. Stop work if continuing would be unsafe.
- Access credentials and environment variables only when necessary and authorized. Never expose passwords, database credentials, session tokens, or other secrets in messages, logs, documentation, commits, or Pull Requests. Use placeholders in examples. Do not change sensitive configuration without explicit approval.
- Develop and test locally. Do not modify production data, schemas, environment variables, hosting settings, or deployed services directly without explicit approval. Automatic deployments triggered by the approved Git workflow are permitted.
- Do not run destructive operations against production or existing user data during testing.

## 6. Git and GitHub Workflow

Follow the repository's established Git and Pull Request conventions rather than inventing new ones. Inspect the relevant history on every task.

### Before editing

1. Check the working tree, current branch, remote, and actual default branch. Inspect recent commits, previous branch names, and relevant merged Pull Requests to learn the project's conventions, including branches that may already have been deleted.
2. If there are uncommitted changes, unexpected branch state, or conflicts, stop, explain the issue, propose a safe resolution, and wait for approval. Preserve the owner's work.
3. After implementation-plan approval, ensure the local default branch is up to date and create a new working branch from it. Match the naming style of previous branches. Do not edit directly on the default branch.

### Local implementation and commits

4. Make all approved changes on the new branch. Create focused, logically grouped commits as work progresses, following previous commit-message conventions.
5. Review the changes and run the relevant verification. Resolve in-scope problems and ensure the approved changes are committed. Do not commit secrets, unrelated user changes, or generated artifacts that should not be tracked.
6. Report the local changes, commits, and verification results. **Ask for explicit permission to push and wait for approval.** Plan approval alone is not push approval.

### GitHub and merge

7. After push approval, push the working branch to GitHub. Compare it against the actual default branch and review the diff.
8. Review previous Pull Request titles and summaries, then create the Pull Request using the same style, accurately describing the current changes.
9. Merge the Pull Request using the repository's established merge approach after confirming the correct base branch, intended changes, and required checks. Push approval authorizes this agreed Pull Request and merge workflow; no separate routine merge approval is needed.
10. If a conflict, failed required check, unexpected diff, or other blocker appears, stop, explain it, and obtain approval for the proposed resolution before proceeding. Do not bypass repository protections.

### Local cleanup

11. Confirm the Pull Request was successfully merged. Return to the local repository, switch to the actual default branch (`git switch <default-branch>`), and pull its latest changes (`git pull`).
12. Delete the completed local working branch only after confirming its work is safely merged. Prefer `git branch -d <working-branch>`; if safe deletion fails, stop and ask rather than force-delete.
13. Verify the final branch, working-tree status, and synchronization with the remote. Report any unfinished cleanup.

Do not assume the default branch is named `main`; verify it. Never force-push, discard local changes, rewrite shared history, or force-delete branches without explicit approval. If the required Git or GitHub access is unavailable, report the limitation rather than claiming the operation succeeded.

## 7. Testing and Verification

- Review the actual diff against the approved plan and the relevant documentation.
- Compile or build the affected application components. Use the existing project commands; for example, `npx tsc` in `backend/` and `npm run build` in `frontend/` when relevant. Refer to `README.md` and the actual package scripts for setup and execution.
- Manually verify affected API endpoints using Postman or equivalent HTTP requests, and affected frontend behavior in the browser. Include relevant error cases, permissions, business rules, and regression checks.
- Follow the MVP's manual-testing approach. Do not introduce automated tests or testing infrastructure without approval.
- Do not claim verification that was not performed. Distinguish passed checks, failed checks, and checks not run, with reasons and any required owner action.
- Do not treat a successful compilation as proof that runtime behavior, security, or end-to-end workflows are correct.

## 8. Communication and Reporting

- Communicate with the owner in Arabic, including questions, plans, explanations, recommendations, and completion reports.
- Use English for source code, identifiers, code comments, project documentation, UI text, commit messages, and Pull Request titles and summaries. Preserve the project's existing terminology and conventions.
- Keep reports concise and factual. Include the implemented changes, affected files, verification results and limitations, local commits, GitHub/merge status, and any unresolved issues, risks, or required next steps.
- Disclose assumptions and decisions not explicitly approved. Do not present incomplete, unverified, or unmerged work as complete.
