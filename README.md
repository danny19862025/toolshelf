# Toolshelf

**Website: https://danny19862025.github.io/toolshelf/**

A searchable directory of plugins, skills and MCP servers for AI coding agents. Choose the agent you use (Claude Code, Codex, Antigravity, Cursor, Gemini CLI, VS Code / Copilot, or any agent) to see the exact install commands for each tool, each with a copy button.

- 90 tools, including design skills, UI components, animation, workflow, security auditing, writing and growth, mobile, scientific research, memory, browser testing, Figma, databases and backends, project tools, web search, games and media, docs and context, and cost control
- Setup guides for each agent: where MCP configs and skills go, and how to install plugins
- Every command comes from the maker's README or docs, checked December 2026. A green dot marks a command from the maker's docs. An amber dot marks a command adapted for an agent the maker doesn't cover

## Run it

It's a single HTML file with no build step. Open `index.html` in a browser.

## Add a tool

Add an entry to the `P` array in `index.html`. Put the maker's own commands under `i.<client>`. Use `std` for a standard MCP config and `sk` for an `npx skills` source, and the page builds commands for the other agents from them.
