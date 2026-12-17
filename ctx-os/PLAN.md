# CTXOS plan (draft 2, 2026-12-15)

Evidence: [RESEARCH.md](RESEARCH.md). Security findings: [AUDIT.md](AUDIT.md). Read AUDIT.md first; it changes what to do this week.

## Decided (by you, 2026-12-15)

- CTXOS is our own Debian-based install image for slopslinger, tuned to its hardware, with Paperclip baked in as a boot service reachable from the Mac over Tailscale. No VM for Paperclip. A custom kernel is out of scope.
- Harness-agnostic: agents may run agy, pi with OpenRouter, Claude Code, opencode, codex, across many accounts.
- Paperclip and ctx are the pairing. ctx is optional per agent: plain Unix tools can do everything it does, and ctx makes it simpler where its extras (tabs, recording, review) pay for their tokens.
- A project manager agent may create accounts and assign work. Waiting on one thing is acceptable; idle agents cost nothing.
- First inhabitants: the email agent and neural-net-gen, after the system runs. No pilot project yet.
- Agents never message each other (no mail, no chat between agents; that grows as n squared and cost about $100 of Claude to learn). A ticket plus the repo, docs and internet must be enough to do the work.
- Memory is markdown files in the repo, readable and fixable by you. No memory servers.
- Admin runs through `sudo` rules; Paperclip uses Debian's PostgreSQL; the reinstall wipes the system disk and you move your own files to and from `/mnt/fast`.
- The agy-written Paperclip/ctx meld is ignored.
- CTXOS has no GUI. CTX.app is the Mac's terminal app and, with the web UI, the way in to CTXOS. On CTXOS, ctx is the shared control layer (server plus CLI) over tabs, recordings and accounts.
- The blind checker with the four fixes from draft 1: checks written before the work, blindness enforced by accounts, failures reported as behaviour, commits gated by a merger account.

## Principles

1. Every trust boundary is a Unix account. Programs that need different trust run as different users.
2. One program, one job: Paperclip queues work and talks to you; the OS decides reach; sudo authorizes and logs admin commands; systemd limits resources; nftables limits the network; git gates merges.
3. Text configuration in `/etc/ctxos/`, one file per agent in a `.d` folder, kept in git. `ctxos apply` makes the machine match it; `ctxos explain` reads it back.
4. No new root daemons on CTXOS. Root work goes through `sudo` rules that name exact commands. sudo is old, audited, and logs every use.
5. Delegated authority never exceeds the delegator's: a manager can only give what it holds.
6. Nothing runs as root or as you that an agent can steer.

## The meld: Paperclip + accounts + ctx

```
 you (Mac, phone) ──Tailscale──> paperclip.service  (user `paperclip`, authenticated mode, distro Postgres)
                                   │  per agent: SSH environment  nng-alpha@127.0.0.1  (key restricted to localhost)
                                   ▼
            agent accounts (ctx-agents)    nng-pm  nng-alpha  nng-checker  mail-drafter ...
            homes 700 · spaces = groups · user-<uid>.slice limits · nftables per uid · gpu group · quota
                                   │
   admin path:  sudo ctxos <verb>   (you: everything · PMs: their project's namespace, attenuated)
   service accounts: mailroom (Proton Bridge, sends approved mail) · merger (only writer of main)
   ctx: installed for everyone, owner = chuck (human only); agents use it when its extras pay
```

- **Paperclip knows accounts only as environments.** The agent "nng-alpha" has the environment `nng-alpha@127.0.0.1`. That's the whole coupling. No fork: per-agent accounts work on stock Paperclip (RESEARCH.md, experiment). agy: Paperclip 2026.1214.0 already ships `antigravity_runtime` (Google subscription or API key, set up with `paperclipai runtime setup antigravity`), so no port is needed unless it fails inside an SSH environment. Not yet tested.
- **SSH vs a "Unix login".** These are the same thing in the end. sshd checks the key, then forks, `setuid`s to `nng-alpha` and runs the command, just as `su` or ctx's helper would. The kernel enforces the uid afterwards either way. SSH is only the transport Paperclip already speaks. It means Paperclip holds one key per agent: Paperclip can act as any agent, but can't grant anything or become you or root. That is the right trust level for a dispatcher. Hardening: `restrict,from="127.0.0.1"` on each key, `AllowGroups ctx-agents` plus your own account in sshd. The connection is loopback: it stays inside the kernel and never touches the wifi or Tailscale. An nftables rule lets only the `paperclip` uid reach port 22 on `lo`, so agents can't SSH into each other.
- **Admin goes through `ctxos`, not through Paperclip.** Paperclip never calls ctx or sudo. To hire, a PM runs `userv root hire nng-beta --space nng --like nng-alpha` inside its own account, or asks through Paperclip's hire flow, whose `ctxos-lifecycle` plugin runs ctxos at the `preparing` phase. ctxos checks the PM's scope, makes the account and its SSH key, registers the Paperclip environment and agent through the API with a token only root can read, and writes `/etc/ctxos/agents.d/nng-beta.toml`. Anything outside the PM's scope becomes a Paperclip approval card for you.
- **Attenuation, the Unix way.**
  - A PM reaches root only through userv services (`hire`, `grant`, `fire`), each a fixed-argument root wrapper that reads the kernel-verified caller and refuses names outside the caller's namespace. Never a sudo rule with argument wildcards: in the VM, `useradd nng-*` let a PM create a user in the `sudo` group.
  - ctxos grants a path to a new agent only if the PM itself can reach it: it asks the OS as the PM (`sudo -u nng-pm test -w <path>`).
  - Space membership uses Unix group administrators (`gpasswd -A nng-pm ctx-space-nng`), which Debian has had forever.
  - A hijacked PM can only create agents weaker than itself, inside its own project.
- **ctx's role.** Optional per agent, as you said. On CTXOS its account features should sit on top of the same `/etc/ctxos` files and sudo path, not on a second root daemon, so there is one way to make an account. On the Mac, ctx and its helper stay as they are (after the AUDIT fixes).
- **What to keep from the agy fork:** "make sure the account exists before the run" becomes `ctxos apply` at hire time, and "project to space" becomes the `nng-` namespace. Everything else goes.

## Administering accounts with plain Unix

| Want | Tool |
|---|---|
| Make / remove | `useradd -m -U -G ctx-agents`, `userdel` (home moved to an archive, never deleted outright) |
| Turn off / on | `usermod -L -e 1` + `loginctl terminate-user` (processes end, login refused, files kept) / `usermod -U -e ''` |
| Shared folders | a group per space, setgid 2770 folder, default ACLs (ctx's model) |
| Grant one path | `setfacl`, run as the file's owner, never as root (AUDIT finding 1) |
| sudo for one agent | `/etc/sudoers.d/ctxos-<agent>` naming exact commands, checked with `visudo -cf` before install |
| Memory, CPU, processes | systemd drop-in for `user-<uid>.slice` (`MemoryMax`, `CPUWeight`, `TasksMax`); it covers every process of the account, including those started over SSH |
| Disk | ext4 quotas on `/mnt/fast` (`setquota`) |
| Network | nftables `meta skuid <uid>` rules: default deny, then allowlists per agent (model APIs, package mirrors, GitHub) |
| GPUs | `gpu` group; NVIDIA `DeviceFileMode=0660`, `DeviceFileGID=gpu` |
| Who did what | sudo log + journald; `auditd` watches on secrets folders; ctx recording for agents that use it |

`ctxos explain CTX-12`: issue, assignee, environment, account, then for that account its groups and spaces, ACL grants, sudo rules (`sudo -l -U`), slice limits, quota, nftables rules, GPU access and Paperclip budget.

## The image (the "OS")

- **How it's built.** A preseeded Debian 13 installer ISO, built with Debian's own tooling (simple-cdd / debian-cd), plus a `ctxos` .deb that holds everything that's ours: config, systemd units, nftables rules, udev and modprobe files, sudoers templates, the `ctxos` tool, the Paperclip unit. The ISO only partitions, installs packages and adds the .deb. The same .deb installs on a cloud VM with `apt install`, so scaling out doesn't need ISOs. The installer route fits because it can install onto one disk and leave `/mnt/fast` alone. Image builders like mkosi write whole disks. Neither tool has been tried here yet.
- **slopslinger's hardware and what each part needs.**
  - i7-7700K, Z270, 62 GB: `intel-microcode`; CPU governor (performance or schedutil); zram.
  - 2x Quadro RTX 6000 (TU102, Turing): NVIDIA driver (Turing is supported by the open kernel modules), persistence daemon, device mode/group as above, CUDA toolkit pinned.
  - Intel 600P 256 GB (`nvme1n1`): the system disk, reinstalled.
  - WD SN750 500 GB (`nvme0n1`, `/mnt/fast`): kept and mounted.
  - Intel 3168NGW wifi (`iwlwifi`, `firmware-iwlwifi`).
  - Realtek 0bda:c811 USB wifi: kernel `rtw88` driver, not verified on this box.
  - Intel I219-V ethernet (`e1000e`, currently down).
  - No desktop.
- **Baked in:** sshd (hardened), Tailscale (joins with an auth key on first boot), nftables, NVIDIA, Debian's PostgreSQL, Node at the version Paperclip needs, Paperclip from a pinned npm release in `/opt/paperclip` running as `paperclip` with `--bind tailnet` in authenticated mode, ctx, the agent harnesses machine-wide, and `ctxos`.
- **Before reinstalling:** you copy what you want to keep to `/mnt/fast` and back afterwards (the reinstall doubles as a cleanup). `/home/chuck/autostep-workspace` (7,726 files in the AutoStep window, 21 GB) must be among them. Test the ISO in QEMU before touching the real disk (a VM only for testing the image). You have a monitor and keyboard for recovery.

## Approval queue, checker, merge gate

Unchanged from draft 1 and agreed: approval only for new work and for outward or irreversible actions; one phone-screen card; 06:00 and 18:30 digests through a notifier routine. Separate checker issue in its own account, with checks written in advance, a clean export of the code and failures reported as behaviour. `merger` is the only account that can write main. Outward actions go through `mailroom`, which holds the credentials and sends only approved items.

## Ideas: managing workers who hibernate, read fast and forget

You can't read everything they produce, so trust has to be measured and spent the way an auditor does it, not earned by reading.

1. **Audit sampling instead of review.** Read two random closed tickets a day, deeply, and nothing else. Track each agent's error rate on the sample with a confidence interval, and sample more from agents whose rate is high or unknown. This is how financial auditors trust thousands of transactions they never read.
2. **Calibration as the trust score.** Each worker states its confidence that its ticket will pass the checker. Score it (Brier) against what the checker and your samples find. Well-calibrated agents get auto-approval below a risk threshold. Badly calibrated ones get read. You learn which agent's "done" means done.
3. **A second opinion only where the stakes earn it.** Most tickets get one worker. Tickets marked high-stakes get two or three independent attempts or reviews from different models or very different system prompts (clones of one snapshot would mostly agree with each other, which says nothing), and disagreement goes to you.
4. **Amnesia as an org design tool.** Your point about humans knowing too much goes further: every handoff can be made context-free, so the only memory the org has is what's written down. The checker's pass rate then measures how complete the documentation is. Teams can be designed by what each role must *not* know (the checker can't see the diff; the drafter can't see the inbox). Conway's law, used on purpose.
5. **Tripwires, from existing tools.** Decoy credentials and `auditd` watches where no agent should look, using an existing canary-token tool rather than our own. Permissions say what an agent can't do; tripwires say what it tried.
6. **Budgets as a market.** Give each PM a token budget and let it buy work from cheaper or pricier agents. Its own spend becomes the signal of how hard it thinks the work is. Mention only; probably not worth building early.

## Phases

0. **Make today's box safe, no reinstall** (yours to approve; nothing done yet). Close the root shell in tmux `240`. Stop the agy-built helper (or rebuild it from a reviewed commit). Stop the forked Paperclip (zero companies, nothing to lose). Keep the fork as a patch file.
1. **Fix ctx** (public repo, PR): ACL changes as the file's owner, descriptor-based walk, a race test; lock and unlock an account; `ctx` working through `/etc/ctxos` on Linux.
2. **Build the image** in a VM: ISO + `ctxos` .deb, then `ctxos apply`/`explain` and the Paperclip service. Back up `/home` (AutoStep first). Reinstall slopslinger.
3. **One harmless end-to-end agent** (for example a housekeeping agent that reports disk use) through the full loop: hire by a PM, card, run, checker, merge gate, digest.
4. **Inhabitants:** the email agent (Proton Bridge for Linux in `mailroom`, drafts by a drafter account, sending only on approval), then neural-net-gen.

## Open questions

1. The email agent leaves the Mac, which ends Proton Bridge's dependence on the Mac being awake, but its drafts-log and skills live in `/Users/email-agent` today and need moving.

## Example workload: reuse-first research (v1, 2026-12-15)

Charles's strategy, written down as a first version to improve, and an example of the kind of work CTXOS should run.

**Idea.** Input tokens are cheap and output tokens are expensive. Instead of one agent researching in series and then vibe-coding a component (or "vibe installing" it), fan out one agent per need. Each agent clones up to ~10 existing projects, reads their code (cheap input), tries the best few in a sandbox, and writes a short verdict: adopt, adapt, steal ideas or skip. Reuse amortizes the work already in those repos, and parallelism cuts wall-clock time.

**What ran.** 12 Sonnet agents with one shared brief (scratchpad `research/BRIEF.md`): image building, accounts, egress, audit, sandboxes, orchestrators, merge gate, phone notifications, Paperclip plugins, GPU, mail, token sources. Code was cloned on the Mac only for reading, and run only in the shared Lima VM. Total about 1.1M subagent tokens, roughly 2 to 15 minutes per agent. Results are in RESEARCH.md.

**Observed, not proven.**
- Hands-on runs found things reading alone would likely have missed: a wildcard sudoers rule that gives root, a git setting that lets a worker overwrite main, CDN IPs leaking through a domain allowlist, Paperclip's installer refusing umask 002.
- There was no control (one agent working in series, or vibe-coding the same parts), so the claims "cheaper" and "better" are untested.

**Weaknesses seen in v1.**
- One shared VM with 6 GB RAM: agents had to tiptoe around each other, one ran out of disk mid-build, and the orchestrator agent ran candidates one at a time.
- Some agents ran in the same tool shell and serialized on it.
- Reports are self-graded; "verified" claims weren't checked by a second agent.
- Agents on the same model share blind spots; two agents gave conflicting NVIDIA driver advice, which only the synthesis step caught.
- The brief was written by the orchestrating agent, so its framing biased every verdict.

**Ideas for v2.**
- One throwaway VM or account per agent; on CTXOS that's just an agent account with a quota.
- A blind checker per report that re-runs its "verified" claims.
- Mix models across agents.
- Run a control on one topic to measure the token and quality difference.
- Keep clones and reports in a shared space so later projects reuse them instead of re-researching.
