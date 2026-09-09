The main Kōtuku framework [repository](https://github.com/kotuku-group/kotuku) is setup for agentic coding, and is readily configured for Claude Code and Codex as our main support targets.  An existing `AGENTS.md` file and a `.agents` sub-folder are central to this purpose.  With the Kōtuku repository as the centre for your program development, create a `projects` sub-folder in which to store your projects.  When running your agent from that location, it will find the necessary configuration files automatically.

If the full Kōtuku repo is excessive for your needs, or if you want to create a repository with no overhead, use the [Kōtuku Agent Kit](https://github.com/kotuku-group/kotuku-agent-kit) as a Git submodule.  The kit adds the most essential agent skills to your project so that they can code effectively.  Full installation instructions are provided in the kit.

## General Coding Tips

* Always clear the context after completing the work on one feature and before working on another.  If the context window gets to the point where it has to compact, performance of the agent can deteriorate noticeably.
* For Tiri coding, agents will write their best code after reading the existing example scripts and documentation.  Although already stated in the Tiri skill, these directives can be ignored and you may have to provide direction with a reminder.
* Agents will make mistakes.  Enforce testing and code reviews as an essential part of the process.  This will create a feedback loop between what the agent has written and what it expects as a result.  You are also the last arbiter of correctness, and stepping in to make adjustments is a normal part of the process.
* Our best results have been observed when using Codex, however we use both Claude Code and Codex interchangeably.  Avoid relying on only one agent; learning the strengths and weaknesses of multiple agents is key to unlocking higher productivity.

## Skills

Agent skills are critical for getting the best out of your coding agent, and we have adapted our own processes on this basis.  As long as everything is configured correctly, the agent should automatically use the correct skills that we supply, without any special prompting.

Skills are located in the `.agents/skills/` folder.

**Tiri scripting and testing**
* `tiri-programming` — Use before writing, editing, reviewing, or testing any Tiri code, `.tiri` files, `scripts/gui` modules, examples, or Tiri-facing APIs.
* `flute-testing` — Use when writing, running, extending, or planning coverage for Flute tests, including creating `test_*.tiri` files, adding `flute_test()` CMake registrations, and debugging Flute failures.

**Code review and quality**
* `code-quality-reviewer` — Reviews code changes for correctness, maintainability, compile risk, and the project's strict coding standards.  Use after implementing or modifying code and before committing.
* `bug-sweep <sub-project-name>` — Scans a module or sub-project for bugs using parallel agents and compiles a prioritised report.
* `code-cleanup-auditor <module-or-file-path>` — Audits C++ modules and their TDL/CMake integration for maintainability cleanups: dead functions, stale helpers, duplicated patterns, and structural anti-patterns.  This is for cleanup, not primary bug hunting.

**Documentation**
* `doc-enhancer` — Improves, rewrites, or reviews technical documentation, including the embedded C++ API sections, and markdown guides.
* `doc-reviewer` — Reviews documentation for developer usability, clarity, completeness, and technical accuracy, ensuring a developer can implement functionality without reverse-engineering the source.

**Workflow**
* `commit` — Commits to the repository using the project's required commit message format.

When you start a task that one of these skills covers, mentioning the skill by name (or letting the agent auto-select it) ensures the project's conventions are applied consistently.
