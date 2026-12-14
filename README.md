# OpenCoderman

OpenCode agents and a general skill library. They go to OpenCode's global
config folder, `~/.config/opencode` (`$XDG_CONFIG_HOME/opencode`), which
OpenCode 1.18 and 2 both read. `~/.opencode` keeps only the CLI.
The `derman-reviewer` agent is OpenCoderman. **derman-build**
implements; **derman-plan** plans. They are general unattended
agents, not stock OpenCode `build` / `plan`. Language, style, build
commands, and commit format come from the target repo (the docs
that describe commit messages, and the last 5 commit messages).
They load the same `skills/` tree. Installers copy
every `skills/*/SKILL.md`. Each skill says when to load.

```
agents/           # OpenCode -> ~/.config/opencode/agents/<name>.md
  derman-reviewer.md  # Reviewer for GitLab MRs and Azure PRs
  derman-build.md     # General unattended implementer (not stock build)
  derman-plan.md      # General unattended planner (not stock plan)
  derman-test.md      # General unattended tester (unit tests only)
  derman-rebase.md    # Unattended rebase conflict solver (not a ticket implementer)
  rebase_reviewer.md  # Reviews a finished /solveConflict rebase
  derman-pushfix.md   # Fixes a rejected push locally. Does not push
  build_checker.md    # Reads the build and test output Mirai saved
  pipeline_analyzer.md  # Says why a merge request's pipeline failed. Does not fix
  thread_analyzer.md  # Lists what the open threads of a merge request ask for
claude-agents/    # Claude Code -> ~/.claude/agents/<name>.md
  derman-build.md     # Same job rules, Claude tools and Skill wording
  derman-plan.md
  derman-test.md
  derman-reviewer.md
  derman-rebase.md
  rebase_reviewer.md
  derman-pushfix.md
  build_checker.md
  pipeline_analyzer.md
  thread_analyzer.md
skills/           # -> ~/.config/opencode/skills and ~/.claude/skills
```

`agents/` is what OpenCode loads. `claude-agents/` is the same ten
roles for Claude Code. Mirai Sync and `install-agents` copy each agent
tree into that harness, and copy `skills/` into both homes.
The instruction is the same. The header, tool names, and skill calls
follow the harness that reads the file.

## Skills

General library. C++ is one language group, not the product focus.
Load the skill that matches the files you touch.

**Languages:** `python` `javascript` `typescript` `go` `rust`
`java` `kotlin` `csharp` `swift` `php` `ruby` `dart` `scala`
`elixir` `shell` `powershell` `lua` `r-lang`

**C++ (when the repo is C++):** `cpp` `cpp98` `modern-cpp`
`cpp-memory-safety` `cpp-concurrency` `cpp-exceptions`
`cpp-templates` `cpp-headers-odr` `cpp-stl` `cpp-numerics`
`cpp-preprocessor` `cmake-cpp` `cpp-testing`

**Web / UI:** `html-css` `frontend-ui` `react` `vue` `nodejs`
`nextjs` `accessibility` `i18n`

**Mobile:** `android` `ios`

**Frameworks:** `django` `spring` `rails`

**Data / API:** `sql` `postgresql` `mongodb` `redis` `rest-api`
`graphql` `grpc` `protobuf` `websocket` `api-compat` `caching`
`messaging`

**Security:** `secrets` `web-security` `auth` `oauth-oidc`
`security-owasp` `cryptography`

**Cloud / infra:** `aws` `linux` `ci` `docker` `kubernetes`
`terraform` `dependencies` `networking` `licensing`

**ML / quality:** `machine-learning` `performance` `observability`
`privacy-logging` `error-handling` `documentation` `testing`
`refactoring` `root-cause` `verification`

Every agent may invoke every installed skill, including `tdd`,
`debugging`, `git-commits`, and `planning` on review.

Drawn from [oh-my-opencode](https://github.com/code-yeongyu/oh-my-opencode),
[obra/superpowers](https://github.com/obra/superpowers),
[addyosmani/agent-skills](https://github.com/addyosmani/agent-skills),
[anthropics/claude-code-security-review](https://github.com/anthropics/claude-code-security-review),
[waybarrios/opencode-power-pack](https://github.com/waybarrios/opencode-power-pack).
Not copied wholesale (no browser/commit bots on the review agent).

Add a new agent by dropping `agents/<name>.md`. Add a skill as
`skills/<name>/SKILL.md`. Installers copy every file they find.

## Replace install (this repo)

`install.py` **deletes** `~/.opencode` and old `~/.opencode_backup_*`
trees, then puts the CLI in a new `~/.opencode/bin`. The agents, the
skills, and `opencode.json` go to `~/.config/opencode`: OpenCode 2 reads
nothing under `~/.opencode`. An existing `~/.config/opencode` stays. The
agents and skills of this pack replace the files of the same name, and an
existing `opencode.json` keeps every key it has; only `plugin` and
`autoupdate` are added when it has none. Before `~/.opencode` is deleted,
its `opencode.json`, agents, and skills are carried into
`~/.config/opencode`, and the global config wins every key both files
have. Copies of the carried files stay there under backup names
(`opencode.json.moved-<time>`, `agents.moved-<time>`).
If another OpenCode exists (another folder on PATH, or `OPENCODE_HOME` /
`OPENCODE_INSTALL` / `OPENCODE_BIN`), those files stay where they are.
That directory is removed from the user PATH so `opencode` does not
resolve there. Put the old path back if you still want that copy.
System dirs such as `/usr/local/bin` are not stripped.

A CI artifact (or `vendor.sh`) ships `vendor/bin/<os>/opencode`.
`install.py` copies that CLI into `~/.opencode/bin`. If vendor is
missing, it reuses the binary from the newest backup. A git checkout
without `vendor/` is agents/skills only.

```bash
# Offline: unpack the GitHub Release zip, then:
install.bat
./install.sh

# Online checkout: download the CLI once, then install:
vendor.bat
./vendor.sh
python install.py --root .
```

Windows: user PATH in `HKCU\Environment`. Linux: `PATH` plus a marked
block in `~/.profile`. Other products (for example Creasy) can call
the same `install.py`, then copy their own `vendor/bin` if they have
one.

## GitHub Release

A tag `v1.18.10` publishes two operator zips (OpenCode 1.18.10,
offline):

- `opencoderman-1.18.10-windows.zip`
- `opencoderman-1.18.10-linux.zip`

Each zip has `agents/`, `skills/`, the install scripts, and
`vendor/bin/<os>/` with the OpenCode CLI. Target install does not
need network. Push to `main` still uploads the same folders as
Actions artifacts (`OPENCODE_VERSION` in `packaging/versions.env`).

On a machine with network you can vendor into a checkout:

```bash
python packaging/build_artifact.py --in-place
```

`--skip-binary` stages an agents/skills-only folder (no CLI download).

## Use in another repo

```bash
git submodule add https://github.com/beratersari/opencoderman.git opencoderman
git submodule update --init --recursive
```
