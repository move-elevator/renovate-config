<div align="center">

# Renovate config

[![Validate](https://github.com/move-elevator/renovate-config/actions/workflows/validate.yml/badge.svg)](https://github.com/move-elevator/renovate-config/actions/workflows/validate.yml)
[![License](https://img.shields.io/github/license/move-elevator/renovate-config)](LICENSE.md)

</div>

This repository contains the shared [Renovate](https://docs.renovatebot.com/) presets of move elevator, one per project type.

## 🗂️ Presets

Naming: `<type>[-<stack>]`. The type says what is updated (`project` = application, `package` = something we publish), the stack specializes it.

- `default.json` - Base of every other preset
- `project.json` - Configuration for applications with composer and npm, framework-agnostic
- `project-typo3.json` - Configuration for TYPO3 projects
- `project-symfony.json` - Configuration for Symfony projects
- `package-npm.json` - Configuration for npm packages
- `package-typo3.json` - Configuration for TYPO3 extensions

A rule that applies to every project type belongs in `default.json`; everything else goes into the preset of its type. Each preset extends `default.json`, so a project only needs one entry.

### `default`

| Feature | Behavior |
|---------|----------|
| **Schedule** | On Monday, Europe/Berlin |
| **Minor, patch, pin, digest** | One MR for all packages: `chore(deps): update packages`, update table in the commit body |
| **Majors** | Only listed in the Dependency Dashboard, an MR is created once someone ticks the checkbox |
| **Range strategy** | `bump`: version constraints follow the update. Composer only updates the lock file as long as the new version fits the constraint, so `^14.3` stays `^14.3` until the next major |
| **Release age** | A release is only proposed once it is 1 day old, so broken or pulled releases are usually caught before |
| **Security fixes** | Part of the Monday packages MR, which then gets the `security` label. Only the lock file is updated, constraints stay as they are. A constraint that already allows the fixed version (e.g. in a path package without a lock file) creates no update. Open vulnerabilities are listed in the Dependency Dashboard |
| **Proprietary packages** | `move-elevator/api-client`, `move-elevator/site`, `move-elevator/site-package` and `tpwd/ke_search_premium` are ignored |

### `project`

| Feature | Behavior |
|---------|----------|
| **PHP/Node.js** | No updates, they follow the hosting |
| **Lock file maintenance** | Own MR on Thursday, so it usually starts from the merged packages MR |
| **Composer** | `composer update -W` |
| **Major groups** | PHPUnit; `project-typo3` adds TYPO3 CMS and Rector, `project-symfony` adds Symfony |

### `package-npm`

| Feature | Behavior |
|---------|----------|
| **Major peer dependencies** | One grouped MR after approval, committed as `chore(deps)!:` with `BREAKING CHANGE` so semantic-release publishes a major |

### `package-typo3`

| Feature | Behavior |
|---------|----------|
| **Production dependencies** | `widen`: an approved major is added to the constraint (`^13.4 \|\| ^14.0`), older TYPO3 versions stay supported |
| **Platform requirements** | `ext-*` and `lib-*` are ignored |
| **Major groups** | TYPO3 CMS, PHPUnit, Rector |
| **Test fixtures** | Extensions in `Tests/Functional/Fixtures/Extensions` are ignored |

## ⚡ Usage

```json
{
    "$schema": "https://docs.renovatebot.com/renovate-schema.json",
    "extends": [
        "github>move-elevator/renovate-config:project-typo3"
    ]
}
```

## ⭐ License

This project is licensed under [MIT](LICENSE.md).
