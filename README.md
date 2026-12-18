<p align="center">
  <img height="50" src=".github/assets/logo.svg" alt="Frappe Skills" />
</p>

# Frappe Skills

Frappe Framework Structured knowledge for AI coding assistants—DocTypes, APIs, testing, and best practices.

> [!NOTE]
> _**AI Authorship Disclosure:**_
> Drafted with GPT-5.3 Codex from official documentation, then reviewed, refined, and validated by humans. Tested with AI assistants and improved through practical iteration.

## Why Frappe Agent Skills?

AI coding assistants are powerful, but they often:
- Generate outdated Frappe patterns (pre-v13, pre-Query Builder)
- Miss critical permission checks in API handlers
- Skip proper DocType controller patterns
- Ignore existing tooling in your project

These Agent Skills solve this by giving AI assistants deep framework knowledge in a structured format they can use.

## Available Skills

#### Core Skills
| Skill | Description |
|-------|-------------|
| `router` | Entry point-routes to appropriate skill based on task |
| `project-triage` | Detect project type, installed apps, version, and tooling |

#### Development Skills
| Skill | Description |
|-------|-------------|
| `app-development` | Scaffold and architect custom Frappe apps with hooks, background jobs, and service layers |
| `doctype-development` | Create and modify DocTypes, controllers, child tables |
| `api-development` | Build REST and RPC APIs with proper auth and permissions |

#### UI & Frontend Skills
| Skill | Description |
|-------|-------------|
| `desk-customization` | Customize Frappe Desk UI (`/app`) with form scripts, list views, and dialogs |
| `frontend-development` | Build modern Vue 3 apps using Frappe UI components, Lucide icons, semantic tokens, app shells, state QA & portals |
| `printing-templates` | Build print formats, email templates, and Jinja-based rendering |
| `reports` | Create Report Builder, Query Reports (SQL), and Script Reports (Python + JS) |
| `web-forms` | Build public-facing web forms for data collection |

#### Testing & Quality
| Skill | Description |
|-------|-------------|
| `testing` | Write and run `IntegrationTestCase`, API/permission tests, and Playwright UI tests |
| `code-review` | Progressive 3-stage audit, deep security playbook, framework guards & automated checks |

#### Patterns & Best Practices
| Skill | Description |
|-------|-------------|
| `enterprise-patterns` | Production patterns for CRM/Helpdesk-style apps |

## Installation

### Using Skills CLI (Recommended)

```bash
# Install all Frappe skills
npx skills add lubusIN/frappe-skills

# Install all skills from all frameworks globally
npx skills add lubusIN/frappe-skills -g

# Or install specific Frappe skills
npx skills add lubusIN/frappe-skills --skills=doctype-development,api-development
```

### Manual Installation

```bash
# Clone the parent repo
git clone https://github.com/lubusIN/frappe-skills.git
cd frappe-skills

# Copy Frappe skills to your AI assistant's skills directory
# Claude Code (global)
cp -r doctype-development api-development ~/.claude/skills/

# Cursor (global)
cp -r doctype-development api-development ~/.cursor/skills/

# Or into your project
cp -r doctype-development api-development /path/to/your-project/.claude/skills/
```

## How It Works

Each skill contains:

```
doctype-development/
├── SKILL.md              # Main instructions (when to use, procedure, verification)
└── references/           # Deep-dive docs on specific topics
    ├── doctypes.md
    ├── controllers.md
    └── ...
```

When you ask your AI assistant to work on Frappe code, it reads these skills and follows documented procedures rather than guessing.

### Skill Structure

Each SKILL.md follows a standard format:
- **When to use** — Trigger conditions for this skill
- **Inputs required** — What info the agent needs before starting
- **Procedure** — Step-by-step instructions
- **Verification** — Checklist to confirm success
- **Failure modes** — Common issues and fixes
- **Escalation** — When to consult docs or ask user

## Compatibility

- Compatible with any AI assistant that supports Agent Skills

## Contributing

Contributions welcome! To add or improve a skill:

1. Fork this repository
2. Create or modify skill in `<topic>`
3. Ensure SKILL.md has all required sections
4. Test with your AI assistant
5. Submit a pull request

### Skill Authoring Guidelines

- Keep `SKILL.md` short and procedural
- Push detailed content into `references/`
- Include verification steps
- Document failure modes
- Link to official docs when appropriate

### Adding a New Skill

1. Create `<topic>` directory
2. Add `<topic>/README.md` with topic-specific documentation
3. Create individual directories following the Agent Skills specification
4. Update the main README.md to list the new topic

## Inspiration

- Inspired by [WordPress Agent Skills](https://github.com/WordPress/agent-skills)
- Built on the [Anthropic Agent Skills Specification](https://agentskills.io/)

## Support

This is an open-source project built and maintained by [LUBUS](https://lubus.in) in our own time alongside client work. We respond when we can, and clear, reproducible reports get the fastest answers.

* **Community Help:** Have a question, hit a bug, or want to suggest a feature? [Open an issue](../../issues) or [start a discussion](../../discussions) and we’ll point you in the right direction.
* **Commercial Support:** Need dedicated assistance, custom development, or priority support for your organization? [Book a call](https://book.lubus.in/).
* **Sponsor:** This project stays open and free. If it saves you time or powers your work, [sponsoring on GitHub](https://github.com/sponsors/lubusIN) buys us more time to ship improvements, fix issues faster, and share more tools with the community.

## Contributing

Contributions are welcome!

* **Guidelines:** Review our [Contributing Guidelines](https://github.com/lubusIN/.github/blob/main/CONTRIBUTING.md) before getting started.
* **Security:** Found a vulnerability? Please follow our [Security Policy](https://github.com/lubusIN/.github/blob/main/SECURITY.md) instead of opening a public issue.

## More Frappe Tools

Explore more open-source tools we're building for the Frappe ecosystem.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/lubusIN/frappe-local">
        <img src="https://raw.githubusercontent.com/lubusIN/frappe-local/main/.github/assets/logo.svg" alt="Frappe Local" height="50">
      </a>
      <br>
      Manage Frappe benches and sites visually.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/lubusIN/frappe-playground">
        <img src="https://raw.githubusercontent.com/lubusIN/frappe-playground/main/.github/assets/logo.svg" alt="Frappe Playground" height="50">
      </a>
      <br>
      Run Frappe entirely in your browser.
    </td>
  </tr>

  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/lubusIN/frappe-vault">
        <img src="https://raw.githubusercontent.com/lubusIN/frappe-vault/main/.github/assets/logo.svg" alt="Frappe Vault" height="50">
      </a>
      <br>
      Manage secrets and passwords with Frappe.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/lubusIN/wp-frappe-data-store">
        <img src="https://raw.githubusercontent.com/lubusIN/wp-frappe-data-store/main/.github/assets/logo.svg" alt="WP Frappe Data Store" height="50">
      </a>
      <br>
      React Data store for WordPress.
    </td>
  </tr>
</table>

[Explore all LUBUS projects →](https://github.com/lubusIN)

## Meet Your Artisans

[LUBUS](https://lubus.in/?utm_source=github&utm_medium=open-source&utm_campaign=frappe-skills) is a web design agency based in Mumbai.

<a href="https://book.lubus.in/">
<img src="https://raw.githubusercontent.com/lubusIN/.github/refs/heads/main/profile/banner.png" />
</a>

## License

Frappe Skills is open-sourced licensed under the [MIT License](LICENSE).
