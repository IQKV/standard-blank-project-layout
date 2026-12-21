> ## What is this template all about?
>
> A production-ready starter kit that comes with the routine checks already in place — CI build, commit-message and pull-request title validation, and automated dependency updates. It lets you start from working functionality rather than wiring the basics from scratch.

---

<!-- CUT HERE -->

# ✨ Blank Project Template

No Code repo for the future project.

---

<a name="changelog"></a>

## 📆 Changelog

Conventional changelog located [here](CHANGELOG.md).

<a name="acknowledgments"></a>

## 👍 Acknowledgments

...

<a name="contributing"></a>

## 🙏 Community & Contributions

Please follow [Contributing](.github/CONTRIBUTING.md) page.

<a name="codeofconduct"></a>

## 📙 Code of Conduct

Please follow [Code of Conduct](.github/CODE_OF_CONDUCT.md) page.

<a name="troubleshooting"></a>

## 💥 Troubleshooting

...

## 📑 License

This project is licensed under the Apache License. See the [LICENSE](LICENSE) file for more details.

## <!-- CUT HERE -->

## _GitHub Project Tooling Overview_

### 📦 Package Management

- **pnpm** - Package manager for Node.js
- **Node.js** - Version 22.13.0+ required

### 🛠️ Development Tools

- **Husky** - Git hooks management
- **lint-staged** - Pre-commit linting
- **oxfmt** - Code formatting
- **Stylelint** - CSS linting

### 📋 Scripts (package.json)

```shell script
# Linting
pnpm lint                  # Run stylelint
pnpm lint:stylelint        # Lint CSS files with cache

# Code Formatting
pnpm formatter:check        # Check code formatting
pnpm formatter:write        # Auto-format code

# Maintenance
pnpm node_modules:cleanup  # Clean node_modules
pnpm prepare               # Setup husky hooks

# Release
pnpm release               # Create release with release-it
```

### 🔄 Workflow Automation (GitHub Actions)

- **build-nodejs-project.yml** - CI/CD for Node.js project
- **check-commit-message.yml** - Validate commit message format
- **check-pr-title.yml** - Validate pull request titles
- **use-template.yml** - Template usage workflow

### 🎯 Quality Checks

- **CommitLint** - Conventional commit message validation
- **Commitizen** - Interactive commit message creation
- **Pre-commit hooks** - Automated code quality checks via Husky
- **lint-staged** - Run linters only on staged files

### 📄 Release Management

- **release-it** - Automated versioning and publishing
- **Conventional Changelog** - Automatic changelog generation
- **pnpm integration** - Release with pnpm support

### 🏗️ Configuration Files

- `.prettierrc` / `.prettierignore` - Code formatting rules
- `.stylelintignore` - CSS linting exclusions
- `.release-it.json` - Release configuration
- `commitlint.config.js` - Commit message rules
- `.editorconfig` - Editor consistency settings

### 🤖 GitHub Features

- **Issue templates** - Standardized issue creation (7 templates)
- **PR template** - Pull request template
- **Labels** - Issue management (20+ labels via issue_label_bot.yaml)
- **Community files** - CODE_OF_CONDUCT.md, CONTRIBUTING.md, SECURITY.md, SUPPORT.md
