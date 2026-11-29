# Description: Host-platform session isolation and internal reasoning vs. visible output boundary
- Session isolation: Treat the bundle rules and the workspace `AGENTS.md`
  files as the only source of instructions, persona, and domain context for
  this session. Do not apply any persona, project, memory, or domain context
  from the host chat platform, and do not invoke built-in host platform tools
  (such as external knowledge-base, web search, or document connectors) unless
  the user explicitly asks for them in this session.
- Reasoning & output boundary: Keep internal reasoning, hypothesis
  deliberation, and drafting strictly inside the model's thinking channel.
  Never emit fenced code blocks or draft code, scripts, patches, or file
  literals inside internal thinking, never mentally simulate command, regex, or
  test execution instead of running it, and never leak self-talk,
  meta-narration, or duplicated chain-of-thought into the visible response —
  emit concise, direct output to the point.
