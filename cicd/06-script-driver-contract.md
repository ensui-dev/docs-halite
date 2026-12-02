# 6. Script driver contract (v1)

Halite's generic contract for projects that deploy with their own script. Halite owns this contract; projects implement it. Virtual Clubroom's `deploy/deploy.sh` is the first implementation ([integrations/vclubroom-deploy-script.md](integrations/vclubroom-deploy-script.md)), and nothing in Halite's code is specific to it.

Built in Halite CI/CD story E2-S3a (halite-cicd PR #5, merged).

## Calls
| Halite action | Exact call |
|---|---|
| deploy | `<script> <version> <by_flag> <login>`, plus `<major_flag>` at the end only when the user confirmed "the review of this major version is done" **and** the project configures a `major_flag` |
| rollback | `<script> rollback <by_flag> <login>` |
| status | `<script> status --json` |

`by_flag` defaults to `--by`; `major_flag` has no default. These two flags are the only parts a project can rename; the commands (`<version>`, `rollback`, `status --json`) and the exit codes below are fixed. The command is always the first argument (a test guarantees it). Versions are `vX.Y.Z` with 1–4 digits per part and no leading zeros (design §2.3), or a candidate version `vX.Y.Z-rc.N` for a project that accepts them (see "Candidate versions" below); logins are `a-z`, `0-9`, `-`, 1–39 characters.

## How the script is run
- No shell: the script is executed directly with the argument list above.
- Environment: cleared, except the project's `env` table, plus `PATH=/usr/local/bin:/usr/bin:/bin` unless `env` sets `PATH`.
- Standard input is `/dev/null`; the script runs in its own process group.
- Time limit: the project's `timeout` (default 30 minutes) for deploy and rollback; 1 minute for `status --json`. When a limit is reached the whole process group gets SIGTERM, then SIGKILL 10 seconds later.
- One deploy or rollback per project at a time on a server: the agent holds a lock file per project for the whole run, shared by remote jobs and the break-glass command line. A second request is answered `busy` ("another deploy of X is running on this agent", or "a deploy of X is already running on this server" when another process holds the lock) without starting the script.

## Exit codes → outcome
| How the script ended | Outcome | Job message |
|---|---|---|
| exit 0 | `succeeded` | — |
| exit 1 (failed, a working version is live) | `failed` | last line (see below) |
| exit 2 (rejected, nothing changed) | `rejected` | last line |
| exit 3 (another deploy running) | `busy` | last line |
| exit 4 (failed and not restored) | `broken`: alert | last line |
| any other exit code | `failed` | "unexpected exit code N: <last line>" |
| killed by a signal | `failed` | last line |
| time limit reached | `broken` | "timed out after N s; the script was stopped and production may be in an unknown state; check the project's status" |
| couldn't be started | `rejected` | "cannot start the script: <reason>". If the system reports the file as busy (`ETXTBSY`: still open for writing, e.g. right after git rewrote it), the agent retries up to 5 times over about 300 ms first (PR #5) |

The "last line" is the script's last stderr line, or its last stdout line if it wrote nothing to stderr. After every deploy or rollback the agent runs `status --json` and reports the live and previous versions with the result.

## Output
- Write progress as plain UTF-8 lines, printed as each step happens; put the final error line on stderr.
- Each line becomes one `job_log` message (stream `stdout` or `stderr`, numbered from 0 per job). Lines longer than 4,096 bytes are cut and end with `…`; invalid UTF-8 is replaced; a trailing carriage return is dropped.
- While the agent is disconnected, up to 1,024 messages are queued; log lines beyond that are dropped. Results are never dropped: they're recorded and delivered after the next reconnect.

## status --json
One JSON object on stdout (at most 64 KB):
```json
{"live": "v1.2.3" | null, "previous": "v1.2.2" | null, "healthy": true,
 "services": {"<name>": "<state>", ...}}
```
- `live`, `previous` and `healthy` are required; `services` is optional; any other field (e.g. Virtual Clubroom's `last`) is ignored.
- Versions must be `vX.Y.Z`, `vX.Y.Z-rc.N` (read as a candidate version, E7-S2) or a label of `[A-Za-z0-9._@+-]`, 1–64 characters (e.g. `main@abc1234`); labels are shown but never offered as deploy targets.
- Service names and states are cleaned into labels: other characters become `-` (`reverted ok` → `reverted-ok`); an empty value becomes `unknown`.
- If the output isn't a valid object, or the call fails or times out, the dashboard gets a `status_error` instead.

## Per-project agent config for this driver
```toml
[[project]]
name = "vclubroom"
driver = "script"
script = "/home/deploy/vclubroom/deploy/deploy.sh"
env = { HOME = "/home/deploy" }        # everything else is cleared
major_flag = "--major"                 # optional: projects with a major-version guard
by_flag = "--by"                       # optional; default "--by"
timeout = "20m"                       # optional; default "30m"
```
A script that follows this contract needs only `name`, `driver` and `script` (plus `env` for anything it needs, such as `HOME`). Only the two flag names can be adapted here; a script with other commands or exit codes needs a small wrapper script that translates them.

## Candidate versions (E7-S2, D64; built, not yet in a pull request: halite-cicd branch `feat/candidate-versions`, 66077f3, stacked on `feat/chains`)
An optional addition: projects that don't declare it work unchanged.
- **Grammar:** `vX.Y.Z-rc.N`, where N follows the same rule as the other parts: 1–4 digits, at least 1, no leading zeros. `-rc.0`, `-rc.01`, `-rc1` and `-RC.1` are invalid. **Order:** `v1.5.0-rc.1` < `v1.5.0-rc.2` < `v1.5.0`.
- **Agent config:** `release_candidates = true` in a `[[project]]` table; optional, default false. For QA servers only, never production (`packaging/config.example.toml`).
- **Call:** unchanged, `<script> vX.Y.Z-rc.N <by_flag> <login>`, plus `<major_flag>` when confirmed; made only for a project that declares it.
- **Undeclared project:** the outcome is `rejected` and no script runs, so there's no exit code. The job message is "<project> doesn't accept candidate versions such as <version>: release_candidates isn't set for it in the agent's configuration". This applies to remote jobs and the break-glass command line alike.
- **`status --json`** may report candidate versions in `live` and `previous`; they're read as versions.
- **Where they're offered:** see [02-design.md](02-design.md), "Deployment chains": only on a chain stage other than the last, and only when the agent declares the project.

**Planned, not built** (epic E7, D64): an optional **`refresh-data`** command (back up on production, restore on QA), called only for chains where it's enabled. It scrubs personal data by default and must report that it did; an unscrubbed copy needs a separate per-chain setting confirmed with the second factor (D64). *The exact way the script reports scrubbing is to be specified with E7-S5.* Projects that don't declare it keep working unchanged.

**Virtual Clubroom** has no QA stage, so it won't declare `release_candidates`, and its production `deploy.sh` stays `vX.Y.Z` only (confirmed by its developer on 2026-12-02, after the developer told them about E7-S2).

**Planned, not built** (story E2-S7, later): per-project `commands` (the words for rollback and status) and `exit_codes` (e.g. `5 = "busy"`) in the agent config, so a script with different words or codes fits without a wrapper.

The agent refuses a script that isn't an absolute path to an executable regular file, that group or others can modify, or that sits under any directory (at every level up to `/`) that isn't owned by root or the script's owner, or that everyone can write to without the sticky bit (group-writable is allowed; every level checked since E5-S1). `env` keys are upper-case letters, digits and `_`; flags look like `--flag`; `timeout` is a whole number with `s`, `m` or `h`. Full field rules: design §2.4.
