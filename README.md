# vstack

A personal library of 60 skills for understanding, changing and reviewing software. Browse the [field guide](docs/guide/README.md) or the [22 workflows](skills/vstack/SKILL.md). To search the full catalog offline, open [guide.html](guide.html) in a browser from your local checkout.

## Start with a task

| Goal | Skill |
| --- | --- |
| Choose a workflow for a coding task | `$vstack` |
| Walk through a code path or reconstruct a design decision | `$how` or `$why` |
| Plan a migration with checks at each step | `$plan-work` |
| Identify callers that could break after a change | `$blast-radius` |
| Catch up on the current conversation | `$recap` |
| Turn repeated preferences into a skill | `$personal-workflow` |

The main workflow works directly by default. Ask for parallel work, pull request creation or merging when you want those steps.

## Use in Codex

Place the contents of `skills/` together in the target project's `.agents/skills/` directory, preserving each folder and its resources. Check for existing names before copying. Start a new session in that project. This folder is the source library.

- `$vstack Explain where the settings screen loads its theme.`
- `$vstack Fix the theme reset and check that older preferences still load.`
- `$vstack Review the settings diff for regressions.`
- `$vstack-help` suggests a skill for a specific goal.
- `$vstack-setup` checks discovery and preferences.

Use individual skills directly when the task is clear. The guide also recognizes former command names as search terms. Optional workflows may need external tools such as Bun, a PR host, or a model checker. The agent profiles are optional. The separate Benny automation pack targets the upstream Cursor plugin and requires its own setup.

## Credits

Adapted from Lauren Tan's [pstack 0.15.51](https://github.com/cursor/plugins/tree/6e5454d3122958dd6a90e7299668a37cf2440ec3/pstack). See the [MIT license](LICENSE).
