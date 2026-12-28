# AGENTS.md

The role of this file is to describe common mistakes and confusion points that agents might encounter as they work in this project. If you ever encounter something in the project that surprises you, please alert the developer working with you and indicate that this is the case in the AgentMD file to help prevent future agents from having the same issue.

## Plan Mode

- Make the plan extremely concise. Sacrifice grammar for the sake of concision.
- End every plan with a numbered list of concrete steps. This should be the last thing visible in the terminal.
- At the end of each plan, give me a list of unresolved questions to answer, if any.

## Gotchas

- Update `CHANGELOG.md` (unreleased section) in the same commit/PR as the change. Easy to forget; it was missed for husky/lint-staged (#181).
- `attw --pack` fails (`npm pack` → `EBADDEVENGINES`, `devEngines` requires pnpm). Use `pnpm check-package`, which packs with pnpm.
- jsdom does not load scripts; tests use `mockScriptLoad` (`test/utils.ts`) to fire `load`/`error`.
- `mockScriptLoad` fires events even for script types browsers skip. Test unsupported types without the mock and assert that no script was inserted. jsdom lacks `noModule`, so simulate it when testing module-capable browsers.
- Run `pnpm dedupe` after every `pnpm install`/`pnpm update`/`pnpm add` that changes `pnpm-lock.yaml`.
- `pnpm outdated` includes `devEngines.runtime` and can report the lower bound of the Node range as the current version. Pass explicit package names to `pnpm update --latest` when preserving the Node requirement.
- pnpm links approved dependency agent skills (`permissions.<pkg>.skills` in `pnpm-workspace.yaml`) into `.claude/skills` or `.agents/skills` as symlinks. Check both directories after installation and commit only the pnpm-managed `.gitignore` files.
- After a tsdown update, pnpm can leave a dangling `tsdown` symlink in both skill directories and generate `pnpm-tsdown-tsdown` links. Verify the dangling links point to the old install, remove them, then run `pnpm install --frozen-lockfile` to regenerate the links and ignores.

## Documentation

- [Git Workflow](docs/git-workflow.md)
