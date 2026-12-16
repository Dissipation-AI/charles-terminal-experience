# Security audit: ctx accounts and the agy Paperclip/ctx meld (2026-12-15)

Done by reading code and inspecting slopslinger read-only. Nothing here was exploited or changed. This file stays in the private monorepo until the ctx findings are fixed, because ctx is public.

## Findings, worst first

### 1. Root ACL writes can be redirected by a symlink swap (ctx-helper, Linux and macOS)

`share()` in `ctx/ctx-helper/src/main.rs` checks each path with `lstat` (owner is you or an agent, not a link, one hard link) and then changes its access list by path, as root.
- Linux (`ctx-accounts/src/acl.rs`, `imp::set`): four separate `setfacl` runs by path (`-x`, `-x d:`, `-m`, `-m d:`), each a fork and exec. `setfacl` follows a symlink in the last component. An account that can write in the folder being walked can replace a checked file with a link to any file on the system between the check and the write, and root puts the grant on the link's target, for example `/etc/sudoers` or `/etc/shadow`. That is local root for an agent.
- macOS uses `acl_set_link_np`, which doesn't follow the last component, but `walk()` re-resolves paths: after `read_dir` reports a subfolder, the agent can swap that subfolder for a link to another folder before the walk enters it, and every later path resolves through the link.
- When it's reachable: any grant that walks a tree an agent can write. Examples: `ctx allow agent "a" to read agent "b"` walks b's home (b controls it), and any grant on a space or workspace agents write into. The agy fork reaches it on every run, because it re-runs `ctx allow agent <x> to write <cwd>` on the agent's own working folder before each run.
- Fix (Unix way, least privilege per operation): never change a file's access list as root. For each entry, fork, switch to the file's owner (the owner may change its own file's ACLs; no one else can), and apply it there. Walk with `openat`/`O_NOFOLLOW|O_DIRECTORY` from directory descriptors rather than paths, and on Linux use `acl_set_fd` on an `O_NOFOLLOW` descriptor in place of the `setfacl` command. A swap then reaches only files the same owner already controls. Add a regression test that races a link swap during `allow`.

### 2. The owner account is the root of trust, and agents run as it on slopslinger

The helper serves any process whose peer uid is the owner (`serve_one`, `SO_PEERCRED`). On macOS it also refuses sandboxed callers; on Linux there is no second check. So every process running as the owner can make and remove accounts, grant any path the owner or an agent owns, and start programs as any agent.
- On slopslinger the owner is `chuck`, and the agents run as `chuck`: Claude in tmux `46` and agy in tmux `113`, which also started Paperclip. So today any of them has the helper's full power.
- tmux session `240` has held a root shell (`root@slopslinger`) since 2026-12-13. Any process running as chuck can `tmux send-keys -t 240` into it. That is root for every agent on the box today, independent of ctx.
- Fix: the helper's owner is a human-only account that no agent program ever runs as. Agents run only as agent accounts. Close root shells you aren't using; use `sudo` per command (logged) instead.

### 3. The root helper on slopslinger runs unreviewed, uncommitted agent code

`/usr/local/libexec/ctx-helper` (2026-12-13 11:21) has the same sha256 (`ee9e24746f9daeff…`) as `~/ctx-bench/repo/ctx/target/release/ctx-helper`, built from agy's uncommitted changes (515 lines over 8 files, including 200 in `ctx-helper/src/main.rs`: multiple descriptors per message, a forked supervisor for "piped exec", fd handling in the child). It is still gated on the owner's uid, and I didn't find a new hole in the parts read, but nobody reviewed it and no test covers it. Fix: reinstall the helper from a reviewed commit, or stop it until then.

### 4. The Paperclip fork hands the helper's power to Paperclip's config (`ctx-execution.ts`, uncommitted, `/mnt/fast/paperclip`)

Paperclip runs as chuck, the helper's owner, and turns agent configuration into owner-level ctx sentences before each run:
- `ctxWritePaths`, `ctxReadPaths`, `filesystemExtraPaths`, `ctxAdmins`, `ctxSpace`, `ctxMemoryMb` in an agent's `adapterConfig` become `ctx allow … to write <any path>`, `ctx allow agent <admin> to write agent <x>`, space membership and limits. Paperclip agents with agent-management permissions (a CEO hiring) can write those fields, so an agent can hire another agent with write access to `/home/chuck`. Paperclip's permission model becomes the OS permission model, with none of the OS's checks.
- `collectRuntimeAssetPathGrants` grants the agent read on `PAPERCLIP_HOME` (the whole instance folder, which holds `secrets/master.key`, the database and the agent JWT signing secret in `.env`) whenever `PAPERCLIP_HOME` is set, and read or write on any path after `--add-dir`, `--mcp-config`, `--settings`, `--session` and others under chuck's home, `/tmp` or `/mnt`. If the walk reaches those files, every agent can read every secret and mint board tokens.
- Grants are added before each run and never taken back; many failures are swallowed (`.catch(() => {})`), including the `forbid … to write` that's meant to make a path read-only, so a failure leaves write on.
- Account names come from Paperclip agent names through a lossy sanitizer, so "Dev 1" and "dev-1" become the same Unix account and share an identity.
- All agents go into one default space (`ml-lab`) unless told otherwise.
- Verdict: don't run it. Keep the ideas (ensure the account before a run, map projects to spaces) and move them out of Paperclip (see PLAN.md, "The meld").

### 5. Smaller items

- GPU device files are `0666` (NVIDIA `DeviceFileMode 438`): every account can use both GPUs and read their memory. Fix: `NVreg_DeviceFileMode=0660`, `NVreg_DeviceFileGID=<gpu group>` and a `gpu` group.
- The comment in `become_and_exec` says limits are set "while still root" but `setrlimit` runs after `setuid`. The effect is the same (an unprivileged process can lower its hard limit but not raise it back), so only the comment is wrong.
- The helper serves one request at a time. An owner process that connects and never sends blocks it. Low risk once only humans are owners.
- Paperclip writes each run's MCP config with a 48-hour bearer JWT into the agent's workspace. Fine inside a 700 home; not fine in any shared folder.
- No account switching off and on: ctx can make and remove accounts, but can't lock one (`usermod -L`, expiry, stop its processes) and later unlock it.

## What holds up

- The spawn path: `initgroups`, `setgid`, `setuid`, then it checks the switch can't be undone (`setuid(0)` must fail), clears the environment and sets HOME, USER and the rest from the account database.
- Only accounts in `ctx-agents` that aren't root, the owner or an admin can be targeted (`agent()`).
- New homes are made by root and given to the agent with mode 700, and starter files refuse absolute and `..` paths.
- Account removal stops processes as the account itself (`kill(-1)` after `setuid`) and moves files with `rename` and `lchown`, skipping hard-linked files.
- The model itself (agents are accounts, collaboration through groups, tabs follow file access) is the right one.
