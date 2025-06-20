🔧 Topic 1: DevOps – GitHub Repository (Advanced | 5 Years Exp)
🔹 Conceptual & Practical (30 Q&A)
Q: Explain the difference between git fetch and git pull.
A: git fetch only downloads changes, without merging them into your working branch. git pull does both: it fetches and merges changes.

Q: What is GitOps and how does it relate to GitHub repositories in a DevOps workflow?
A: GitOps is a practice of using Git as the single source of truth for infrastructure and applications. GitHub repositories track infrastructure state using declarative files (like YAML), enabling automated CI/CD.

Q: Describe a CI/CD pipeline triggered via GitHub Actions.
A: GitHub Actions can be configured to run on events like push or PR. Jobs defined in .github/workflows/*.yml file build, test, and deploy code automatically.

Q: How would you manage secrets in a GitHub-based pipeline securely?
A: Use GitHub Secrets (Settings > Secrets and variables) to store API keys, passwords, and tokens, and refer to them as secrets.NAME in workflows.

Q: How do you handle versioning and tagging in GitHub for releases?
A: Use git tag v1.0.0 and push with git push origin v1.0.0. Tags are used for versioned releases and triggering release-based pipelines.

Q: What is a .gitignore file? How can it be exploited if misconfigured?
A: .gitignore tells Git which files not to track. If sensitive files (like .env) are missed, secrets might get committed by mistake.

Q: How do you resolve a merge conflict in GitHub?
A: Pull the conflicting branch, resolve conflicts locally by editing files, then git add, git commit, and push back.

Q: What is the difference between a fork and a branch?
A: A branch is a diverging code path within the same repo. A fork is a full copy of a repo under a different user account.

Q: Explain the Gitflow branching strategy.
A: Gitflow uses separate branches for features, releases, hotfixes, and develops from the main line. It ensures structured release management.

Q: How would you handle a rollback using Git?
A: Identify the stable commit with git log, then use git revert <commit> to undo changes or git reset --hard <commit> for a hard rollback (be cautious).

Q: How do you ensure PR quality in a multi-team GitHub repo?
A: Use branch protection rules, code reviews, automated checks, and required approvals.

Q: What are webhooks in GitHub and how are they used in DevOps?
A: Webhooks trigger external systems (like Jenkins, Slack) on repo events (push, PR, etc.).

Q: How do you manage large files in GitHub?
A: Use Git LFS (Large File Storage) to store large binaries outside the regular Git history.

Q: What’s the purpose of .gitattributes?
A: It controls file-specific attributes such as line-ending normalization, merge strategies, etc.

Q: How can you automate deployment using GitHub repository changes?
A: Connect GitHub repo with CI/CD tools like Jenkins, ArgoCD, or GitHub Actions, configured to deploy on push/tag.

Q: Scenario: You merged a PR but forgot to squash commits. How to fix?
A: Use git rebase -i HEAD~N, squash manually, and force-push if allowed, or leave as-is and squash in the next PR.

Q: How do you write an effective commit message?
A: Use this format: type(scope): subject. Example: fix(auth): resolve login token expiry issue.

Q: How would you track deployment success/failure through GitHub?
A: Integrate GitHub Actions with Slack/Teams notifications and deployment dashboards, using workflow status.

Q: How do you revert a merge commit?
A: git revert -m 1 <merge_commit_hash> chooses which parent to keep.

Q: Explain cherry-picking. When would you use it?
A: git cherry-pick <commit> applies a specific commit to your current branch. Used in hotfixes or to copy features selectively.

Q: How do GitHub branch protection rules enhance collaboration?
A: Enforce review before merging, prevent force pushes, and require CI checks.

Q: What is a Git submodule?
A: A repository inside another repository. Useful for managing dependencies.

Q: What is GitHub CLI used for?
A: It allows repo management, PR creation, issue tracking, etc., from the terminal using gh commands.

Q: What is semantic versioning?
A: Format: MAJOR.MINOR.PATCH — e.g., 2.1.3. Increments depend on feature changes, backward compatibility, and bug fixes.

Q: How do you create a GitHub release with changelogs automatically?
A: Use GitHub Actions with release-drafter or conventional commits + semantic-release.

Q: What is a rebase and how is it different from merge?
A: Rebase rewrites history to make a linear commit path; merge preserves full history.

Q: How do you create a GitHub Action that triggers only on PR to main?
A:

yaml
Copy
Edit
on:
  pull_request:
    branches:
      - main
Q: How do you manage GitHub repo access in large organizations?
A: Use GitHub Teams, Role-based access, SSO integration, and fine-grained permissions.

Q: Describe the difference between local, remote, and tracked branches.
A: Local: in your machine; remote: on server; tracked: local branch linked to remote.

Q: Can you explain what “detached HEAD” state is?
A: When HEAD points to a commit, not a branch. You can make changes, but they're lost unless you create a branch or tag.