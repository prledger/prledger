# Limitations

Written before any code exists, so these are risks, not findings.

- **No implementation yet.** Nothing here has been run on a real repository.
- **Confounding.** AI and human code are given different kinds of tasks. Raw comparisons between them can mislead, and the tool cannot fully correct for that.
- **Bug tracing is noisy.** SZZ-style methods have published error rates of roughly 25-55%. Results will be shown as trends, never as verdicts on a commit.
- **Rework is noisy.** A change soon after a merge may be a fix, a refactor or normal iteration.
- **Telemetry coverage is uneven.** Claude Code and Gemini CLI emit usage data. Codex telemetry is unconfirmed. Cursor and Copilot are not covered.
- **Attribution depends on other tools.** If agent records (git-ai, Agent Trace) are missing, attribution is missing too.
- **Tool comparisons are unverified.** The statements about git-ai, Agent Trace and CodeRabbit come from public descriptions and third-party sources and have not been checked against current documentation.
- **No users yet.** No maintainer has used or reviewed it.
