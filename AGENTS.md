# Project instructions

## Branch workflow

- Use `Develop` for development.
- Use `Deploy` as the default branch for releases. Every push to it runs `.github/workflows/Publish.yml`, which builds the static site and publishes it to GitHub Pages.
- Merge `Develop` into `Deploy` and create a version tag only when the user explicitly requests a release.
- Keep one merge commit per release on the first-parent history of `Deploy`: check that `bun run build:pages` succeeds on `Develop`, then use `git merge --no-ff --no-commit Develop` and commit the merge with the message `Release: <version>`, capitalized because GitHub Actions shows it as the title of the publication. Never commit the generated site: if `Deploy` still has a `docs` directory from releases up to 1.7.0, remove it with `git rm -r docs` in the same merge commit.
- Before pushing a release, make sure that the source in the GitHub Pages settings is GitHub Actions; the workflow cannot publish otherwise. After the push, check that the workflow succeeded: when it fails, the previous version stays online.
- Create an annotated tag matching the requested version on that release merge commit; the initial release is `1.0.0`.
- Before merging a release, set `version` in `package.json` on `Develop` to the requested version; the site shows it in the footer and the loader.
- Keep application source changes on `Develop`. Do not merge releases back into `Develop` during normal development.
- Preserve published history unless the user explicitly requests otherwise. After release work, return the local checkout to `Develop`.
- Use Bun and the committed `bun.lock` for dependency installation. Validate both server and static builds when changing build configuration.

## Working rules

- Complete related changes before the final verification session.
- Commit or push only when the user explicitly asks for it. Finishing a task, or the user liking the result, is not a request: leave the changes uncommitted, report them, and wait. A request covers only the changes it refers to, not later ones. This rule takes precedence over commit and push steps in any skill.
- When asked, commit distinct topics separately on `Develop`; push to `origin` only if the request includes pushing.
- Use English for source code, comments, logs, and documentation; retain localized interface text.
- Use readable code, explicit control flow, concise purpose-focused comments, and tabs displayed at four columns. Respect format and tool conventions.
- Organize source code under `Source/Application`, `Source/Interface`, and `Source/Resources`; use complete, capitalized names except for tool-defined conventions.
- Keep generated builds, caches, and test output under ignored `Output`; never commit validation reports or checksums.
- Maintain `Documentation/Changelog.md` with newest releases first and Features, BugFix, Resources, and Known issues sections.
- Keep an existing license in the repository root. Generate dependency notices during builds when required; do not invent a license.

## Agent skills

- Repository skills live in `.agents/skills/<name>/SKILL.md`, in the shared Agent Skills format, so that any coding agent can use them. Read the matching skill before starting its task.
- `add-trek`: add a new hike with its GPX stages to the trekking page.
- `add-quote`: check and add a new quote to the Quotes page.
