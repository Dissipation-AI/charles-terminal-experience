# CTXOS research (2026-12-15)

What exists for running many autonomous agents with a human who signs off twice a day, what you have already built or tried, what your prompts keep asking for, and one experiment that settles the main technical question. The opinions and the plan are in [PLAN.md](PLAN.md).

## Short version

Paperclip already does most of the ticket side: org chart, budgets, approvals with approve / reject / request revision, review stages where the reviewer can't be the doer, routines on a cron. Its README positions it for research, operations and content as well as code. What it lacks is what you said: every local agent runs as the same OS user as the server, and a reviewer can't be kept from seeing how the work was done.

You don't need to fork Paperclip to get per-agent Unix accounts. Its SSH "environments" run the agent's harness as whatever user they log in as. Pointing one environment per agent at `alpha@127.0.0.1`, `beta@127.0.0.1` ran each agent as its own uid with its own 700 home and no access to the other's (experiment below). The uncommitted `ctx-integration` fork on slopslinger (22 changed files in Paperclip core) isn't needed.

ctx already implements the account half of "CTXOS" on Linux: accounts, spaces (groups + setgid folders + default ACLs), grants, memory/process limits, a root helper that only the owner can drive, session recording and blind review. It is not optional in this design; it is the provisioning layer. The GUI is optional.

## What you have already built or tried

| When | What | Where | Outcome |
|---|---|---|---|
| 2026-02 | OpenClaw on slopslinger | `~chuck/openclaw` (59 prompts) | Docker + local vLLM setup friction; dropped |
| 2026-02 | Agent Zero, then `agent-one` (Agent Zero with OpenClaw-style memory in md files) | `~chuck/agent-zero-0.9.8.2`, `~chuck/agent-one` | Docker plumbing; dropped |
| 2026-03 | Orgestra: org chart of humans + agents + drives, agents as k8s pods, NFS shared drives, permission edges, Discord gateway, payroll-style costs | `~/Workspaces/dissipationai/orgestra`, `~chuck/orgestra` (888 prompts) | 2026-03-29 after reading Paperclip: "they have definitely built the functionality of my vision here. I think I will start using this system over my own... I would much rather deal with obese design than maintain the software myself." |
| 2026-07 | agent-offices: REST service that provisions an "office" dir, runs claude/agy in tmux, sandbox-exec, `.turn-complete` file protocol | `~/Workspaces/application-inator/agent-offices` | Used by job-app-agency (drafter + recruiter + claim checker loop) |
| 2026-08 | cataninator: GitHub Projects kanban shared by two people's agents, human-test PRs vs agent PRs, overnight runs | `~/Documents/cataninator` | Worked as a coordination surface; quality problems were in the code, not the board |
| 2026-10/11 | ctx agents: Seatbelt, then agents are accounts, spaces, limits, helper, Linux CI | this repo | Merged; live on the Mac; installed on slopslinger 2026-12-13 with no agents yet |
| 2026-12-01.. | weight-space project on slopslinger: one Claude session for weeks, DAILY.md, "I check in once or twice a day", agy audits Claude at 06:00 and 20:00 | `/mnt/fast/neural-net-gen` | Running; you asked on 12-13 whether one weeks-long session is a bad idea |
| 2026-12-13 | agy on slopslinger (tmux `113`): ctx reinstalled from a modified tree (515 uncommitted lines, including the root helper), Paperclip source checkout on branch `ctx-integration` with uncommitted `ctx-execution.ts` and an antigravity adapter | `/mnt/fast/paperclip`, `~/ctx-bench/repo/ctx` | Paperclip started 2026-12-13 12:02 as a child of that agy process; zero companies, nothing run, only hourly DB backups. Reviewed in AUDIT.md: don't run it |
| 2026-12-15 | CTXOS | `ctx-os/` | this |

Nine attempts at the orchestrator in eleven months. Hard problems take iterations, and each attempt left something: Orgestra's compartmentalization principle, agent-offices' file protocol, ctx's account model.

## What your prompts keep asking for

Sources: 2,028 unique prompts from Claude and agy on the Mac (accounts c, dev, email-agent, oracle; July to December) and 2,292 from slopslinger (January to December). By month on the Mac: Jul 86, Aug 317, Sep 105, Oct 751, Nov 604, Dec 165 (to the 15th). 78 distinct folders. Rough keyword counts on the Mac set: agy/Gemini delegation 123, tokens/limits 97, permissions/sandbox friction 77, "slop"/don't lower the bar 65, slopslinger 39, another agent/kanban 39, walking away/bed/gym 35, approve/sign off 24.

Recurring ideas, with the closest quote:

1. Walk away and come back to results. "im walking away, run experiments all night on agy"; "I check in once or twice a day, and you go off and try to accomplish these... goals" (slopslinger, 12-03); "I usually sleep from 11 p.m. to 6 a.m., And they usually work from around 7:30 am to 6" (agy, 12-13).
2. One ticket, one fresh worker session, checked by someone else. "I definitely agree on the one ticket equals one worker session idea, and I want this to be tracked in Git and then tested and verified and reviewed by a different agent in a different process, maybe even a different model" (agy, 12-13). Earlier forms: the job-app claim checker ("Claim ... is embellished. Remove it or weaken it to exactly what the sources support"), "dispatch adversarial subagents... most should not find a bug, if they are not lying" (10-11), blind session review in ctx (12-05), agy auditing Claude for sabotage (12-13).
3. Cross-model checking and cheap bulk labor. agy/Gemini for bulk and for checking Claude, Claude for the hard part; "ignore the claude report that's already in here. That's going to be tainted by Claude" (agy, 12-13).
4. Compartmentalized specialists. Orgestra: "You would not want your secretary being your software developer and your head of marketing"; ctx: "the principal is the agent, not the program"; "private spaces, and collaborative spaces... agents would be added to spaces (groups) as needed" (11-12).
5. Use the OS, don't reinvent it. Accounts and ACLs over Seatbelt (11-12), cron/launchd over harness schedulers (12-05), "no Docker... a well-designed workspace" (12-13), Slurm skipped for two GPUs (12-13).
6. Approval of exact outward text. PRs to other repos: "let me sign off on each one before they're sent... modify the exact text" (10-07); emails drafted, you send; "I want to sign off on exactly what's being sent via my GitHub" (10-07).
7. Big plans you can't parse. "difficult for me to parse the entire thing, so here exactly what im approving" (sys-admin, 10-01). The approval format is a real problem, not a detail.
8. Don't make me a meat proxy. "i dont think i should be being a meat proxy for these tests. you should be able to fully orchestrate everything" (10-25).
9. Token scarcity drives architecture. Claude limits run out (12-13 "out of tokens until monday"), Gemini is plentiful, smaller sessions to cut input tokens (12-13).
10. Auditable enough to recreate the work and read the human's intent (12-05 ctx vision).
11. Not overfit to you: ctx "is still supposed to be super generalizable" (12-05).

Raw extraction (not committed; it includes email-agent prompts): `/private/tmp/claude-501/s/921397939599/scratchpad/prompts.md` and `.../sl_prompts.md`. The scratchpad may be cleared on reboot; the extraction script is `.../prompts.py` and takes a minute to rerun.

## The landscape (December 2026)

| Project | What it is | Human sign-off | Agent isolation | Status |
|---|---|---|---|---|
| [Paperclip](https://github.com/paperclipai/paperclip) | Org chart, goals, issues, budgets, routines, adapters for Claude Code, Codex, Gemini CLI, Cursor, OpenCode, pi, Hermes, OpenClaw, process, http | Approvals (hire, strategy, budget override, board), review/approval stages per issue, Decisions inbox, Blocked inbox | Same OS user in local mode; optional git worktrees; SSH, Kubernetes (non-root pod), boxd/exe.dev microVMs, Daytona, Modal, Cloudflare | MIT, ~122k stars, npm `paperclipai` 2026.1214.0 published 2026-12-16 UTC; 37 to 76 commits a day on main (12-09 to 12-12) |
| [Gas Town / Gas City](https://simonwillison.net/2026/Aug/4/steve-yegge/) | Mayor agent dispatching polecat workers in git worktrees; Beads issue tracker | Overseer talks to the Mayor | Worktrees | Yegge says Gas Town "burned down" (Aug 2026); Gas City is the SDK rewrite |
| [Vibe Kanban](https://openorchestrators.org/) | Kanban for parallel coding agents | Card moves | Worktrees | Company shut down April 2026; community-maintained |
| [Multica](https://github.com/Agent-Analytics/awesome-multi-agent-orchestrators) | Issue board where agents take tickets | Board | Not documented | Source-available, commercial license for hosting |
| [Claude Code agent teams](https://code.claude.com/docs/en/agent-teams) | Lead + teammates inside Claude Code | In-session | Same user | Experimental flag |
| [Claude Managed Agents](https://claude.com/blog/claude-managed-agents) | Hosted harness + sandboxes; multi-agent research preview | Webhooks, your code | Anthropic sandboxes | API product, pay per token |
| [OpenClaw](https://www.thoughtworks.com/radar/tools/openclaw) | Always-on personal assistant over chat apps | Exec approvals | Optional sandbox; history of CVEs and malicious skills | Widely used, widely criticized |
| OpenAI Symphony | A language-agnostic spec for orchestrating agents from a tracker ([summary](https://duocodetech.com/blog/agent-team-orchestration)) | Spec only | Spec only | Not verified beyond the summary |
| [AaaU](https://github.com/agentaau/aaau) | PTY bridge that runs each agent as its own Linux user, cgroups via systemd | None | Unix users | Small, Linux only, server runs as root |
| [Vercel Sandbox multi-agent](https://vercel.com/docs/sandbox/concepts/multi-agent) | One Linux user per agent in a sandbox VM, setgid shared folders per group | None | Unix users + groups | Product feature; same model as ctx spaces |
| [Sandlock](https://arxiv.org/html/2605.26298) | Unprivileged Landlock + seccomp confinement with egress allowlists and copy-on-write commits | None | Landlock/seccomp, no users | Research prototype |
| Alibaba agent Linux image, SUSE SLES 16 agentic framework ([overview](https://wavect.io/blog/linux-for-ai-agents/)) | Vendor "agentic OS" images | n/a | Varies | Marketing-level; no per-agent account model found |
| [StrongDM software factory](https://simonwillison.net/2026/feb/7/software-factory/) | Agents write code; end-to-end "scenarios" kept outside the repo as a holdout the coding agents never see; twins of third-party services | Satisfaction metric over scenarios | Holdout by location | Described publicly Feb 2026; closest prior art to your blind checker |

### Second pass: alternatives to Paperclip (from three directories, 2026-12-15)

Read from [awesome-agent-orchestrators](https://github.com/andyrewlee/awesome-agent-orchestrators), [awesome-multi-agent-orchestrators](https://github.com/Agent-Analytics/awesome-multi-agent-orchestrators) and [openorchestrators.org](https://openorchestrators.org/). These are directory descriptions; none was installed or tried. Stars as listed by openorchestrators, undated.

Closest to Paperclip (tickets + human gate + self-hosted + several harnesses):
- [Rudder](https://github.com/Undertone0809/rudder) (Apache-2.0): goals, issues, runs, review gates, budgets, memory; Claude Code, Codex, Cursor, OpenClaw, Bash, HTTP agents. The most Paperclip-shaped.
- [Agent Swarm](https://github.com/desplega-ai/agent-swarm) (MIT, 1.1k): Claude Code, Codex, pi-mono, Devin, Claude Managed Agents, opencode; review gates; Docker workers that run non-root without passwordless sudo; intake from Slack, email, WhatsApp.
- [Aixle Flow](https://github.com/AixleHQ/flow) (Apache-2.0): Kanban where each card starts a durable Temporal workflow; container per step; drives Antigravity CLI among others; code only.
- [Kraft](https://github.com/itsOmidKarami/kraft) (Apache-2.0, 16): human approves spec, plan and final review from web, phone or CLI; Antigravity supported; worktrees.
- [Worklyn](https://github.com/worklyn-ai/worklyn) (Apache-2.0): registered worker machines, nothing merges until a person accepts (app or Telegram).
- [SwarmClaw](https://github.com/swarmclawai/swarmclaw) (MIT, 715): ordered review/approval/verification stages that block completion; general work.
- [Taskdesk](https://github.com/taskdeskdev/taskdesk) (MIT): decision cards on web, desktop and phone; Antigravity, OpenRouter, Ollama.
- [Fusion](https://github.com/Runfusion/Fusion) (MIT, 1.4k): plan/review/execute gates, destructive actions always wait for a human, multi-node with Postgres.
- [Multica](https://github.com/multica-ai/multica) (source-available, 58.2k): issue board with a review column; commercial license for hosting.

Non-coding leaning: [Kortix CompanyOS](https://github.com/kortix-ai/CompanyOS) (Elastic-2.0, 20.8k; Allow/Ask/Block per connector action, a cloud computer per session), [Rakazo](https://github.com/elie222/rakazo) (Apache-2.0, 10k), [AgenticOS](https://github.com/vstorm-co/agenticos) (Apache-2.0; budgets, approval rules, audit log), [Agentlas OS](https://github.com/agentlas-ai/Agentlas-OS) (Apache-2.0, 1.4k; a separate verifier must accept each execution receipt).

The two you named: [Orca](https://github.com/stablyai/orca) (MIT) is a desktop workspace for coding CLIs with worktrees and decision gates. [Herder](https://github.com/minhuw/skills) is a plugin that turns an objective into a plan graph and runs six-round implement/review loops with an independent judge, natively or on an Orca runtime. [Herd](https://pkg.go.dev/github.com/herd-os/herd) (Apache-2.0, v0.8.30 July 2026) is a different, GitHub-native one that splits a feature into tasks on self-hosted runners and opens one PR.

Per-agent Unix accounts: [Coterie](https://github.com/ASIXicle/Coterie) (Apache-2.0, 0 stars, Claude Code only), [sucoder](https://github.com/ligon/sucoder) (one shared agent account), [agent-as-unix-user](https://pypi.org/project/agent-as-unix-user/), [AaaU](https://github.com/agentaau/aaau), Clay's Linux mode (each Clay user a real Linux account).

Dead or gone proprietary: Crewlet, Flowise (archived Aug 2026), humanlayer (deprecated for a rebuild), Open Swarm (source removed), Vibe Kanban's company.

Verdict: nothing listed beats Paperclip's breadth (adapters, budgets, approvals, routines, review stages) or maturity, and none pairs tickets with per-agent OS accounts. Worth a look if Paperclip disappoints: Agent Swarm (non-root workers and pi support) and Rudder (same shape, smaller). Ideas worth taking: Aixle Flow's durable workflow per card, Agentlas's verifier-accepts-receipt, Kortix's Allow/Ask/Block per outward action.

Nothing found combines a ticket system with OS-account isolation per agent. The closest pieces are Paperclip for tickets and ctx/AaaU/Vercel for users, and the experiment below joins the first two without code.

## Paperclip in detail

From its docs (pages listed in Sources) and the 2026.1214.0 package.

- Model: companies hold goals, projects, issues (atomic checkout, blockers, comments, documents, attachments, labels), agents (role, title, reporting line, permissions, budget), routines (cron/webhook/manual, each fire makes a task). Agents may nest tasks at most two levels; cycles are refused.
- Approvals: Approve, Reject, Request revision, with comments the agent reads on its next wake. Hire Agent, CEO Strategy, Budget Override, Board Approval. The CEO can't start tasks until its strategy is approved.
- Review stages per issue (`executionPolicy`): ordered review/approval stages; on "done" the issue goes to the reviewer; "The runtime picks one to act, excluding the original executor to prevent self-review." A human user can be a required approver. After 3 agent-initiated change rounds (configurable 1 to 50) it escalates to the responsible human. Not documented: hiding the doer's comments or run logs from the reviewer.
- Budgets: dollars, not tokens, per company (monthly), agent (monthly), project (lifetime). 80% warns, 100% pauses that scope. Based on usage Paperclip records, so not a provider-side cap. "Subscription fees are tracked separately and do not count against budgets."
- Notifications: no push. The docs' recipe is a routine running every minute with a notifier agent that polls pending approvals and posts to Slack/Discord webhooks.
- Secrets: encrypted local store or AWS Secrets Manager; injected as plaintext env into the run; output redaction is "protection against accidents, not a security boundary".
- Plugins: npm packages with a worker; `onAgentLifecycle` (preparing, verifying, ...) can hold an agent's work until a step finishes; environment-driver plugins; UI slots. Adapter plugins install with `POST /api/adapters/install`, so an agy adapter doesn't need a fork.
- Deployment: `local_trusted` (default, loopback, no login), `authenticated` private (Tailscale/LAN) or public. Embedded Postgres or your own.
- Defaults seen in the package: the Claude adapter runs `claude --print --output-format stream-json --verbose --dangerously-skip-permissions --model claude-opus-5-5 --mcp-config <paperclip MCP with a run JWT>`. Heartbeat timer is 30 s. A newer "Paperclip Runner" (native, ACP-based) is the default for some adapters and refuses a custom `command`; `"runner":"legacy"` plus `"engine":"cli"` gets the plain CLI.
- Size: the server plus embedded Postgres used 1.8 GB RSS idle in the VM; the npx cache was 2.6 GB.

## Experiment: per-agent Unix users under unmodified Paperclip

Goal: find out whether stock Paperclip can run each agent as its own Unix account, with no fork.

Setup: Lima VM `ctx-linux` (Ubuntu 24.04, arm64, 6 GB), Node 24.24.0, `npx paperclipai@latest onboard --yes --run` (2026.1214.0, `local_trusted`, server user `c.guest`). Accounts `alpha` and `beta` made with `useradd -m -U`, homes 700, one SSH key in each `authorized_keys`. A stub `claude` (in `/usr/local/bin`) answers `--version`, logs `id`, the working folder, its arguments and whether it can list the other home, and prints a minimal stream-json result containing "hello". API calls: enable the `enableEnvironments` experimental flag, create a company, create one SSH environment per account (`host 127.0.0.1`, `username alpha`, `remoteWorkspacePath /home/alpha/work`, the private key, known_hosts, `useHostAuth: true`), create agents with `adapterType claude_local`, `adapterConfig {"engine":"cli","command":"claude"}`, `runner "legacy"`, `defaultEnvironmentId` set, and one issue assigned to each.

Results:

- Verification and runs executed over SSH as the account: `id: uid=1000(alpha)`, `pwd: /home/alpha/work/.paperclip-runtime/runs/<run>/workspace`, `ls /home/beta: Permission denied`; the same for beta the other way round. Both agents reached `idle / ready`, and runs started from the issues.
- Each run writes its Paperclip MCP config into the agent's own workspace, including a bearer JWT valid for 48 hours and scoped to that agent and run. It sits inside the 700 home, so other agents can't read it.
- The board is tied to the server's Unix user. As `alpha`: listing issues gave 401, changing beta's issue gave 404, changing instance settings gave 403 "Board access required". The same list as the server user gave 200. So an agent account can't approve its own work through the local API. This only holds if no agent ever runs as the server's account.
- Paperclip's harness check needs the command to be literally `claude` and to answer a "Respond with hello." probe, and `useHostAuth` must be on for SSH (otherwise it asks for a Paperclip-managed AI account). `useHostAuth` matches the ctx rule that each agent account logs in its own harness.
- The stub can't speak Paperclip's protocol, so the issues stayed `in_progress` and were retried. A real logged-in `claude` per account is the next test.

Gotchas: the `process` adapter can't use SSH environments (only claude, codex, cursor, gemini, grok, kimi, opencode, pi and paperclip_runner can); the native runner rejects `command`; a PATCH to `adapterConfig` merges, so an old `command` stays until overwritten.

Reproduce: the VM still holds the state (`limactl start ctx-linux`, then `npx paperclipai@latest run` as c.guest). The API scripts used are in the scratchpad (`pc_setup.py`, `pc_env.py`, `pc_go.py`).

## Facts about the machines

- slopslinger: Debian 13 (trixie), kernel 6.12.69, systemd 257, 8 cores, 62 GB RAM, 2 x Quadro RTX 6000 24 GB (the RTX 2070 is gone), wifi only (`wlp4s0`; ethernet down), Tailscale 100.113.236.101 reachable from away. Disks: `/` 19 GB with 5.1 GB free, `/home` 202 GB with 30 GB free, `/mnt/fast` (500 GB WD NVMe) with 193 GB free. GPU device files are `crw-rw-rw-` (NVIDIA `DeviceFileMode 438` = 0666), so every account can use both GPUs. No `nft` or `quota` installed. ctx installed 2026-12-13 with homes in `/mnt/fast/ctx-agents` and spaces in `/mnt/fast/spaces`, no agents yet. Wifi outages happened on 2026-12-08.
- Mac: the context hub (transcripts, browser history, documents); mr-econ and biblionaut stay here by decision (2026-10-23).

## Claude subscriptions and third-party harnesses (not verified against Anthropic's own pages)

Press and blogs report that Anthropic enforces, since January 2026, that consumer OAuth (Pro/Max) works only in Claude Code and claude.ai; that from 2026-04-04 third-party harness use needs pay-as-you-go "extra usage"; and one recent page cites a 2026-11-12 policy prohibiting routing consumer logins through third-party harnesses or proxies ([The Register](https://www.theregister.com/software/2026/02/20/anthropic-clarifies-ban-on-third-party-tool-access-to-claude/5014546), [qcode.cc](https://qcode.cc/en/claude-pro-max-oauth-third-party-harness-ban-policy)). Paperclip's legacy CLI engine runs the real `claude` binary; its ACP runner goes through another layer. Which of those counts as a third-party harness under the current terms is unverified and should be read on Anthropic's site before relying on a subscription for agents.

## Sources

- Paperclip: [README](https://raw.githubusercontent.com/paperclipai/paperclip/HEAD/README.md), [ROADMAP](https://raw.githubusercontent.com/paperclipai/paperclip/HEAD/ROADMAP.md), docs: [approvals](https://docs.paperclip.ing/guides/day-to-day/approvals/), [costs](https://docs.paperclip.ing/guides/day-to-day/costs/), [adapters](https://docs.paperclip.ing/reference/adapters/overview/), [deployment modes](https://docs.paperclip.ing/reference/deploy/deployment-modes/), [execution policy](https://docs.paperclip.ing/guides/power/execution-policy/), [workspaces](https://docs.paperclip.ing/guides/projects-workflow/workspaces/), [sandbox providers](https://docs.paperclip.ing/reference/adapters/sandbox-providers/), [environments](https://docs.paperclip.ing/experimental/environments/), [routines](https://docs.paperclip.ing/guides/projects-workflow/routines/), [secrets](https://docs.paperclip.ing/reference/deploy/secrets/), [decisions](https://docs.paperclip.ing/guides/day-to-day/decisions/), [Slack/Discord notifications](https://docs.paperclip.ing/how-to/wire-slack-discord-notifications/), [delegation](https://docs.paperclip.ing/guides/org/delegation/), [plugins](https://docs.paperclip.ing/administration/plugins/), [roles](https://docs.paperclip.ing/administration/roles-and-permissions/); [AI Engineer Europe talk](https://ai.engineer/talks/h403btjldDQ-paperclip-open-source-human-control-plane-ai)
- Orchestrator surveys: [awesome-multi-agent-orchestrators](https://github.com/Agent-Analytics/awesome-multi-agent-orchestrators), [awesome-agent-orchestrators](https://github.com/andyrewlee/awesome-agent-orchestrators), [openorchestrators.org](https://openorchestrators.org/), [Augment's list](https://www.augmentcode.com/tools/open-source-agent-orchestrators), [tomrochette.com notes](https://tomrochette.com/agents/orchestration/)
- Gas Town: [Yegge v1.0 post](https://steve-yegge.medium.com/gas-town-from-clown-show-to-v1-0-c239d9a407ec), [Willison Aug 2026](https://simonwillison.net/2026/Aug/4/steve-yegge/), [DoltHub on Beads](https://www.dolthub.com/blog/2026-01-15-a-day-in-gas-town/), [Kilo Mayor docs](https://kilo.ai/docs/code-with-ai/gastown/mayor)
- Claude: [agent teams](https://code.claude.com/docs/en/agent-teams), [Managed Agents](https://claude.com/blog/claude-managed-agents)
- OpenClaw risk: [Thoughtworks radar](https://www.thoughtworks.com/radar/tools/openclaw), [Composio](https://composio.dev/blog/openclaw-security-and-vulnerabilities), [arXiv 2605.23330](https://arxiv.org/html/2605.23330v1)
- Agents as users: [AaaU](https://github.com/agentaau/aaau), [Vercel multi-agent](https://vercel.com/docs/sandbox/concepts/multi-agent), [Sandlock](https://arxiv.org/html/2605.26298)
- Holdout checking: [Willison on StrongDM](https://simonwillison.net/2026/feb/7/software-factory/), [The New Stack](https://thenewstack.io/agentic-software-factory-sensor/)
- Agentic OS framing: [wavect](https://wavect.io/blog/linux-for-ai-agents/), [AOS paper](https://arxiv.org/pdf/2608.03214)

## Reuse-first research, 12 parallel agents (2026-12-15)

Each agent read candidate code and, where possible, ran it in the arm64 Ubuntu test VM `ctx-linux`. "Ran" means tested there; everything else was read. Target is Debian 13 amd64, so arch and distro details still need checking on the real box.

| Need | Adopt | Ran? | Key finding |
|---|---|---|---|
| Accounts reconciler | Our own small Rust `ctxos` calling `useradd`, `setfacl`, `visudo -cf`, slice drop-ins | Ansible, pyinfra, userv ran | Ansible works but is slow and not idempotent; pyinfra lacks ACL/sudoers; nothing beats ~a few hundred lines of our own |
| PM delegation | [userv](https://www.chiark.greenend.org.uk/ucgi/~ian/git/userv.git/) (Debian pkg) + one fixed-argument wrapper per verb | Ran | **A wildcard sudo rule like `useradd acc-pm-*` let the PM create a user in the `sudo` group** (`*` matches extra flags). Never use argument wildcards in sudoers. userv gives the kernel-verified caller to a root wrapper, which checks the namespace and runs `setpriv --reuid=<caller> test -r/-w` for attenuation |
| Running as the agent | SSH to 127.0.0.1 (Paperclip's tested path); alternative: Taskdesk's `taskdesk-as` (MIT, 777-line root bash wrapper, `systemd-run --uid` with ProtectSystem/ProtectHome/NoNewPrivileges, one sudoers line) | Both ran | The wrapper avoids sshd entirely, but Paperclip's runner only knows SSH and sandbox transports, so using it means a custom environment driver |
| Second confinement layer | [landrun](https://github.com/Zouuup/landrun) (MIT, Landlock) | Ran under sshd | Works; sets no_new_privs, so sudo inside it fails; DNS needs `--ro /run/systemd/resolve` |
| Egress | nftables `meta skuid` table + dnsmasq `nftset=` domain allowlist + systemd `IPAddressDeny` on user slices; [smokescreen](https://github.com/stripe/smokescreen) if strict hostnames matter | Ran (not smokescreen) | Shared CDN IPs leak (an allowed domain's IP served discord.com). `sudo -u` escapes slice IP rules; SSH logins don't. Loopback port-22-only-for-paperclip rule works |
| Audit + tripwires | auditd + [laurel](https://github.com/threathunters-io/laurel) (JSON), decoy files watched by auditd, an audit dispatcher plugin script posting to ntfy; sudo `log_output` | auditd ran (2.5 MB RSS) | Match on `uid`, not `auid`. eBPF tools cost 40-50x the memory for the same job |
| Phone | [ntfy](https://github.com/binwiederhier/ntfy) behind `tailscale serve`, deny-all ACL; fork [ntfy-paperclip-plugin](https://www.npmjs.com/package/ntfy-paperclip-plugin) to add action buttons and digests | ntfy ran | iOS instant push needs `upstream-base-url: https://ntfy.sh` (only a message ID and topic hash leave). Buttons are sent by the phone, so they need a callback endpoint on the tailnet. Paperclip also has built-in Telegram/Discord channels with decision callbacks |
| Paperclip glue | One plugin `ctxos-lifecycle`: `onAgentLifecycle` runs `ctxos agent add/rm/lock/unlock` at `preparing`/`cleaning_up`/`pausing`/`resuming`; per-agent SSH environment created via REST | Read | Review stages (`executionPolicy`) already cover the blind checker and human approval. No plugin API to create environments; no project-scoped hire permission (ours to add) |
| Antigravity | Built-in `antigravity_runtime` | Tested | See below |
| Merge gate | Bare repo with Unix permissions + 8-line `update` hook; `git archive` for the checker's clean tree | Ran | `core.sharedRepository=group` made `refs/heads/main` group-writable and a worker overwrote main directly. Leave it off; per-agent ref dirs `work/<name>/<topic>` |
| Mail | Official Proton Bridge `--cli` as `mailroom` with `pass` keychain; mbsync into a filtered Maildir for drafters; Postfix `header_checks` HOLD on everything, release with `postsuper -H` after approval | Bridge reached its prompt; hold queue ran end to end | No official .deb on GitHub releases; Bridge CLI needs a pty; the Bridge password is all-or-nothing, so narrowing happens in mailroom's copy |
| GPU | `gpu` group via `NVreg_DeviceFileMode=0660`/`DeviceFileGID`; Slurm single node with gres + cgroup device confinement; exclusive-process mode | Read | No per-job GPU memory limit exists on Turing with kernel 6.12; only cooperative caps |
| NVIDIA driver | NVIDIA's CUDA repo (`cuda-keyring` debian13) with `nvidia-open` pinned | Read | Debian trixie's 550 is marked unmaintained; Debian's open-module package fails to build on 6.12.100+ (bug 1143204) |
| Image | simple-cdd + debhelper `.deb` + small signed apt repo | dh build ran; simple-cdd ran partway | Build the ISO on Debian 13 (Ubuntu's archive keyring is too old); budget 3-5 GB; keep apt sources out of `late_command` (trixie media-prompt loop) |
| Orchestrator | Keep Paperclip. Fallback: [Kraft](https://github.com/itsOmidKarami/kraft) (Apache-2.0, ran: SSH worker per account, approve/reject with notes, harnesses as YAML incl. antigravity) | Kraft ran | Steal from Kraft: approvals pinned to the reviewed commit, nested dollar caps that pause for a human, `harnesses/antigravity.yaml` flags |
| Tokens | Workers on cheap open models via OpenRouter (DeepSeek V4.1 Flash, GLM 5.3, Kimi K3.1); checkers on a different vendor; local llama.cpp on the RTX 6000s as a free fallback | Read | [Anthropic's terms](https://code.claude.com/docs/en/legal-and-compliance): subscription credentials may not be routed through third-party harnesses; "ordinary, individual usage" language makes many Paperclip-driven Claude Code accounts on one subscription a ban risk. Use API keys for automated Claude |

### Antigravity in Paperclip as its own account (tested in ctx-linux)

- `paperclipai runtime setup antigravity` works on linux-arm64, but refuses any group- or world-writable ancestor folder. ctx gives agents umask 002, so agent accounts must run it with umask 022.
- Over an SSH environment, Paperclip doesn't use the account's PATH. It needs a hash-pinned "provider pack" at `/opt/paperclip-runner/provider-pack` (or uploaded from `PAPERCLIP_RUNNER_REMOTE_PROVIDER_PACK_PATH`, built with `pnpm --filter @paperclipai/paperclip-runner build:provider-pack`) plus `paperclip-runnerd` on the agent's PATH, and the target must be Linux x86_64. The arm64 VM fails with `antigravity_remote_runtime_missing`, so the run itself can only be tested on slopslinger.
- With `useHostAuth` on, the harness uses the agent account's own home, so a one-time `agy` login as that account is how credentials work. Paperclip holds no Google token.
- An agent needs an explicit `model` (no default).
- Conclusion: no adapter port needed if the provider pack works on x86_64; a shared root-owned pack in `/opt` serves every account.
