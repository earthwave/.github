# .github
Special repository for organisation-wide default files and configuration. e.g. PR templates.

## Agent skills

Skills in this repository are not automatically loaded in other repositories.
After reviewing a skill, install it for your Copilot agent across local projects:

```bash
gh skill preview earthwave/.github stacked-python-lint --allow-hidden-dirs
gh skill install earthwave/.github stacked-python-lint --allow-hidden-dirs --agent github-copilot --scope user
```

Use `--scope project` instead to install it in one repository. Supported
locations vary by agent and execution environment; see the
[GitHub documentation](https://docs.github.com/en/copilot/concepts/customizations/agent-skills).
