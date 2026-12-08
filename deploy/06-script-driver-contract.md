# 6. Script driver contract (v1)

Halite's generic contract for projects that deploy with their own script. Halite owns this contract; projects implement it. Virtual Clubroom's `deploy/deploy.sh` is the first implementation ([integrations/vclubroom-deploy-script.md](integrations/vclubroom-deploy-script.md)), and nothing in Halite's code is specific to it.

Built in Halite Deploy story E2-S3a (halite-cicd PR #5, merged).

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
- One deploy or rollback per project at a time on a server: `halite-host` holds a lock file per project for the whole run, shared by remote jobs and the break-glass command line. A second request is answered `busy` ("another deploy of X is running on this host", or "a deploy of X is already running on this server" when another process holds the lock) without starting the script.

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
| couldn't be started | `rejected` | "cannot start the script: <reason>". If the system reports the file as busy (`ETXTBSY`: still open for writing, e.g. right after git rewrote it), `halite-host` retries up to 5 times over about 300 ms first (PR #5) |

The "last line" is the script's last stderr line, or its last stdout line if it wrote nothing to stderr. After every deploy or rollback `halite-host` runs `status --json` and reports the live and previous versions with the result.

## Output
- Write progress as plain UTF-8 lines, printed as each step happens; put the final error line on stderr.
- Each line becomes one `job_log` message (stream `stdout` or `stderr`, numbered from 0 per job). Lines longer than 4,096 bytes are cut and end with `…`; invalid UTF-8 is replaced; a trailing carriage return is dropped.
- While the server is disconnected, up to 1,024 messages are queued; log lines beyond that are dropped. Results are never dropped: they're recorded and delivered after the next reconnect.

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

## Per-project config for this driver (`/etc/halite-host/config.toml`)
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

## Candidate versions (E7-S2, D64; halite-deploy PR #45, merged on 2026-12-03, in v0.5.0, in production since 2026-12-03)
An optional addition: projects that don't declare it work unchanged.
- **Grammar:** `vX.Y.Z-rc.N`, where N follows the same rule as the other parts: 1–4 digits, at least 1, no leading zeros. `-rc.0`, `-rc.01`, `-rc1` and `-RC.1` are invalid. **Order:** `v1.5.0-rc.1` < `v1.5.0-rc.2` < `v1.5.0`.
- **`halite-host` config:** `release_candidates = true` in a `[[project]]` table; optional, default false. For QA servers only, never production (`packaging/config.example.toml`).
- **Call:** unchanged, `<script> vX.Y.Z-rc.N <by_flag> <login>`, plus `<major_flag>` when confirmed; made only for a project that declares it.
- **Undeclared project:** the outcome is `rejected` and no script runs, so there's no exit code. The job message is "<project> doesn't accept candidate versions such as <version>: release_candidates isn't set for it in the host's configuration". This applies to remote jobs and the break-glass command line alike.
- **`status --json`** may report candidate versions in `live` and `previous`; they're read as versions.
- **Where they're offered:** see [02-design.md](02-design.md), "Deployment chains": only on a chain stage other than the last, and only when the server's `halite-host` declares the project.

## Data refresh (E7-S5a, D64, D79; merged on 2026-12-06 as halite-deploy PR #56 (c0de670 to e4aa9b6), released in Halite Deploy v0.6.0, in production since 2026-12-06)
An optional addition: projects that don't declare it work unchanged. The scripts move the data: production's script exports a scrubbed copy to the project's own storage and reports a reference, Halite Deploy passes that reference to QA's script, and the data never passes through Halite Deploy (D79). As reported by the developer and checked against that commit:
- **`halite-host` config:** `refresh_data = true` in a `[[project]]` table; optional, default false. `halite-host`'s `hello` lists those projects in `refresh_data`, left out when empty.
- **Calls,** with the same timeout, lock, environment and exit codes as deploys:
  - `<script> refresh-data export <by_flag> <login>`, plus `--unscrubbed` at the end only when the chain allows an unscrubbed copy;
  - `<script> refresh-data import <reference> <by_flag> <login>`.
- **The export's report:** a successful export prints, as its last line on standard output, one JSON object: `{"reference": "<where>", "scrubbed": true|false}`. The reference means nothing to Halite: 1 to 1024 printable ASCII characters without spaces, not starting with `-` (an object key, a URL…), passed to the import as one argument. The dash rule keeps a script's option parser from reading the reference as an option (fix b41e1e4, part of PR #56).
  - With no valid report, the job fails: "the export didn't print {"reference": "…", "scrubbed": true|false} as its last line on standard output". A bad reference fails it too: "the export's reference must be 1-1024 printable ASCII characters without spaces, not starting with -" (message fixed in 8cf641c, with a test in e4aa9b6, both part of PR #56).
  - `"scrubbed": false` without `--unscrubbed` fails it: "the export reported a copy that isn't scrubbed of personal data, which this chain doesn't allow; it won't be imported".
  - An export doesn't run `status --json` afterwards, because it doesn't change what's live; an import does, like a deploy.
- **Undeclared project:** rejected without running anything: "<project> doesn't take data refreshes: refresh_data isn't set for it in the host's configuration".
- **Protocol:** new server messages `ExportData` (`job_id`, `project`, `by`, `unscrubbed`) and `ImportData` (`job_id`, `project`, `reference`, `by`); `JobResult` gains an optional `export` (`reference`, `scrubbed`), left out when absent. Still protocol version 1.
- **The dashboard side** (E7-S5b, the chain settings and "Refresh <stage> from <last stage>"): see [02-design.md](02-design.md), "Deployment chains".
- *Advice (documentation review):* don't put a credential in the reference, such as a signed download URL. Halite Deploy stores it in its database (`jobs.export_reference`, so also in its backups) and passes it to the import as a command-line argument. Use a name that only the scripts' own credentials can open.
- **Virtual Clubroom:** nothing changes unless it declares `refresh_data`. The developer told its developer on 2026-12-03 (reported by the developer).

**Virtual Clubroom** has no QA stage, so it won't declare `release_candidates`, and its production `deploy.sh` stays `vX.Y.Z` only (confirmed by its developer on 2026-12-02, after the developer told them about E7-S2).

**Planned, not built** (story E2-S7, later): per-project `commands` (the words for rollback and status) and `exit_codes` (e.g. `5 = "busy"`) in `halite-host`'s config, so a script with different words or codes fits without a wrapper.

`halite-host` refuses a script that isn't an absolute path to an executable regular file, that group or others can modify, or that sits under any directory (at every level up to `/`) that isn't owned by root or the script's owner, or that everyone can write to without the sticky bit (group-writable is allowed; every level checked since E5-S1). `env` keys are upper-case letters, digits and `_`; flags look like `--flag`; `timeout` is a whole number with `s`, `m` or `h`. Full field rules: design §2.4.
