---
name: update-github-info
description: Propose concise, source-backed updates to the GitHub Info page.
intent: Keep the GitHub Info page useful and current with practical, source-backed GitHub updates.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
  pull-requests: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - copilot
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit: true
  web-fetch: {}
  github:
    mode: gh-proxy
    toolsets:
      - repos
      - pull_requests
safe-outputs:
  create-pull-request:
    title-prefix: "[github-info] "
    reviewers:
      - mona
    draft: false
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and `site/content/github-info.md`. Use the `web-fetch`
tool to read all of these sources:

- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Select only recent developments that are concrete, relevant to the page's
developer audience, and supported by the fetched sources. Keep any
update short and practical, preserve the page's existing structure and themes,
and cite each addition with a direct source link. Do not add unsupported claims
or rewrite unrelated content.

Before editing, check for an existing open pull request that already updates
`site/content/github-info.md`; if one exists, do not create a duplicate. Edit
only `site/content/github-info.md`, then review the diff to confirm it contains
only worthwhile, source-backed changes.

When there is a meaningful update and no duplicate pull request, use the
configured `create-pull-request` safe output to open a non-draft pull request
requesting review from Mona. Never write directly to the default branch. If
there is no useful update or a duplicate pull request exists, use `noop` with a
brief reason. If a required source or file cannot be read, do not guess; use
`report_incomplete` to explain what could not be verified.
