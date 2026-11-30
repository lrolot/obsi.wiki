If installed globally with `uv tool install`:

```sh
obsi [VAULT_PATH]
```

Or if running from a cloned repository:

```sh
uv run obsi [VAULT_PATH]
```

If no path is given, `obsi` uses the last vault you opened, falling back to
`~/Documents/Obsidian Vault`. The last-used vault is remembered in
`~/.config/obsi/config.json` (or `$XDG_CONFIG_HOME/obsi/config.json`).
