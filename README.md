# SHOPLINE Commerce Skills Plugin

Run your business with an AI agent that already knows retail and your SHOPLINE store.

Discover free agent skills that bring your business context, data, and workflows to AI agents through SHOPLINE MCP. Empower AI agents to work smarter and take on meaningful tasks, so your business can move faster, grow further, and scale without limits. Built for merchants of every size and at every stage, from solo online sellers and social sellers to local and global enterprises.

## Package tree

```text
.
├── .agents/plugins/marketplace.json
├── .claude-plugin/marketplace.json
├── .claude-plugin/plugin.json
├── .mcp.json
├── LICENSE
├── README.md
├── marketplace.json
├── mcp.json
├── plugin.json
└── skills/
    ├── shopline-meta-endpoints/SKILL.md
    └── shopline-response-fields/SKILL.md
```

## How it works

Your AI agent needs two things to work in your store. This plugin installs both.

- Skills are the know-how: the steps, checks, and judgment for one store job.
- SHOPLINE MCP is the access: the secure connection that lets your agent read and act in your store admin, using your own sign-in.

Ask in plain words. Your agent picks the skill, works through SHOPLINE MCP, and reports back what it did. When it uses the meta endpoint tools for a write or a destructive operation, it shows the method, path, arguments, and expected effect. It waits for your confirmation when `hitl_required` is true or the hints mark the operation as mutating or destructive. It follows the server's one-time confirmation challenge.

## Try it in 3 quick steps

1. Install the plugin for your AI agent. See [Install](#install).

2. Start a chat and paste this:

   ```
   How did my store do over the last two weeks? Tell me what needs my attention.
   ```

3. When your agent asks, sign in with your SHOPLINE account in the browser window and approve access. You only do this once per agent.

## Available skills

Coming soon in upcoming updates

## Usage Notice

AI-generated outputs and execution results may contain errors or differ from demonstrations. Review and verify them before use or execution. For disclaimers and limitations of liability, see the [SHOPLINE Skill Terms of Use and Disclaimer](https://developers.shoplineapp.com/d/about/skillterms) and [SHOPLINE API Terms](https://developers.shoplineapp.com/d/about/apiterms).

Availability: For paid SHOPLINE merchants in Taiwan, Hong Kong, Singapore, and Malaysia, subject to local plan eligibility.

## Install

### Claude Code

```bash
claude plugin marketplace add shoplineapp/ai-plugin
claude plugin install shopline-asia@SHOPLINE
```

### Claude Desktop

Open **Customize → Plugins → Personal plugins → + → Add marketplace from GitHub**, enter `shoplineapp/ai-plugin`, select **Sync**, then install `shopline-asia`.

### Codex 0.146.0+

```bash
codex plugin marketplace add shoplineapp/ai-plugin
```

Install `shopline-asia` from `/plugins` or the Codex app **Plugins** sidebar.

## OAuth and credentials

The on-demand MCP connection allows initialization and tool discovery without credentials. The first protected tool call starts client-managed MCP OAuth discovery. Complete the browser flow in the client. This repository stores no access token, client secret, or authorization header; credentials remain in client-managed storage.

## Update and removal

Each client has its own installation. An installation in one client does not appear in another.

- **Claude Code:** `claude plugin update shopline-asia`; remove with `claude plugin uninstall shopline-asia`.
- **Claude Desktop:** use **Sync** for updates and **Uninstall** in its Plugins UI.
- **Codex:** run `codex plugin marketplace upgrade SHOPLINE`, then reinstall `shopline-asia`; remove with `codex plugin remove shopline-asia@SHOPLINE`.

## Verification

From this repository:

1. Validate both skills with `skills-ref validate skills/<skill-name>`.
2. Validate the Claude package with `claude plugin validate .`.
3. Parse all JSON manifests with `python3 -m json.tool`.
4. Confirm each marketplace exposes exactly one `shopline-asia` entry.
5. Install in each available client, confirm the two namespaced skills and the SHOPLINE MCP tools, then complete OAuth.
6. Test one native read, the meta search → inspect → execute fallback, and minimal `response_fields` including a nested or array-relative path.
7. Test an unsupported projection without `response_fields`.
8. Start a write or destructive meta call, confirm that HITL stops execution, and cancel without changing data.

Live authenticated checks require a client to complete OAuth and a suitable SHOPLINE merchant account.
