# CTXOS: thoughts and a proposed plan (draft, 2026-12-15)

Evidence is in [RESEARCH.md](RESEARCH.md). This file is the opinion: where your ideas hold up, where they don't, and a plan that can be cut at any phase and still leave something useful.

## Verdict

The goal is right and you're closer to it than you think. The parts that exist are Paperclip (tickets, approvals, budgets, review stages), ctx (accounts, spaces, grants, limits, recording) and stock Debian (users, groups, ACLs, systemd, nftables, quotas). CTXOS should be the glue between them plus an opinionated configuration, not a distro and not another orchestrator. Most of the remaining work is policy and the morning queue, not code.

The biggest risk is the one in your own history: nine orchestrator attempts in eleven months, and in March you decided to use Paperclip instead of maintaining Orgestra. Then the December 13 session started forking Paperclip's core anyway. If CTXOS turns into a tenth control plane, it will go the same way. Count it a success when your real projects close tickets while you're at work, not when features ship.

## Your thoughts, one by one

**"We need an entire OS."** Half right. The OS features you want (accounts, groups, file modes, ACLs, sudo, cgroups, per-user firewall rules, disk quotas, audit) are all in stock Debian, and the experiment shows they compose with Paperclip unchanged. A customized distro or kernel adds maintenance with nothing to show for it. "CTXOS" should be an install script and one declarative file (agents, spaces, grants, limits, egress, GPU access, budgets) that a reconciler applies to a stock Debian box. Then "scale to the cloud" means running the same script on another Debian VM. The part that really is an OS idea: the org chart *is* `/etc`. Every grant is a file permission you can read with `ls -l`.

**"Start with Debian, optimize it for my computer."** Keep the Debian 13 already on slopslinger and don't reinstall. It's remote, wifi-only, and lost its network on 12-08; a reinstall from Colorado could leave it unreachable. The real tuning items are boring and worth doing: GPU devices are 0666 today, so any account can take both cards (set NVIDIA's `DeviceFileMode`/`DeviceFileGID` and grant GPUs by group); `/` has 5 GB free, so homes, spaces and Paperclip go on `/mnt/fast` (ctx's helper.toml already does this); install `nftables` and `quota`.

**"CTX is optional."** For the GUI, yes. For the system, no. ctx is the only piece that makes and removes accounts, manages spaces, grants paths, limits memory, and records what each account ran, and it already runs on Linux with CI. Without it you'd hand-write useradd/setfacl scripts that drift. Treat ctx as CTXOS's account layer and keep it generic: it shouldn't learn what a Paperclip ticket is.

**"Paperclip is only for software."** Its README says otherwise ("research, operations, content", "customer support, social, reports"), and routines, approvals and budgets aren't code-specific. Its tooling leans toward code (worktrees, PR review bots), and that's fine. The real gaps are the two you named: all local agents share one OS user, and reviewers see the whole thread.

**"Hiccup Paperclip to CTX" (the fork).** Drop the `ctx-integration` fork. Paperclip landed 37 to 76 commits a day on main from 12-09 to 12-12; 22 changed core files would conflict within a week. Per-agent accounts work through SSH environments (`alpha@127.0.0.1`) with no Paperclip change, and an agy adapter can be an adapter plugin. The integration CTXOS needs lives outside Paperclip: making the account and its SSH key when an agent is hired, and explaining a ticket's permissions (below).

**"A project manager per project that partitions accounts, sets token limits and assigns tickets."** Partly. Assigning tickets: yes, Paperclip's manager agents do that. Making accounts and changing permissions: no. That is root's job, and ctx's helper deliberately serves only you. An agent that can widen permissions is the escalation path the whole design exists to close. Make the PM *propose* org changes as an approval card ("hire `gamma` in spaces research+gpu, egress web, $20/month"). When you approve it, a small runner executes the exact ctx sentences as you. That matches your 11-12 decision (no built-in manager agent; administration is a grant), and it puts org changes in the twice-daily queue where they belong. Also keep the hierarchy shallow: Paperclip caps agent nesting at two levels, and Gas Town fell apart under its own management layers. One cross-project "chief of staff" you talk to, plus a PM only for projects with three or more active workers.

**"Shared hard drive, most agents can't see most of it."** Already ctx spaces: group `ctx-space-<n>`, 2770 folder, default ACLs. Put `/mnt/fast/spaces/<project>` per project, with read-only spaces for `models` and `datasets`. Add per-account disk quotas on `/mnt/fast`, because one runaway agent filling the SSD is the likeliest outage on that box.

**"For any ticket, show which agent does it, what it can see, its groups and folders, binaries and sudo."** Good, cheap, and nothing like it exists. `ctxos explain CTX-12`: issue to assignee to environment to Unix account, then `ctx show agent as json` (spaces, grants, limits), `sudo -l -U <acct>`, the account's nftables rules, GPU group, quota, and its Paperclip budget. On binaries: a Unix account can run anything that's world-executable, so "what it can run" really means "what it can reach and change". Make that the claim: the list is no sudo, no other homes, these spaces, this egress, these GPUs.

**"Approve, deny or ask for changes every morning and evening."** Right cadence, and it matches your schedule (sleep 23:00 to 06:00, work 07:30 to 18:00). The danger is volume. Ten agents can produce eighty cards a night, and your own history shows long plans getting approved unread ("difficult for me to parse the entire thing"). Rules for the queue:
- Approval at two points only: new work (a ticket or plan entering a project) and outward or irreversible actions (send, post, publish, push to a public repo, spend money, change OS permissions). Everything else runs under budget with no card.
- One card fits a phone screen: what, why, cost so far and expected, what it touches, reversibility, one link to detail. Actions are approve, deny, or a free-text change request, which Paperclip already has.
- Push at 06:00 and 18:30, because Paperclip has no push of its own. The docs' recipe (a routine plus a notifier that posts a digest) works; deliver to wherever your phone notifies you.
- Reach the board from the phone over Tailscale in Paperclip's `authenticated` mode. `local_trusted` gives board access to the server's own Unix user, so Paperclip runs as a dedicated `paperclip` account that no agent and no human shell uses.

**"A follow-up checker ticket that can't see how the work was done; if it fails, no commit."** The best idea in the list, with prior art (StrongDM's holdout scenarios) and your own (the claim checker, blind session review, agy auditing Claude). Four changes make it work:
1. Write the acceptance checks *before* the work, at ticket creation, and keep them where the doer can't read them (a space only PM and checker share). Checks written after the work are reverse-engineered from the result.
2. Blindness comes from Unix accounts, not prompts. The checker's account can't read the doer's home, worktree, transcripts or the Paperclip thread. That means a separate Paperclip issue (review stages show the thread), and a clean export of the candidate commit with no branch history (`git archive`), plus the project's docs. Your "can't benefit from what's not written down" then holds by construction.
3. Failures go back as behaviour, not as the check text: "the report fails when the input has no rows", not the hidden scenario. Otherwise the doer learns the holdout and teaches to the test.
4. "No commit" is enforced by git, not by trust. Workers push branches only; a `merger` account owns the write path to main and merges a commit only when it has a recorded checker pass for that hash. Locally that's a bare repo with a pre-receive hook; on GitHub it's a required status check posted by the checker account.
Use a different model family for the checker (agy checking Claude and the reverse), which your token budget favours anyway. Outside code, the checker becomes a fact check against sources (research) or a check against brand and claims (marketing), and outward sending still waits for your card.

**"Token limits per agent."** Paperclip budgets dollars from usage it records, and subscription fees don't count. Hard caps need API keys with provider- or proxy-side limits. Subscriptions are cheap but have no per-agent cap and unverified terms for this use (RESEARCH.md). This is your call; see Forks.

**"Works on slopslinger, scales to the cloud."** With SSH environments, a worker is any Unix account on any machine Paperclip can reach over Tailscale: slopslinger accounts for GPU work, ctx accounts on the Mac for agents that need the context hub (mr-econ and biblionaut stay on the Mac, as decided), a cheap cloud VM for overflow. No new code. The control plane's uptime matters more than its location: slopslinger's wifi dropped on 12-08. Start there and move Paperclip to a small always-on box only if outages cost you a morning.

## Proposed architecture

```
            phone (Tailscale) ── 06:00 / 18:30 digest ──┐
                                                        ▼
   ┌──────────────── Paperclip (pinned version, account `paperclip`, authenticated mode) ───────────────┐
   │ companies = your projects · agents · issues · approvals · budgets · routines · notifier routine     │
   └───────┬──────────────────────────────┬──────────────────────────────┬──────────────────────────────┘
           │ SSH env per agent            │ SSH env per agent            │ SSH env per agent
           ▼                              ▼                              ▼
   slopslinger accounts             Mac accounts (ctx)             cloud VM accounts
   alpha, beta… (ctx-made)          mr-econ, biblionaut…           overflow
   own home 700, spaces, quota,     context hub stays here
   egress rules, GPU group
           │
   ctxos reconciler: ctxos.toml ──► ctx sentences (accounts, spaces, grants, limits)
                                    + nftables per uid, GPU group, quotas, SSH keys, Paperclip environments
   merger account: only path to main; requires checker pass per commit
   mailroom account: holds outward credentials (SMTP, social, gh for public repos); sends only approved items
```

Outward credentials never live in a worker's account. Workers drop items into an outbox space; the `mailroom` account sends only what has an approval. A compromised or confused worker then can't send anything, because it doesn't have the credential. This is the main thing Unix accounts give that Paperclip can't.

## Plan

Each phase ends with something you use. Stop at any phase if it isn't paying off.

**Phase 0: decide the forks (below).** One sitting.

**Phase 1: one real project on slopslinger, three accounts, no new code (about a day of agent work).** Pilot: `neural-net-gen`, which already runs a twice-daily loop in one weeks-long session you questioned on 12-13. Steps: pin Paperclip (npm release, not the fork) as account `paperclip` on `/mnt/fast`, authenticated over Tailscale. `ctx make agent` for a worker, a checker and the PM, each logged into its own harness. Spaces `nng` (rw), `models` and `datasets` (ro), and a GPU group. SSH environments per agent, issues migrated from DAILY.md. Exit: a week of 06:00/18:30 reviews where you only touched the queue, with numbers for tickets closed, checker failures, $ or tokens per ticket, and minutes per review.

**Phase 2: the OS policy layer (`ctxos` script + `ctxos.toml`).** GPU device group, nftables egress per uid (default deny plus allowlists such as package mirrors, model APIs, GitHub), quotas on `/mnt/fast`, `authorized_keys` restricted to `from="127.0.0.1"` with `restrict`, Paperclip environments generated from the file. Exit: `ctxos apply` is idempotent, and `ctxos explain <ticket>` prints the account's full reach.

**Phase 3: the blind checker and the merge gate.** Hidden acceptance checks at ticket creation, the export-only checker account, the `merger` account and hook. Exit: a commit can't reach main without a pass, measured with one deliberately broken ticket.

**Phase 4: outward actions.** `mailroom` account and outbox space, approval cards with the exact text, sending as you. Exit: one email or one PR to someone else's repo sent this way.

**Phase 5: more projects, more machines.** Mac accounts as Paperclip environments, cloud overflow, cross-project chief of staff. Only after phases 1 to 3 have run for a few weeks.

Not planned: a custom distro or kernel, a Paperclip fork, a new ticket system, Slurm (you already ruled it out for two GPUs), Docker.

## Forks only you can decide

1. **Fork or no fork.** Recommendation: drop the uncommitted `ctx-integration` branch on slopslinger and go with SSH environments plus an agy adapter plugin. Keep the branch as a patch file in case.
2. **How agents pay for models.** (a) API keys per agent with hard caps (true per-agent limits, pay per token, Opus is expensive); (b) Claude subscription logins per account via the real `claude` CLI (cheap, no per-agent cap, terms unverified for automated multi-account use); (c) agy/Gemini for bulk and checking, Claude for the hard parts. Recommendation: (c) on top of (b) for Claude Code, with (a) for any non-Claude-Code harness, after reading Anthropic's current terms.
3. **Where the control plane lives.** slopslinger (free, flaky wifi) or a small always-on VM (a few dollars a month, but it holds your Paperclip secrets). Recommendation: slopslinger first.
4. **The pilot project.** Recommendation: `neural-net-gen`. Alternatives: ctx itself (good test of the checker and merge gate), or a non-code project such as research for one of your agents.
5. **Name.** "CTXOS" suggests a distro. If it's a script plus config on Debian, a name that doesn't promise an OS will set expectations better. Low stakes.
