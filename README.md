# Compute Repository Hash

A GitHub Action that computes a hash of your repository files. Useful for generating cache keys, version identifiers, or detecting changes in your codebase.

## Features

- 🔐 Multiple hash algorithms support (SHA256, SHA1, MD5)
- 📁 Configurable path targeting
- 🎯 Pattern-based file inclusion/exclusion
- ⚡ Fast and reliable
- 🔄 Deterministic - same files always produce same hash
- 📦 Zero dependencies - uses built-in shell tools

## Usage

### Basic Example

```yaml
name: CI
on: [push]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Compute repository hash
        id: repo-hash
        uses: jinrudals/compute-repo-hash@v1
      
      - name: Use the hash
        run: |
          echo "Repository hash: ${{ steps.repo-hash.outputs.hash }}"
          echo "Short hash: ${{ steps.repo-hash.outputs.short-hash }}"
```

### Cache Example

Use the computed hash as a cache key:

```yaml
- name: Compute dependency hash
  id: deps-hash
  uses: jinrudals/compute-repo-hash@v1
  with:
    path: '.'
    algorithm: 'sha256'

- name: Cache dependencies
  uses: actions/cache@v4
  with:
    path: node_modules
    key: deps-${{ runner.os }}-${{ steps.deps-hash.outputs.short-hash }}
```

### Advanced Example

Compute hash for specific directories with exclusions:

```yaml
- name: Compute source hash
  id: source-hash
  uses: jinrudals/compute-repo-hash@v1
  with:
    path: './src'
    algorithm: 'sha256'
    exclude-pattern: 'node_modules/**'
```

## Inputs

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `path` | Path to the repository or directory to hash | No | `.` (current directory) |
| `algorithm` | Hash algorithm to use (`sha256`, `sha1`, `md5`) | No | `sha256` |
| `include-pattern` | File pattern to include (e.g., `**/*.js`) | No | `**/*` (all files) |
| `exclude-pattern` | File pattern to exclude (e.g., `node_modules/**`) | No | `''` (none) |

## Outputs

| Output | Description |
|--------|-------------|
| `hash` | The full computed hash of the repository |
| `short-hash` | The first 8 characters of the computed hash |

## How It Works

The action:
1. Traverses the specified directory
2. Finds all files matching the include pattern
3. Excludes files matching the exclude pattern (and always excludes `.git/`)
4. Sorts files by path for deterministic ordering
5. Computes hash of each file's contents
6. Combines all file hashes into a single repository hash

This ensures that the same set of files with the same contents always produces the same hash, making it perfect for cache keys and versioning.

## Supported Platforms

- ✅ Linux (ubuntu-latest, ubuntu-22.04, ubuntu-20.04)
- ✅ macOS (macos-latest, macos-13, macos-12)
- ✅ Windows (windows-latest, windows-2022, windows-2019)

The action automatically detects available hash utilities on each platform.

## Examples

### Generate Version Tag

```yaml
- name: Compute version hash
  id: version
  uses: jinrudals/compute-repo-hash@v1
  with:
    algorithm: 'sha256'

- name: Create version tag
  run: |
    VERSION="v1.0.0-${{ steps.version.outputs.short-hash }}"
    echo "Version: $VERSION"
```

### Conditional Build

```yaml
- name: Compute hash
  id: hash
  uses: jinrudals/compute-repo-hash@v1

- name: Check cache
  id: cache
  uses: actions/cache@v4
  with:
    path: dist
    key: build-${{ steps.hash.outputs.hash }}

- name: Build only if needed
  if: steps.cache.outputs.cache-hit != 'true'
  run: npm run build
```

### Multi-directory Hash

```yaml
- name: Hash source code
  id: src-hash
  uses: jinrudals/compute-repo-hash@v1
  with:
    path: './src'

- name: Hash tests
  id: test-hash
  uses: jinrudals/compute-repo-hash@v1
  with:
    path: './tests'

- name: Combined hash
  run: |
    echo "Source: ${{ steps.src-hash.outputs.short-hash }}"
    echo "Tests: ${{ steps.test-hash.outputs.short-hash }}"
```

## License

MIT

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.