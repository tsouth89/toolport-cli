# toolport

Companion CLI for [Toolport](https://toolport.app), the local gateway for your MCP servers.

Toolport is a desktop app that gives every AI client (Claude, Cursor, VS Code, and more)
one connection point for all your MCP servers, with **lazy tool discovery** that keeps the
standing tool-context cost roughly 99% smaller than loading every tool on every request.

This crate is a lightweight pointer - install it to print what Toolport is and where to get it:

```bash
cargo install toolport
toolport --help
```

## Links

- **App and docs:** https://toolport.app
- **Token-savings benchmark:** https://github.com/tsouth89/toolport-benchmarks
- **OpenAPI-to-MCP server:** https://github.com/tsouth89/toolport-openapi-mcp

## License

MIT
