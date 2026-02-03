# Rigs CLI Reference
## **Description**
Rate-limit-aware multi-agent LLM orchestration system.

### Global Commands
`init`
Initialize a new Rigs workspace.

* **Usage**: `rigs init [PATH]`
* **Arguments**:

   * `path`: Directory to initialize (defaults to current directory).
* Flags:
   * `--git`: Initialize a git repository in the workspace.

`status`
Show a high-level overview of the system, including Foreman status, active convoys, and tank levels.

* **Usage**: `rigs status`

### Resource Management
`bead`
Manage individual tasks (beads).

* Commands:

  * `create <DESCRIPTION>`: Create a new task. Requires `--task_type` . Requires adding `--priority`. Rquires adding Prefferred provider `--provider`(e.g., research, implementation).
  * `list`: View all beads. Optional flags: `--status`, `--convoy`, `--limit`.
  * `show <ID>`: Display detailed metadata and history for a specific bead.
  * `cancel <ID>`: Stop a pending or in-progress bead.
  * `edit <ID>`: Edits a bead.
  * `retry <ID>`: Re-queue a failed bead.

`convoy`
Manage batches of beads grouped by a specific goal.

* Commands:

  * `create <NAME>`: Start a new named container for tasks.
  * `list`: Show all convoys and their completion progress.
  * `show <ID>`: List all beads associated with a specific convoy.
  * `add <CONVOY_ID> <BEAD_ID>`: Move an existing bead into a convoy.
  * `remove <CONVOY_ID> <BEAD_ID>`: Remove an exisiting bead.
  * `pause <ID>`: Halt processing for all beads in a convoy.
  * `resume <ID>`: restarts processing for all beads in a convoy.

### Orchestration & Providers
`foreman`
Control the background daemon responsible for executing tasks.

* Commands:
  * `start`: Launch the orchestrator. Use --foreground to see live logs in the terminal.
  * `stop`: Gracefully shut down the daemon.
  * `status`: View uptime, current processing state, and session statistics.
  * `attach`: Open an interactive TUI to monitor progress.
  * `pause`: Pauses processing
  * `resume`: Resume processing 

`goal`
High-level interface for decomposing complex objectives into actionable beads.

* Commands:
  * `plan <GOAL>`: Generate a task list without executing it. Use --refine for iterative planning.
  * `execute <GOAL>`: Plan and immediately begin execution. Use --yes to skip confirmation prompts.

`provider`
Configure LLM backend connections (Claude, Gemini, etc.).

* Commands:
  * `add <PROVIDER>`: Adds and configure the provider.
  * `remove <PROVIDER>`: Removes the provider.
  * `list`: Show all configured providers and their active models.
  * `test <PROVIDER>`: Verify API connectivity and credentials..
  * `enable <PROVIDER>`: Enables the provider
  * `disable <PROVIDER>`: Disables the provider

`tank`
Monitor and manage LLM rate limits (tokens/requests).

* Commands:
  * `list`: View the "fuel level" (remaining tokens) for all providers.
  * `status <PROVIDER>`: Shows the detailed status of  providers
  * `refresh`: Force an update of rate limit data from the providers.
  * `set <PROVIDER>`: Manually sets remaining token
  * `history <PROVIDER>`: Show usage trends over time. Use --period (e.g., 24h, 7d)