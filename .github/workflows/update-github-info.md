---
name: update-github-info
description: Refresh GitHub Info with concise, sourced updates from the official GitHub Blog and Changelog.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
  copilot-requests: write
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - defaults
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit: true
  web-fetch:
safe-outputs:
  create-pull-request:
    max: 1
    draft: false
    title-prefix: "[github-info] "
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and `site/content/github-info.md` before making changes. Follow Mona's editorial guidance: keep updates short and practical, help developers learn GitHub faster, and cite the official source for every change based on the Blog or Changelog.

Use the web-fetch tool to read both sources:

- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Use relevant recent items from these sources to make a focused update to `site/content/github-info.md`. Verify claims against the fetched pages, keep useful existing guidance, and do not invent details or edit any other file. If fetching fails or there is no worthwhile update, leave the file unchanged and do not open an empty pull request.

When there is a meaningful change, open one pull request using the configured `create-pull-request` safe output. Do not push directly or merge. Make the title and description clear that this is a proposal for Mona to review, and include links to the source items. Request Mona as a reviewer only if her exact GitHub username is already established in repository guidance; otherwise do not guess it.