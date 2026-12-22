# Publishing docs from GitHub

Teams that keep their code in GitHub but plan in Azure Boards often want their documentation in the GitHub repository *and* readable next to the backlog, by people who have no GitHub account. Azure DevOps cannot publish a GitHub repository as a wiki, but a GitHub Actions workflow can keep a **project wiki** in step with a `docs/` folder, in both directions:

- Changes pushed to `docs/` appear in the wiki within a minute.
- Changes made in the wiki (in the built-in wiki or in PowerWiki) come back to GitHub as a **pull request** for the docs owners to review.

Nothing PowerWiki-specific is involved: the wiki stays an ordinary Azure DevOps project wiki, so it works with or without PowerWiki installed. People who only read or edit in the wiki do not need a GitHub seat. This recipe came out of [#113](https://github.com/pete-mc/PowerWiki/issues/113) and was tested end to end, including conflicts; see [Test results](#test-results).

## How it fits together

```mermaid
flowchart LR
    subgraph GitHub
        Main["main branch<br/>docs/ folder"]
        PR["wiki-edits<br/>pull request"]
        Action["wiki-sync workflow<br/>push + every 15 min"]
    end
    subgraph AzureDevOps["Azure DevOps project"]
        WikiRepo["Project wiki repo<br/>wikiMaster branch"]
        Readers["Wiki and PowerWiki<br/>readers and editors"]
    end
    Main -- "on push" --> Action
    Action -- "fast-forward push" --> WikiRepo
    WikiRepo --> Readers
    Readers -- "page edits" --> WikiRepo
    WikiRepo -- "fetched on schedule" --> Action
    Action -- "opens or updates" --> PR
    PR -- "reviewed, merge commit" --> Main
```

The wiki branch is always a `git subtree split` of `docs/`, so the two sides share one Git history. That lets the workflow **merge** in both directions instead of copying files over each other: nothing on either side is ever overwritten.

| Rule | Why |
| --- | --- |
| GitHub is the source of truth; wiki edits arrive as pull requests | The docs owners keep review and branch protection |
| The wiki only takes **fast-forward** pushes | A wiki edit can never be overwritten by a GitHub push |
| Merge `wiki-edits` PRs with a **merge commit**, never squash | A squash breaks the shared history and the wiki stops updating |
| A conflict turns the run red; resolve it on `wiki-edits` | The same lines changed on both sides between runs |

## Setup

You need to be a project administrator in Azure DevOps and an administrator of the GitHub repository for the one-off steps.

1. **A sync account and token.** The wiki credits *whoever pushed* as the author of a synced change, so use a dedicated account with an obvious name (for example *GitHub docs sync*) rather than a person's account. Make it a **Contributor** on the project and create a personal access token for it with scope **Code (Read & write)**. Note the expiry date: when it lapses, runs go red until it is renewed.
2. **Store the token in GitHub** as an Actions secret named `ADO_WIKI_PAT` (**Settings → Secrets and variables → Actions**).
3. **Let Actions open pull requests.** In **Settings → Actions → General → Workflow permissions**, choose **Read and write permissions** and tick **Allow GitHub Actions to create and approve pull requests**. New repositories have this off.
4. **Seed the wiki once.** This replaces the wiki's history with a split of `docs/`, so start from a wiki whose content already matches `docs/`, or a new empty one. Force-pushing needs the **Force push** permission on the wiki repository, which a project administrator has and a Contributor does not.

   ```bash
   git clone https://github.com/OWNER/REPO && cd REPO

   # Record the split in main once. Without --rejoin, the first wiki-to-GitHub
   # merge fails with "refusing to merge unrelated histories".
   git subtree split --prefix=docs --rejoin main
   git push origin main        # or open a PR and merge it with a merge commit

   split=$(git subtree split --prefix=docs main)
   git push --force https://dev.azure.com/ORG/PROJECT/_git/PROJECT.wiki "$split:refs/heads/wikiMaster"
   ```

   A project wiki's branch is normally `wikiMaster`; check yours.
5. **Add the workflow** below as `.github/workflows/wiki-sync.yml` and set `WIKI_URL`. If your docs are not in `docs/`, change every `--prefix=docs` and the `paths` filter.

### The workflow

```yaml
name: Two-way sync between docs/ and the Azure DevOps wiki
on:
  push:
    branches: [main]
    paths: ['docs/**']
  schedule:
    - cron: '*/15 * * * *'
  workflow_dispatch:

permissions:
  contents: write
  pull-requests: write

concurrency: wiki-sync

jobs:
  sync:
    runs-on: ubuntu-latest
    env:
      WIKI_URL: https://dev.azure.com/ORG/PROJECT/_git/PROJECT.wiki
      GH_TOKEN: ${{ github.token }}
    steps:
      - uses: actions/checkout@v5
        with:
          fetch-depth: 0

      - name: Fetch the wiki
        env:
          ADO_WIKI_PAT: ${{ secrets.ADO_WIKI_PAT }}   # Azure DevOps PAT, Code (read & write)
        run: |
          git config --global http.https://dev.azure.com/.extraHeader \
            "Authorization: Basic $(printf ':%s' "$ADO_WIKI_PAT" | base64 -w0)"
          git config --global user.name "wiki-sync"
          git config --global user.email "wiki-sync@users.noreply.github.com"
          git fetch "$WIKI_URL" wikiMaster:refs/remotes/wiki/wikiMaster

      - name: Wiki edits -> pull request
        run: |
          split=$(git subtree split --prefix=docs origin/main)
          if git merge-base --is-ancestor wiki/wikiMaster "$split"; then
            echo "No wiki edits waiting."; exit 0
          fi
          if git merge-base --is-ancestor wiki/wikiMaster origin/wiki-edits 2>/dev/null; then
            echo "These wiki edits are already in the wiki-edits PR."; exit 0
          fi
          git switch -C wiki-edits origin/main
          git subtree merge --prefix=docs wiki/wikiMaster -m "Merge edits from the Azure DevOps wiki"
          git push --force origin wiki-edits
          if [ "$(gh pr list --head wiki-edits --state open --json number --jq length)" = 0 ]; then
            gh pr create --head wiki-edits --base main \
              --title "Edits from the Azure DevOps wiki" \
              --body "Merge with a merge commit, not squash, so the sync can fast-forward the wiki afterwards."
          fi

      - name: GitHub -> wiki (fast-forward only)
        run: |
          split=$(git subtree split --prefix=docs origin/main)
          if git merge-base --is-ancestor wiki/wikiMaster "$split"; then
            git push "$WIKI_URL" "$split:refs/heads/wikiMaster"
          else
            echo "The wiki has edits not merged yet; waiting for the wiki-edits PR."
          fi
```

| Step | Does | Exits early when |
| --- | --- | --- |
| Fetch the wiki | Authenticates with the token (in a header, never the URL) and fetches `wikiMaster` | — |
| Wiki edits → pull request | Merges new wiki commits into `docs/` on `wiki-edits` and opens a PR if none is open | The wiki has nothing new, or the open PR already has it |
| GitHub → wiki | Pushes the split of `docs/` to the wiki | Wiki edits are still waiting in a PR; it never force-pushes |

## Day to day

### Editing in GitHub

```mermaid
sequenceDiagram
    participant Author as Docs author
    participant GH as GitHub main
    participant WF as wiki-sync workflow
    participant Wiki as Wiki repo
    Author->>GH: push a change to docs/
    GH->>WF: start (push trigger)
    WF->>Wiki: fetch wikiMaster
    alt the wiki has no edits waiting
        WF->>Wiki: fast-forward push
    else wiki edits are waiting in a PR
        WF-->>WF: skip until the PR is merged
    end
```

### Editing in the wiki

```mermaid
sequenceDiagram
    participant Editor as Wiki editor
    participant Wiki as Wiki repo
    participant WF as wiki-sync workflow
    participant Owner as Docs owner
    participant GH as GitHub main
    Editor->>Wiki: edit or create pages
    WF->>Wiki: fetch on schedule
    WF->>GH: open "Edits from the Azure DevOps wiki" PR
    Owner->>GH: review, merge with a merge commit
    GH->>WF: push to main starts a run
    WF->>Wiki: fast-forward (both sides agree again)
```

- Each wiki edit is a commit authored by the Azure DevOps user who made it, and the merge keeps it, so GitHub shows the real editor on each commit. GitHub links a commit to a GitHub user when its e-mail address belongs to that user.
- New wiki edits made while the PR is open are added to the same PR on the next run. GitHub changes made meanwhile wait and reach the wiki when the PR is merged.
- Merge with **Create a merge commit**. A squash or rebase merge breaks the shared history and the wiki stops fast-forwarding until it is re-seeded.

### Conflicts

A conflict happens only when **the same lines of the same page** change on both sides between two runs. The run fails, nothing is pushed anywhere, and the wiki keeps its version until someone resolves it:

```bash
git fetch origin
git fetch https://dev.azure.com/ORG/PROJECT/_git/PROJECT.wiki wikiMaster:refs/remotes/wiki/wikiMaster
git switch -C wiki-edits origin/main
git subtree merge --prefix=docs wiki/wikiMaster -m "Merge edits from the Azure DevOps wiki"
# fix the conflict markers, then:
git add docs/
git commit --no-edit
git push --force origin wiki-edits
gh pr create --head wiki-edits --base main --title "Edits from the Azure DevOps wiki (conflict resolved)"
```

Merge that PR with a merge commit; until then, runs leave it alone. If the wiki is edited again before it is merged, the next run redoes the merge and you may have to resolve again. Agreeing where each page is normally edited, and merging wiki PRs promptly, keeps conflicts rare.

## Things to know

- **Page names and order** follow the wiki's rules: a `-` in a file name shows as a space, a page with children is a `.md` file plus a folder of the same name, and an optional `.order` file sets the order. A page **created in the wiki** with a hyphen in its title is stored encoded (*Support-contacts* becomes `Support%2Dcontacts.md`); it round-trips correctly but looks odd in GitHub, so create such pages in GitHub.
- **No CI on wiki PRs.** GitHub does not run other workflows on pull requests opened with the built-in `github.token`. If branch protection requires CI, open the PR with a GitHub App token or a fine-grained PAT instead.
- **Comments, follows and work item links** are Azure DevOps service data, not files, so they stay in the wiki and do not sync.
- **Turning Azure Repos off** for the project (common after moving code to GitHub) does not affect any of this: the wiki, PowerWiki and the wiki repository's `git push` all keep working. Turning Repos off only hides it, though; to stop new repositories being created through the API, also deny **Create repository** under **Project settings → Repositories → Security**, and check your wiki editors keep **Contribute** on the wiki repository.

## Test results

Tested on 22 December 2026 with a private GitHub repository and a throwaway Azure DevOps project.

| # | Scenario | Result |
| --- | --- | --- |
| 1 | Push a change to `docs/` | ✅ Wiki fast-forwarded in the same run |
| 2 | Edit one wiki page and create another | ✅ PR opened; commits kept their real author |
| 3 | Push to GitHub while the wiki PR is open | ✅ Wiki left alone; change arrived with the merge |
| 4 | Merge the PR with a merge commit | ✅ Wiki fast-forwarded to match `main` |
| 5 | Same line changed in the wiki and in GitHub | ✅ Run failed with a merge conflict; nothing pushed |
| 6 | Run again while the hand-resolved PR is open | ✅ PR left alone |
| 7 | Merge the resolved PR | ✅ Wiki fast-forwarded to the resolved text |
| 8 | New wiki edit after earlier PRs were merged | ✅ A new PR opened |
| 9 | Squash-merge instead of a merge commit | ❌ Breaks the fast-forward, as expected |
| 10 | Project wiki with Azure Repos turned off | ✅ Wiki, PowerWiki and `git push` all work |
