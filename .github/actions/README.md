# Reusable GitHub Actions

This directory publishes reusable composite actions. Use the references below to
call them from other workflows/repositories.

---

## Reusable GitHub Actions

When calling reusable actions, use the full repository reference path:
`iamvikshan/.github/.github/actions/{action-name}@main`

### 1. Deploy Astro Site to GitHub Pages (`astro`)

Builds and deploys an Astro static site to GitHub Pages using Bun.

#### Inputs

| Input             | Description                                   | Required | Default        |
| :---------------- | :-------------------------------------------- | :------: | :------------- |
| `node-version`    | Node.js version to use                        |    No    | `"24"`         |
| `package-manager` | Package manager to use (bun, npm, pnpm, yarn) |    No    | `"bun@latest"` |
| `path`            | Root location of your Astro project           |    No    | `"."`          |

#### Usage Example

```yaml
- name: Deploy Astro Site
  uses: iamvikshan/.github/.github/actions/astro@main
  with:
    path: './docs'
    node-version: '20'
```

---

### 2. Setup Bun & Install (`bun`)

Sets up Bun and installs package dependencies. It supports version selection,
optional dependency caching, workspace escaping validation, relative path
resolution, and single-directory/monorepo paths.

#### Inputs

| Input               | Description                                                                         | Required | Default    |
| :------------------ | :---------------------------------------------------------------------------------- | :------: | :--------- |
| `bun-version`       | Bun version to set up                                                               |    No    | `"latest"` |
| `cache`             | Whether to cache `~/.bun/install/cache` when `bun.lock` is present                  |    No    | `"false"`  |
| `working-directory` | The directory to install dependencies in (if `install-paths` is empty)              |    No    | `"."`      |
| `install-paths`     | Newline-separated paths to install dependencies in (relative to the workspace root) |    No    | `""`       |
| `install-args`      | Newline-separated Bun install arguments                                             |    No    | `""`       |

#### Usage Examples

##### Single-directory install (current directory)

```yaml
- name: Install dependencies
  uses: iamvikshan/.github/.github/actions/bun@main
```

##### Single-directory install (custom folder)

```yaml
- name: Install dependencies
  uses: iamvikshan/.github/.github/actions/bun@main
  with:
    working-directory: apps/web
```

##### Monorepo multi-path install with custom arguments

```yaml
- name: Install all workspaces
  uses: iamvikshan/.github/.github/actions/bun@main
  with:
    install-paths: |
      apps/web
      packages/ui
    install-args: '--frozen-lockfile'
```

---

### 3. Setup Node.js, Bun & Install (`bun-node`)

Sets up both Node.js and Bun environments, and then triggers package
installation using the consolidated `bun` action internally.

#### Inputs

| Input               | Description                                                                         | Required | Default    |
| :------------------ | :---------------------------------------------------------------------------------- | :------: | :--------- |
| `node-version`      | Node.js version to set up                                                           |    No    | `"latest"` |
| `working-directory` | The directory to install dependencies in (if `install-paths` is empty)              |    No    | `"."`      |
| `install-paths`     | Newline-separated paths to install dependencies in (relative to the workspace root) |    No    | `""`       |
| `install-args`      | Newline-separated Bun install arguments                                             |    No    | `""`       |

#### Usage Example

```yaml
- name: Setup full JS/TS Environment
  uses: iamvikshan/.github/.github/actions/bun-node@main
  with:
    node-version: '22'
    working-directory: 'apps/api'
```
