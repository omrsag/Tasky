# Tasky — Agent Instructions

These instructions apply to the entire repository. Tasky is a full-stack project and task management application built as a software engineering portfolio project, with an emphasis on backend engineering. Its initial MVP is complete; future development follows the approved product evolution and release policies in Sections 9 and 10. Omar Saghir is the project owner and decision-maker.

## 1. Documentation and Repository Context

Use the existing code and the following documents as references. Read only the documents relevant to the current task.

| Path (relative to repository root) | Purpose |
| --- | --- |
| `README.md` | Project overview, repository structure, local setup, and deployment |
| `docs/PRD.md` | Product requirements, original MVP scope, approved release requirements, business rules, roles, permissions, and acceptance criteria |
| `docs/TECH_STACK.md` | Approved technologies, dependencies, and technical choices |
| `docs/ARCHITECTURE.md` | System architecture, code organization, and component responsibilities |
| `docs/API.md` | REST API contracts, endpoints, response conventions, and authorization |
| `docs/ERD.md` | Database schema, relationships, constraints, and integrity rules |
| `docs/ERD.png` | Visual representation of the database design |
| `docs/PLAN.md` | Development milestones, release plans, implementation checklists, and verification criteria |
| `database/schema.sql` | Database initialization schema |

Application code is organized under `backend/` and `frontend/`. Keep this file focused on agent behavior rather than duplicating the technical documentation.

If the implementation conflicts with the documentation, or relevant documents conflict with each other, explain the discrepancy and ask the owner which behavior is intended before making changes. Do not silently choose a source of truth or reconcile the conflict.

## 2. Approval and Task Workflow

### Before implementation

- Understand the request and inspect the relevant code, documentation, and Git history. Read-only investigation may be performed before approval.
- Clarify material ambiguities with the owner. Present relevant alternatives, their advantages and disadvantages, and a reasoned recommendation. Do not make unapproved product or engineering decisions.
- Present a concise implementation plan covering the objective, proposed approach, affected files (including documentation), impact on existing behavior, required verification, proposed commit breakdown, and release classification and proposed version (or no release), as described in Section 10.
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
- After push approval, complete the GitHub and local cleanup workflow in Section 6 and, if approved in the plan, the release workflow in Section 10.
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
- Preserve the approved scope, architecture, technology stack, API contracts, and database conventions. The original MVP is the historical baseline, not a permanent restriction on approved future development. Consult the relevant documentation before changing any of these areas; follow Section 9 for product evolution.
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
6. Report the local changes, commits, verification results, and approved release version or no-release decision. **Ask for explicit permission to push and wait for approval.** Plan approval alone is not push approval.

### GitHub and merge

7. After push approval, push the working branch to GitHub. Compare it against the actual default branch and review the diff.
8. Review previous Pull Request titles and summaries, then create the Pull Request using the same style, accurately describing the current changes.
9. Merge the Pull Request using the repository's established merge approach after confirming the correct base branch, intended changes, and required checks. Push approval authorizes this agreed Pull Request and merge workflow; no separate routine merge approval is needed.
10. If a conflict, failed required check, unexpected diff, or other blocker appears, stop, explain it, and obtain approval for the proposed resolution before proceeding. Do not bypass repository protections.

### Local cleanup

11. Confirm the Pull Request was successfully merged. Return to the local repository, switch to the actual default branch (`git switch <default-branch>`), and pull its latest changes (`git pull`).
12. Delete the completed local working branch only after confirming its work is safely merged. Prefer `git branch -d <working-branch>`; if safe deletion fails, stop and ask rather than force-delete.
13. Verify the final branch, working-tree status, and synchronization with the remote. Report any unfinished cleanup.

### Release after merge

14. If a release is included in the approved plan, complete the verification, tagging, and GitHub Release publication in Section 10 after the merge and local synchronization. The explicit push approval also authorizes this approved release workflow; no separate routine release approval is required. If there is no approved release, do not create one.

Do not assume the default branch is named `main`; verify it. Never force-push, discard local changes, rewrite shared history, or force-delete branches without explicit approval. If the required Git or GitHub access is unavailable, report the limitation rather than claiming the operation succeeded.

## 7. Testing and Verification

- Review the actual diff against the approved plan and the relevant documentation.
- Compile or build the affected application components. Use the existing project commands; for example, `npx tsc` in `backend/` and `npm run build` in `frontend/` when relevant. Refer to `README.md` and the actual package scripts for setup and execution.
- Manually verify affected API endpoints using Postman or equivalent HTTP requests, and affected frontend behavior in the browser. Include relevant error cases, permissions, business rules, and regression checks.
- Follow the existing manual-testing approach unless a different approach has been explicitly approved for a future release. Do not introduce automated tests or testing infrastructure without approval.
- Do not claim verification that was not performed. Distinguish passed checks, failed checks, and checks not run, with reasons and any required owner action.
- Do not treat a successful compilation as proof that runtime behavior, security, or end-to-end workflows are correct.

## 8. Communication and Reporting

- Communicate with the owner in Arabic, including questions, plans, explanations, recommendations, and completion reports.
- Use English for source code, identifiers, code comments, project documentation, UI text, commit messages, Pull Request titles and summaries, and GitHub Release titles and notes. Preserve the project's existing terminology and conventions.
- Keep reports concise and factual. Include the implemented changes, affected files, verification results and limitations, local commits, GitHub/merge status, release version, tag and publication status (or why no release was created), and any unresolved issues, risks, or required next steps.
- Disclose assumptions and decisions not explicitly approved. Do not present incomplete, unverified, or unmerged work as complete.


## 9. Product Evolution and Documentation

- Preserve the completed MVP (`v1.0.0`) as a historical baseline. Do not erase completed milestones, original acceptance criteria, or historical scope decisions to accommodate future work.
- Obtain owner approval for new features, changed requirements, and changes to previously deferred capabilities. MVP exclusions may be revisited through explicitly approved future releases; do not implement them merely because they are listed as deferred.
- Maintain living documentation within the existing repository structure. Update only the documents affected by the approved work. Keep current requirements and implementation descriptions accurate, and clearly distinguish the original MVP from subsequent changes.
- Record approved feature requirements, changed business rules, and relevant acceptance criteria in `docs/PRD.md`. Organize future development milestones and verification checklists by release in `docs/PLAN.md`, preserving the completed MVP milestones. Mark work complete only after verification.
- Update `docs/TECH_STACK.md`, `docs/ARCHITECTURE.md`, and `docs/API.md` only when their respective technologies, architecture, or API contracts are affected. Update `docs/ERD.md`, `docs/ERD.png`, and `database/schema.sql` when their database definitions or diagrams are affected. Update `README.md` when major features, setup, deployment, or other documented behavior changes. Update `AGENTS.md` only for approved changes to enduring agent instructions or project-wide working rules.
- For approved schema changes, preserve existing user data and propose a compatible SQL migration or an explicitly approved migration strategy. Keep the initialization schema aligned with the resulting database structure. Include migration, data integrity, verification, and recovery considerations in the plan. Never recreate or modify the production database without explicit authorization, as required by Section 5.
- Do not create separate requirement documents for every feature or introduce unnecessary documentation structures. Use the existing documents unless the owner approves a different organization.

## 10. Versioning and Release Management

### Release classification

Use Semantic Versioning (`MAJOR.MINOR.PATCH`) for published product releases, with Git tags in the established `vMAJOR.MINOR.PATCH` format. The initial MVP was published as `v1.0.0`; always determine the current version from the actual repository history rather than assuming this remains the latest release.

| Change type | Version increment | Example from `v1.0.0` |
| --- | --- | --- |
| PATCH | Backward-compatible bug fixes, security fixes, or corrections | `v1.0.1` |
| MINOR | Backward-compatible new product features or functionality | `v1.1.0` |
| MAJOR | Breaking changes to existing public behavior, API contracts, or compatibility | `v2.0.0` |
| No release | Documentation-only, agent-instruction-only, or other non-product changes that do not warrant a release | No increment |

Reset PATCH to zero on a MINOR increment and reset MINOR and PATCH to zero on a MAJOR increment. When a release contains multiple types of changes, use the highest applicable increment. Do not create a release for documentation-only changes (including changes to this file) unless the owner explicitly requests one. A commit or merged Pull Request does not by itself require a release.

### Before implementation

- Review the latest published GitHub Release, existing version tags, and relevant unreleased changes since the last release. Check for conflicting or existing proposed tags; do not assume a version is available.
- Include the proposed classification, next version (or no release), rationale, and relevant compatibility or migration impact in the implementation plan. If the classification or scope is unclear, explain the alternatives and ask the owner before proceeding.
- Obtain approval for the proposed release as part of the implementation plan. Reconfirm approval if the version, release scope, or release classification changes materially, including if intervening releases or unrelated unreleased changes alter the approved outcome.

### After merge and verification

1. Follow Section 6: push only after explicit owner approval, create and merge the approved Pull Request, synchronize the local default branch, and safely clean up the working branch.
2. Confirm that the intended changes are merged, the approved release scope matches the changes since the preceding release, required checks pass, and the relevant application behavior has been verified. Check relevant deployment status and safe production smoke checks where applicable; do not claim checks that were not performed. Stop and report any release-blocking issue, unexpected scope, or missing prerequisite rather than publishing prematurely.
3. Recheck the current tags and releases immediately before publishing. Identify the exact verified commit on the actual default branch that contains the approved release changes. Do not tag an unmerged working branch or an unrelated commit.
4. Create the approved version's Git tag on that commit and publish a new GitHub Release using that tag. Use the repository's established tagging and release conventions; verify the tag points to the intended commit. Never overwrite, move, reuse, or delete a published release tag or replace an earlier release to publish new work.
5. Review representative previous GitHub Releases and follow their title and notes style. Write concise, accurate English release notes describing the changes since the preceding release, including relevant new features, fixes, technical changes, breaking changes or migration instructions, verification results, and known limitations. Include only applicable sections; do not repeat the entire MVP description or invent results.
6. Verify the published release's version, title, tag target, and URL. Report these details in the completion report, or explain why publication could not be completed.

**Approval rule:** If the release type, version, and scope were approved in the implementation plan, explicit push approval also authorizes the corresponding tag creation, tag push, and GitHub Release publication after successful merge and verification. No separate routine release approval is needed. Obtain new approval for any material deviation or unapproved release action. Never bypass repository protections or publish despite unresolved release blockers. If GitHub access, permissions, tag verification, or release tooling is unavailable, report the exact limitation and any remaining steps without claiming publication succeeded.
