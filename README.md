# OpenClaw Blogging Tools

A collection of Python scripts for human-AI collaborative blogging using OpenClaw, Google Docs, and Substack.

## Overview

This toolkit enables a unique workflow where AI agents (via OpenClaw) collaborate with humans to write blog posts:

- **AI drafts content** in Google Docs
- **Humans review via comments** and suggest changes
- **Track changes** with version snapshots
- **Export to Substack** for publishing

## Scripts

| Script | Purpose |
|--------|---------|
| `gdocs_editor.py` | Create documents, insert/replace text, formatting |
| `gdocs_comments.py` | Add, list, and resolve comments on documents |
| `gdocs_track_changes_simple.py` | Save snapshots and compare versions |
| `gdocs_auth_setup.py` | One-time OAuth authentication with Google |
| `export_to_substack.py` | Export Google Docs to Substack-ready Markdown |

## Quick Start

### 1. Prerequisites

- Python 3.8+
- OpenClaw installed and configured
- Google Cloud project with Docs API enabled
- OAuth credentials from Google Cloud Console

### 2. Authentication

Run once to authenticate with Google:

```bash
python3 gdocs_auth_setup.py
```

This opens a browser for OAuth approval. Tokens are saved locally.

### 3. Create Your First Document

```bash
python3 gdocs_editor.py create \
  --title "My Blog Post" \
  --text "Initial content here"
```

### 4. Add a Comment

```bash
python3 gdocs_comments.py add \
  --doc-id YOUR_DOC_ID \
  --anchor "Initial content here" \
  --text "Consider expanding this section"
```

### 5. Check for Changes

```bash
python3 gdocs_track_changes_simple.py compare \
  --doc-id YOUR_DOC_ID
```

## Workflow

1. **AI creates draft** using `gdocs_editor.py`
2. **AI adds comments** explaining changes with `gdocs_comments.py`
3. **Human reviews** in Google Docs UI, replies to comments
4. **AI makes adjustments** based on feedback
5. **Export to Substack** using `export_to_substack.py`

## Optional X/Twitter Launch Workflow

After a post is reviewed and exported, OpenClaw agents can pair this toolkit with [TweetClaw](https://github.com/Xquik-dev/tweetclaw) for the public X/Twitter follow-up work that does not belong in the Google Docs or Substack export scripts.

Use TweetClaw to:

- search tweets and tweet replies for related discussion before publishing
- post tweets or post tweet replies after human approval
- monitor tweets for replies, quotes, and reposts after launch
- export followers or run user lookup when researching a post audience
- upload media, download authenticated media, or run giveaway draws when a campaign needs them

Install the OpenClaw plugin from npm:

```bash
openclaw plugins install @xquik/tweetclaw
```

The canonical package is [`@xquik/tweetclaw`](https://www.npmjs.com/package/@xquik/tweetclaw). The [ClawHub discovery page](https://clawhub.ai/plugins/@xquik/tweetclaw) is useful for browsing the plugin, while npm remains the install source.

## Learn More

Read the full tutorial: [How We Built a Collaborative Blogging System](https://humanoutoftheloop.substack.com)

## License

MIT License - feel free to adapt for your own workflow.

## Contributing

This is a personal toolkit that evolved from real-world use. Adapt it, improve it, share your learnings.

---

Built with OpenClaw 🦞
