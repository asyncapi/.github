# Overview

This action determines which Node.js version to use in your workflow. It's designed for use in centralized workflows where users need to control Node.js versions from their repository without modifying the workflow.

Maintainers can specify Node.js version via repository variable or `package.json` and `engines.node` value.

## How It Works

```mermaid
flowchart TD
    Start([Action Starts]) --> CheckEnv{NODE_VERSION<br/>env variable set in repo settings?}
    CheckEnv -->|Yes| UseEnv[Use NODE_VERSION value]
    CheckEnv -->|No| CheckPackageJson{package.json<br/>exists in root?}
    
    CheckPackageJson -->|Yes| CheckEngines{engines.node<br/>field exists?}
    CheckPackageJson -->|No| UseLock[Check package-lock.json]
    
    CheckEngines -->|Yes| ParseSemver[Parse semver range<br/>with semver package]
    CheckEngines -->|No| UseLock
    
    ParseSemver --> FilterLTS[Filter to LTS versions<br/>22, 24, 26...]
    FilterLTS --> FindFirst[Find first LTS version<br/>satisfying range]
    FindFirst --> FoundLTS{Version found?}
    
    FoundLTS -->|Yes| UseEngines[Use engines.node version]
    FoundLTS -->|No| UseLock
    
    UseLock --> UseDefault[Use Node 22 LTS fallback]
    
    UseEnv --> Output([Output version])
    UseEngines --> Output
    UseDefault --> Output
```

The action checks for Node.js version in this order:

1. **`node-version` input** (typically from `NODE_VERSION` repository variable) (highest priority)
2. **`engines.node` field in `package.json`**
3. **`package-lock.json` version** (fallback for backward compatibility)

## Usage

```yaml
- name: Get Node version
  uses: asyncapi/.github/.github/actions/get-node-version-from-package-lock@master
  with:
    node-version: ${{ vars.NODE_VERSION }}
  id: nodeversion

- name: Setup Node.js
  uses: actions/setup-node@v7
  with:
    node-version: ${{ steps.nodeversion.outputs.version }}
```

## How to Control Node.js Version

Users have two options to specify their desired Node.js version:

### Option 1: Repository Variable (Easiest)

Set a `NODE_VERSION` repository variable in GitHub:
1. Go to repository **Settings → Secrets and variables → Actions → Variables tab**
2. Click **New repository variable**
3. Name: `NODE_VERSION`
4. Value: `22` or `24` or any Node.js major version
5. Click **Add variable**

### Option 2: package.json engines field

Add the `engines.node` field to `package.json` with a semver range:

```json
{
  "name": "my-project",
  "version": "1.0.0",
  "engines": {
    "node": ">=22.0.0"
  }
}
```

The action uses the **semver** package to properly parse complex version ranges and automatically selects the **earliest supported even-numbered (LTS) major version** that satisfies the range:

- `>=22.0.0` → `22`
- `>=22.14.0 <26` → `22`
- `>=24.11.0` → `24`
- `24.x` → `24`

**Note:** The action only considers active/maintenance LTS versions (even major numbers starting at 22: 22, 24, 26, etc.) and returns the major version number (falling back to Node `22` when `package-lock.json` is used). The `actions/setup-node` action will automatically select the appropriate patch version.

## Outputs

| Output | Description |
|--------|-------------|
| `version` | Node.js version number to use with `actions/setup-node` |