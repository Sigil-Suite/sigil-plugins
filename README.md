# Sigil Suite plugins for Claude Code

A Claude Code marketplace, `sigil-suite`. It lists one plugin:

- **sigil-factory** 1.3.0: Claude skills for Sigil Factory: write and check the Azure DevOps work items the factory builds from, and explain its tags, approvals and stopped stages; set up an installed factory step by step; and run its admin command, on the factory computer or over SSH.

## Installing

The marketplace is this repository, [github.com/Sigil-Suite/sigil-plugins](https://github.com/Sigil-Suite/sigil-plugins).
Claude Code finds it on GitHub by its owner and name, `Sigil-Suite/sigil-plugins`:

```sh
claude plugin marketplace add Sigil-Suite/sigil-plugins
claude plugin install sigil-factory@sigil-suite
```

or, inside a session, `/plugin marketplace add Sigil-Suite/sigil-plugins` and
`/plugin install sigil-factory@sigil-suite`. Start a new session afterwards. To take a
new version: `claude plugin marketplace update sigil-suite`, then
`claude plugin update sigil-factory@sigil-suite`.

## Where it comes from

This repository is written by a script at each release of
[Sigil Factory](https://github.com/Sigil-Suite/sigil-factory), from its `skills` folder.
Do not change it here: issues and changes go to Sigil Factory. How the plugin is made, and
what it holds, is in
[docs/claude-plugin.md](https://github.com/Sigil-Suite/sigil-factory/blob/main/docs/claude-plugin.md).

Licensed under the [Apache License 2.0](LICENSE).
