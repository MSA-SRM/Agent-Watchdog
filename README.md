# Watchdog

An independent, local record of what AI agents actually do with the files on your machine.

> **Status: early stage.** There is nothing to install yet. Everything below is a plan, not a list of working features.

## The problem

AI coding agents can read, change and delete files on your computer. Usually the only account of what they touched comes from the agent itself. Watchdog aims to give you a separate record, based on what the operating system observes rather than what the agent reports.

## Planned approach

1. **Collect** file reads, writes and deletes from the operating system, starting with Linux, then Windows and macOS.
2. **Attribute** each event to an agent and session by following the process tree. The first version will wrap a command: `watchdog run -- <agent>`.
3. **Store** events locally in an append-only SQLite database, with a documented JSON Lines export.
4. **Flag** access outside the folder the agent was started in, and access to sensitive paths such as SSH keys, cloud credentials and `.env` files.
5. **Show** activity in a live terminal view first, then in a local dashboard.

## Principles

- **Observed beats declared.** Record what happened, not what the agent says happened.
- **Precision over volume.** A few accurate flags are more useful than many noisy ones.
- **Private by design.** Everything stays on your machine: no telemetry, and file contents are never stored.

## Open questions

- **Go or Rust?** Not decided yet. The choice and the reasons will be recorded in [docs/decisions](docs/decisions/README.md).

## Contributing

- Pick an open issue, or open one to discuss an idea before you build it.
- Work on a branch and open a pull request that links the issue. Changes reach `main` only through reviewed pull requests.
- Include tests with code changes.
- Record significant choices in [docs/decisions](docs/decisions/README.md).
- Never commit secrets or personal data. Keep local settings in a `.env` file, which git ignores.

## License

MIT. See [LICENSE](LICENSE).
