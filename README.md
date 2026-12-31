# CTX: the Charles Terminal Experience

Tools for working with many AI agents on one computer, on a Mac or on Linux. `ctx` gives people and agents named terminal tabs that are recorded and can be read later. Each agent can have its own account, so the operating system decides what it may reach. Work passes between accounts as tickets, which are files.

It began as a terminal that uses less memory than Terminal.app or Ghostty, and that is still a goal.

## How it fits together

- **The model is the file system and the kernel.** An agent is an ordinary account. The groups it is in, file permissions and access lists (ACLs) decide what it can read, write and connect to. The tools here set those up; they don't replace them with rules of their own.
- **The controller is the `ctx` command.** It runs on its own: a machine used only by agents needs no viewer.
- **Viewers are optional.** CTX.app and `ctx-tui` show tabs and send keys. They hold no shells.
- **Agents hand off work with tickets**, not by messaging each other.

```
   CTX.app     ctx-tui            people, scripts, agents
      └────┬──────┘                         │
           │ viewers (optional)             │ ctx "sentences"
           └───────────────┬────────────────┘
                           ▼
            ctx server, one for each account ──▶ a shell for each tab
                           │
   ────────────────────────┼──────────────── accounts, groups, ACLs (the kernel)
                           │
          fence            │          tickets
   makes accounts and      │     files in each project, written
   sets their access       │     only by the ticket service's account
```

## The projects

| Folder | What it is |
|---|---|
| [`ctx/`](https://github.com/Dissipation-AI/ctx) | The `ctx` command and server: open, run, read, search and reopen tabs. Replaces tmux, and an agent's throwaway shell. |
| [`ctx-app/`](https://github.com/Dissipation-AI/ctx-app) | CTX.app, the Mac viewer. |
| [`ctx-tui/`](https://github.com/Dissipation-AI/ctx-tui) | The viewer for machines reached over ssh. |
| `ctx-fence/` (private) | The `fence` command: makes agents' accounts and sets what they may reach. It works without ctx, and ctx works without it. |
| `ctx-chat-sessions/` (private) | Keeps what was said and done in Claude Code, Codex, Antigravity and pi sessions as `.chat` files in the project's `.ctx/` folder, which git ignores. |
| `ctx-os/` (private) | CTXOS, a Debian install image for a machine full of agents, with the tools here already set up. |
| `packages/ctxos-tickets/` (private) | Tickets: the `ticket` command and the service that keeps the files. |
| `packages/ticket-web/` (private) | The same tickets in a browser, for people. |
| `packages/ctxos-mailroom/` (private) | Lets chosen agents read mail and write drafts without holding the mail password. |
| `ctx-metrics/` (private) | Tests and benchmarks of these tools over time. |
| [`shared/redact/`](https://github.com/Dissipation-AI/redact) | A library that removes keys and passwords from text. |

Clone with `git clone`, then `git submodule update --init` for the folders you want. The private ones need access.

## Who may reach what

- **Each account has its own ctx server and its own tabs.** An agent with its own account can't list, read or type into another account's tabs. The kernel refuses the connection.
- **The owner can.** The person who owns the machine can see and use their agents' tabs, because the access list on each agent's socket names them.
- **Agents that share an account share its tabs.** An agent you run as yourself can use your tabs. Give it an account of its own to keep it out of them.
- **Groups are the only roles.** To give an agent a project, the GPU or mail, put it in that group. An agent allowed to make other agents can only pass on groups it is in itself.
- **A project inside another is closed to those around it.** An agent that can read `demo/site` can't read `demo/site/tests` until it is given that too, so whoever writes the code can't see or change the tests.
- **Credentials stay in the account that uses them**, as files only it can read. No tool here manages them.

```sh
fence make agent "worker"                                    # an account with a private home
fence allow agent "worker" to read ~/Context/career          # an access list on that folder
ctx switch to agent "worker"                                 # a tab as that account, like su
```

On a Mac, programs that need a macOS privacy permission such as Full Disk Access get it through a small signed launcher for that one program, never through the terminal.

## Tickets

If one agent needs something from another, it files a ticket. A ticket is a folder of plain files in its project's `.tickets`, readable by whoever can read its project, so `ls` and `rg` work on it. Only the ticket service writes there, from its own account. It takes the author's name from the kernel, not from the text, and nothing can be edited or deleted: a wrong comment is corrected by another one, and a ticket that isn't needed is cancelled.

systemd starts an agent when a ticket needs it. The ticket service runs only while it answers a request, and an agent runs only while it has work.

```sh
ticket new to worker in demo/site < request.md
ticket list
ticket show "demo/site#12"
```

Tickets run on CTXOS only. People can read and answer them in a browser with ticket-web, which changes things by running the same `ticket` command. It is reached through ssh, opens no port on the machine, and stops when nobody uses it.

## CTXOS

CTXOS is ordinary Debian with these tools installed and configured: an account for each agent, shared project folders under `/srv/spaces`, tickets, and services that hold a credential so agents don't have to. It is run without a screen, over ssh with `ctx-tui`.

## Design rules

1. **One tool, one job.** Tools work together through commands, files and sockets. Use what the operating system already has before writing something new.
2. **Commands are English sentences**, with one way to say each thing: `ctx run in "Build" "cargo test"`, `ctx read last command in "Build"`. Output is short by default, and `as json` gives it to programs.
3. **Windows and tabs, no panes.** CTX.app can show tabs side by side, but only the app knows about that.
4. **Every tab is saved.** Commands, output and folders are recorded as they happen. A closed tab can be read, searched and reopened, and tab numbers are never reused. An agent's tabs close when its session ends, and their records stay.
5. **Agents don't have to learn ctx.** Hooks run an agent's ordinary shell commands in a ctx tab, where a person can watch them.
6. **No backwards compatibility yet.** Everything is updated together.

## Memory targets

Physical footprint (`footprint`, or "Memory" in Activity Monitor) with 15 tabs in ordinary development use, one of them running `top`, in 3 windows:

| Part | Target |
|---|---|
| `ctx` server | under 40 MB, apart from scrollback above the default budget |
| CTX.app | under 80 MB |

These leave out the shells themselves, which use memory for as long as their tab is open.

Terminal.app and Ghostty were seen using 400 to 700 MB, and sometimes several GB, with 10 to 15 empty tabs. They keep graphics memory for every tab. CTX.app draws only the tabs on screen.

## Building

ctx, CTX.app and ctx-tui are Rust. Each project's README says how to build and test it. Settings are in `~/.config/ctx/config.toml`, and saved tabs on a Mac are in `~/Library/Application Support/ctx/`.
