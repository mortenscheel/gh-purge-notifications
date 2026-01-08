# gh-purge-notifications

A GitHub CLI extension to mark notifications as done in bulk.

## Installation

```bash
gh extension install mortenscheel/gh-purge-notifications
```

## Usage

```bash
gh purge-notifications [options]
```

### Options

- `--repo=OWNER/REPO` - Only process notifications from a specific repository
- `--dry-run` - Show what would be deleted without actually deleting
- `-h, --help` - Show help message

### Examples

Mark all notifications as done:
```bash
gh purge-notifications
```

Mark notifications from a specific repository as done:
```bash
gh purge-notifications --repo=owner/repo
```

Preview what would be deleted without making changes:
```bash
gh purge-notifications --dry-run
```

Preview for a specific repository:
```bash
gh purge-notifications --dry-run --repo=owner/repo
```

## Features

- **Bulk processing**: Mark all your GitHub notifications as done at once
- **Repository filtering**: Optionally filter to only process notifications from a specific repository
- **Confirmation prompt**: Shows exactly what will be deleted and asks for confirmation before proceeding
- **Dry run mode**: Preview what would be deleted without making any changes
- **Clear output**: Displays repository names and notification titles for easy review

## Requirements

- [GitHub CLI](https://cli.github.com/) (`gh`)
- [jq](https://stedolan.github.io/jq/) - JSON processor

## How it works

The extension:
1. Fetches all active notifications using the GitHub API
2. Filters by repository if specified
3. Displays a list of notifications that will be marked as done
4. Asks for confirmation (unless in dry-run mode)
5. Marks each notification as done via the GitHub API

## License

MIT
