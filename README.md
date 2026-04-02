````markdown
# list_pr

Simple TypeScript tool to list PRs in a Git repository.

## Description

- Runs in a local Git repo
- Reads pull request data via API (GitHub/GitLab) and prints list
- Lightweight, no UI

## Requirements

- Node.js 18+
- npm/yarn
- TypeScript
- Git repo with PR-enabled remote
- API token:
  - GitHub: `GITHUB_TOKEN`
  - GitLab: `GITLAB_TOKEN`

## Install

```bash
git clone https://github.com/your-org/list_pr.git
cd list_pr
npm install
```

## Build

```bash
npm run build
```

## Run

```bash
npm start
```

Or with ts-node (dev):

```bash
npx ts-node src/index.ts
```

## Usage

1. Set token:
   - Windows: `setx GITHUB_TOKEN "..."` then restart shell
   - Linux/macOS: `export GITHUB_TOKEN="..."`
2. Run command in repo root
3. Output example:
   - `#123 fix: bug in parser (open) by username`

## Contributing

- Fork
- Branch
- PR

## License

MIT
````