# compute-repo-hash

A GitHub Action that checks for changes across multiple repositories and computes a SHA256 hash of their current state. This is useful for dependency tracking, build caching, or monitoring changes across repository ecosystems.

## Features

- ✅ Check multiple repositories in a single action
- ✅ Support for custom branches per repository
- ✅ Deterministic SHA256 hash computation
- ✅ Flexible input parsing (comma or newline-separated)
- ✅ Uses GitHub API with token authentication
- ✅ Optional cache-backed detection of previously seen repository states

## Usage

### Basic Example

```yaml
name: Check Repository State
on: [push, pull_request]

jobs:
  check-state:
    runs-on: ubuntu-latest
    steps:
      - name: Compute repository hash
        id: repo-hash
        uses: jinrudals/compute-repo-hash@v1.0.3
        with:
          repos: owner/repo1,owner/repo2
          github-token: ${{ secrets.GITHUB_TOKEN }}

      - name: Use the hash
        run: echo "State hash is ${{ steps.repo-hash.outputs.state-hash }}"
```

### Advanced Example with Custom Branches

```yaml
- name: Compute repository hash with custom branches
  id: repo-hash
  uses: jinrudals/compute-repo-hash@v1.0.3
  with:
    repos: |
      owner/repo1::main
      owner/repo2::develop
      owner/repo3
    github-token: ${{ secrets.GITHUB_TOKEN }}
    default_branch: main
```

### Using with Build Cache

```yaml
name: Build with Smart Caching
on: [push, pull_request]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Compute dependency hash with caching
        id: dep-hash
        uses: jinrudals/compute-repo-hash@v1.0.3
        with:
          repos: |
            owner/dependency-repo::main
            owner/shared-lib::main
          github-token: ${{ secrets.GITHUB_TOKEN }}
          cache_file: .dependency-hash

      - name: Restore build cache
        id: cache
        uses: actions/cache@v4
        with:
          path: ./build
          key: build-${{ steps.dep-hash.outputs.state-hash }}

      - name: Build (only runs if cache misses)
        if: steps.cache.outputs.cache-hit != 'true'
        run: npm run build

      - name: Run tests
        if: steps.cache.outputs.cache-hit != 'true'
        run: npm test

      - name: Touch Cache File
        if: steps.cache.outputs.cache-hit != 'true'
        run: touch build
```

The hash changes automatically whenever dependencies are updated, invalidating the cache and triggering a fresh build.

## Inputs

| Input | Required | Description | Default |
|-------|----------|-------------|---------|
| `repos` | ✅ Yes | Comma or newline-separated list of repositories to check. Format: `owner/repo` or `owner/repo::branch` | — |
| `github-token` | ✅ Yes | GitHub token for API access (usually `${{ secrets.GITHUB_TOKEN }}`) | — |
| `default_branch` | ❌ No | Default branch to use when not specified in repo format | `main` |
| `cache_file` | ❌ No | Path for the state-hash marker file. Enables the `cache-hit` output; set to an empty string to disable it | `.state_hash` |

### Repos Format

- **Simple**: `owner/repo` - Uses the `default_branch`
- **Custom branch**: `owner/repo::branch` - Uses the specified branch
- **Multiple**: Separate with commas or newlines

Examples:

```text
owner/repo1,owner/repo2,owner/repo3
```

```text
owner/repo1::main
owner/repo2::develop
owner/repo3::feature-branch
```

## Outputs

| Output | Description |
|--------|-------------|
| `state-hash` | SHA256 hash of the repository state (concatenation of all repo:sha pairs) |
| `cache-hit` | `true` when this exact repository state hash was cached previously; empty if caching is disabled |

## How It Works

1. Parses the input repositories list (handles both comma and newline-separated formats)
2. For each repository, fetches the latest commit SHA from the specified branch using GitHub API
3. Concatenates all repository:SHA pairs
4. Computes a SHA256 hash of the concatenated state
5. Outputs the hash for use in subsequent steps
6. (Optional) Caches the computed state hash so workflows can detect previously seen states

## Caching

The action supports optional GitHub Actions caching to report whether the current repository state has been seen before. When a `cache_file` is specified, it writes a marker containing the computed hash and caches that file using the hash as the cache key.

The action still fetches each repository's current commit SHA on every run to calculate the hash, so this cache does not reduce API calls. Use the `cache-hit` output to skip downstream work when the same state has already been processed.

### Example with Caching

```yaml
- name: Compute repository hash with caching
  id: repo-hash
  uses: jinrudals/compute-repo-hash@v1.0.3
  with:
    repos: owner/repo1,owner/repo2
    github-token: ${{ secrets.GITHUB_TOKEN }}
    cache_file: .state_hash
```

**Benefits:**

- Detects when the exact same repository state has been processed before
- A changed state hash uses a different cache key

## Use Cases

- **Dependency Tracking**: Monitor when upstream repositories change
- **Build Caching**: Use the hash as a cache key for expensive builds
- **Change Detection**: Trigger workflows only when relevant repositories are modified
- **Multi-Repo Workflows**: Coordinate builds across multiple repositories

## Permissions

This action requires `contents: read` permission to access repository information via the GitHub API:

```yaml
permissions:
  contents: read
```

## License

See LICENSE file for details.

## Contributing

Contributions are welcome! Please submit issues and pull requests.

## Support

For issues, questions, or suggestions, please open an issue on the repository.
