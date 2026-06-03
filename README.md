# kiro-review

A CLI tool that simplifies code reviews and AI-assisted prompts by automatically gathering git commits or GitLab merge request context and feeding it to Kiro.

## Prerequisites

- `fzf` — interactive fuzzy selector
- `glab` — GitLab CLI (authenticated)
- `kiro-cli` — Kiro AI assistant
- `git`

Install missing dependencies:

```bash
brew install fzf glab
glab auth login
```

## Installation

```bash
ln -s kiro-review /usr/local/bin/kiro-review
```

## Usage

Run from any git repository:

```bash
kiro-review
```

## Flow

1. **Source selection** — choose one:
   - **Select commits** — shows last 50 commits, multi-select with TAB
   - **Select GitLab MR** — lists your open MRs, auto-fetches title, description, and diff

2. **Action selection** — choose one:
   - **Review** — sends changes to Kiro with a code review prompt
   - **Prompt** — type a custom question about the selected changes

3. **Kiro session starts** with full context (diffs, commit messages, MR metadata) and `--trust-all-tools` enabled.
