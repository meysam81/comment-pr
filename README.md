<h1 align="center">comment-pr</h1>

<p align="center">
  <strong>A GitHub Action that keeps one comment per title on a pull request: each run deletes its earlier comment and posts a fresh one, so the thread never fills with duplicates and reviewers are notified again.</strong>
</p>

<p align="center">
  <a href="https://github.com/meysam81/comment-pr/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/meysam81/comment-pr/ci.yml?branch=main&label=CI&logo=githubactions&logoColor=white&style=flat-square"></a>
  <a href="https://github.com/meysam81/comment-pr/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/meysam81/comment-pr?label=release&logo=github&style=flat-square"></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/github/license/meysam81/comment-pr?style=flat-square"></a>
  <a href="https://developer.mend.io/github/meysam81/comment-pr"><img alt="Renovate" src="https://img.shields.io/badge/renovate-enabled-1f8b4c?logo=renovatebot&logoColor=white&style=flat-square"></a>
  <br>
  <a href="https://github.com/marketplace/actions/github-comment-pr"><img alt="GitHub Marketplace" src="https://img.shields.io/badge/marketplace-github--comment--pr-2088FF?logo=github&logoColor=white&style=flat-square"></a>
  <a href="action.yml"><img alt="Composite action" src="https://img.shields.io/badge/action-composite-2088FF?logo=githubactions&logoColor=white&style=flat-square"></a>
</p>

A workflow that reports on every push (a cost estimate, a coverage summary, a preview link) either
adds a new comment each time or has to find and update its old one. This action does the finding
for you. You give it a `title`; it looks for its own earlier comment that starts with that title,
deletes it and posts the new text. The pull request keeps a single comment per title, and every run
posts a new one, so subscribers get a new notification each time.

## Quick start

Add this job to a workflow that runs on pull requests:

```yaml
name: report

on:
  pull_request:

jobs:
  comment:
    runs-on: ubuntu-latest
    permissions:
      pull-requests: write
    steps:
      - uses: meysam81/comment-pr@v<version>
        with:
          title: "## Build report"
          content: |
            Everything passed.
          token: ${{ secrets.GITHUB_TOKEN }}
```

The job needs `pull-requests: write` so the token can create and delete comments. `title`,
`content` and `token` are all required. Replace `v<version>` with a
[release](https://github.com/meysam81/comment-pr/releases) tag, or with a full commit SHA and the
version in a trailing comment, which Renovate and Dependabot keep current. A tag can be moved; a
SHA cannot.

To remove the comment later (when the pull request closes, for example), run the action again with
the same `title` and `state: absent`. `content` is marked required in `action.yml`, so pass any text.

## Inputs

| Input     | Default   | Meaning                                                                                       |
| --------- | --------- | --------------------------------------------------------------------------------------------- |
| `title`   | required  | First line of the comment, and the key the action uses to find its earlier comment. Markdown. |
| `content` | required  | The rest of the comment. Markdown.                                                            |
| `token`   | required  | A GitHub token that can write pull request comments. Use `${{ secrets.GITHUB_TOKEN }}`.       |
| `state`   | `present` | `present` posts the comment. `absent` deletes it. Any other value does nothing.               |

## What the action does

The comment it posts is the title, two lines it adds, then your content:

```text
<title>
Last updated: <UTC time, to the second>
Last commit: <head commit SHA of the pull request>
<content>
```

On each run with `state: present` it lists the pull request's comments, takes the first one written
by `github-actions[bot]` whose text starts with `title`, deletes it, and creates the new comment. It
does not edit in place: the old comment is removed and a new one is posted at the bottom of the
thread, which is what triggers the new notification. With `state: absent` it only does the deleting.

Limits that follow from that:

- It recognises its own comment by author and prefix, not by a hidden marker. Use the workflow's
  default `GITHUB_TOKEN`, whose comments come from `github-actions[bot]`. With a personal access
  token or a GitHub App token the author differs, the earlier comment is never found, and comments
  pile up.
- Two comments from `github-actions[bot]` whose text starts with the same words are one comment to
  it. A title that is the beginning of another title matches that other comment too.
- It reads only the first page of comments (30 on GitHub's default). On a long thread, an earlier
  comment further down is missed and a duplicate is added.
- On a pull request from a fork, `GITHUB_TOKEN` is read-only. Listing comments works, creating or
  deleting one fails with a 403, and the step fails. Skip it for forks:

  ```yaml
  - if: github.event.pull_request.head.repo.full_name == github.repository
    uses: meysam81/comment-pr@v<version>
  ```

Pick this action when you want a fresh comment, and a fresh notification, on every run. If you want
one comment edited quietly in place, this is not the action for that.

To post a preview deployment link specifically, see [preview-bot](https://github.com/meysam81/preview-bot).

## Security

Please report vulnerabilities privately, as [SECURITY.md](SECURITY.md) describes.

## License

[Apache-2.0](LICENSE).

---

If comment-pr kept your pull requests tidy, a [star](https://github.com/meysam81/comment-pr) helps
other people find it.
