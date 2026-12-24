# Local Linting Tools (MCP / LangChain / Dify)

I maintain three open-source MIT packages that run offline with zero API keys and zero outbound network calls. Each wraps the same deterministic Live2D PSD manifest linter:

1. **`lint_live2d_manifest`** — checks canonical 7-part groups, safe naming, duplicates, folder depth (`<= 4`), opacity/dimension hygiene, and `_L`/`_R` symmetry pairing.
2. **`check_symmetry_pairs`** — reports matched `_L` / `_R` pairs alongside any unpaired left/right layers.
3. **`score_rig_readiness`** — computes a deterministic `0-100` readiness score and tier (`ready`, `needs_cleanup`, `incomplete`).

## Packages & Repositories

| Ecosystem | Package / Repo |
| --- | --- |
| MCP Server | [Peternil91/live2d-psd-lint-mcp](https://github.com/Peternil91/live2d-psd-lint-mcp) · [PyPI](https://pypi.org/project/live2d-psd-lint-mcp/) |
| LangChain | [Peternil91/langchain-makevtuber](https://github.com/Peternil91/langchain-makevtuber) · [PyPI](https://pypi.org/project/langchain-makevtuber/) |
| Dify Plugin | [Peternil91/dify-plugin-makevtuber](https://github.com/Peternil91/dify-plugin-makevtuber) |

For full installation snippets and comparison against the browser studio, see [makevtuber.com/docs/langchain](https://makevtuber.com/docs/langchain).
