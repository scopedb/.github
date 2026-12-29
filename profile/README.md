<p align="center">
  <a href="https://www.scopedb.io">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="/profile/banner-dark.png">
      <source media="(prefers-color-scheme: light)" srcset="/profile/banner-light.png">
      <img alt="ScopeDB: All your raw data. Live and queryable." src="/profile/banner-light.png" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://www.scopedb.io"><strong>Website</strong></a>
  <span>&nbsp;&nbsp;•&nbsp;&nbsp;</span>
  <a href="https://console.scopedb.cloud/?signup"><strong>Start Free</strong></a>
  <span>&nbsp;&nbsp;•&nbsp;&nbsp;</span>
  <a href="https://www.scopedb.io/agent"><strong>Connect Your Agent</strong></a>
  <span>&nbsp;&nbsp;•&nbsp;&nbsp;</span>
  <a href="https://www.scopedb.io/docs"><strong>Docs</strong></a>
  <span>&nbsp;&nbsp;•&nbsp;&nbsp;</span>
  <a href="https://www.scopedb.io/blog"><strong>Blog</strong></a>
</p>

An analytical database built on object storage. No forced sampling. No cold rehydration. No idle cluster tax.

### ScopeDB Cloud

Create a free workspace in [ScopeDB Console](https://console.scopedb.cloud/?signup), or connect Claude, Cursor, Codex, or any MCP-compatible agent via [ScopeDB MCP](https://www.scopedb.io/agent) (`https://mcp.scopedb.cloud/mcp`). For local schema context and offline charts, pair it with the [ScopeDB Agent Skill](https://github.com/scopedb/scopedb-skills):

```sh
npx skills add scopedb/scopedb-skills --copy
```

### Open Source

| Project                                                     | Description                                            |
| ----------------------------------------------------------- | ------------------------------------------------------ |
| [scopedb-skills](https://github.com/scopedb/scopedb-skills) | AI agent skill for Claude Code, Codex, and Cursor      |
| [scopedb-cli](https://github.com/scopedb/scopedb-cli)       | Interactive and scripted `scope` CLI                   |
| [telescope](https://github.com/scopedb/telescope)           | OpenTelemetry Collector for logs, traces, and metrics  |
| [scopeview](https://github.com/scopedb/scopeview)           | Chart library and CLI for metrics and trace waterfalls |

Client SDKs are available for [TypeScript](https://github.com/scopedb/scopedb-js), [Go](https://github.com/scopedb/goscopedb), [Rust](https://github.com/scopedb/scopedb-client), and [Python](https://github.com/scopedb/pyscopedb).
