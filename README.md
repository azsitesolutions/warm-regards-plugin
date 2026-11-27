# Warm Regards plugin for AI agents

This plugin lets an AI agent make an email signature preview in your Warm Regards account. The agent can list the templates and make previews. It cannot read a mailbox, send mail or change a live signature.

## Status

- Claude Code: Docs only
- Codex: Docs only
- Claude desktop and claude.ai: Docs only
- Codex in the ChatGPT app: Docs only

Docs only means we wrote this from the tool's own docs and have not yet tested it against the live site.

## Connect in Claude

### Claude desktop and claude.ai

With the plugin:

1. Open Claude and go to Customize, then Plugins.
2. Press Add marketplace, type `azsitesolutions/warm-regards-plugin` and add it.
3. Install the Warm Regards plugin.
4. Open the plugin's Connectors tab and press Connect beside Warm Regards.
5. On the Warm Regards page, check the account and press Allow.

By address, with no plugin:

1. Open Claude and go to Customize, then Connectors.
2. Press Add custom connector.
3. Type the address `https://warmregards.app/mcp` and add it.
4. Press Connect, then press Allow on the Warm Regards page.

A connector added by address gives Claude the Warm Regards tools and nothing else.

To add the skill in Claude, download it as a ZIP file from https://warmregards.app/downloads/warm-regards-signature.zip and upload it under Customize, then Skills, if the plugin's skill does not show there or you added the connector by address.

### Claude Code

In a terminal:

```sh
claude plugin marketplace add azsitesolutions/warm-regards-plugin
claude plugin install warm-regards@warm-regards
```

Or inside a Claude Code session:

```text
/plugin marketplace add azsitesolutions/warm-regards-plugin
/plugin install warm-regards@warm-regards
```

Then sign in:

1. In Claude Code in a terminal, type `/mcp`.
2. Pick `plugin:warm-regards:warm-regards` and press Authenticate.
3. On the Warm Regards page, press Allow.

The Code tab in Claude desktop has no sign-in button and no `/mcp`. Sign in from a terminal as above, then reconnect Warm Regards in the Code tab. Or add the connector on claude.ai: it shows in Code tab sessions, already signed in.

## Connect in Codex

### The Codex app

With the plugin:

1. In the Codex app, press Add plugin marketplace and pick the `azsitesolutions/warm-regards-plugin` repo from your GitHub connection.
2. If the repo is not in the list, use the steps by address below.
3. Install the Warm Regards plugin.
4. Open Settings, then MCP servers. Find `warm-regards` and press Authenticate.
5. On the Warm Regards page, press Allow.

By address, with no plugin:

1. Open Settings, then MCP servers, and press Add server.
2. Set Name to `warm-regards`.
3. Choose Streamable HTTP and type the URL `https://warmregards.app/mcp`.
4. Save it, press Authenticate, then press Allow on the Warm Regards page.

After Allow, start a new Local thread. A thread that runs in Codex's cloud environment does not get the Warm Regards tools.

### The Codex command line

```sh
codex plugin marketplace add azsitesolutions/warm-regards-plugin
codex plugin add warm-regards@warm-regards
```

After the plugin install, run this once, then press Allow on the Warm Regards page that opens:

```sh
codex mcp login warm-regards
```

## Set up by hand with a key

The parts below are for a terminal where you would rather use a key than sign in. They use the older address, https://warmregards.app/api/mcp/v1. Use them instead of the plugin, not beside it.

### Make a key

1. Sign in at https://warmregards.app.
2. Open your account page, https://warmregards.app/account.
3. Under "Agent keys", press "New key".

The key shows once. A key lasts 30, 90 or 365 days, and 90 is the default.

### Where the key goes

The key goes in the setting `WARM_REGARDS_AGENT_KEY` on your own computer. These steps are for macOS and Linux.

Open your shell's start file in a text editor. On a Mac it is `~/.zshrc`. On Linux it is usually `~/.bashrc`. If the file is not there, make it. Add this line, with your key in place of `<your key>`, brackets and all:

```sh
export WARM_REGARDS_AGENT_KEY="<your key>"
```

Do this yourself in a text editor, not through an agent and not in a chat. The agent reads the setting from the terminal that starts it, so after you save the file, open a new terminal and start your agent from it.

On Windows, add a user environment variable named `WARM_REGARDS_AGENT_KEY` in the system settings, then open a new terminal.

Put this in a setting on your own computer, as the setup steps show. Never paste it into a chat.

### Set up Claude Code by hand

Add the server. The command is written for a macOS or Linux shell. Keep the single quotes: they stop your shell from filling in the key, so the key is not written into Claude Code's settings. The `--scope user` part adds the server for every folder, as the skill folder is.

```sh
claude mcp add --transport http --scope user warm-regards https://warmregards.app/api/mcp/v1 --header 'Authorization: Bearer ${WARM_REGARDS_AGENT_KEY:-}'
```

`claude mcp get warm-regards` prints your key. Do not run it inside an agent session, and never paste its output into a chat.

Then get the skill and copy its folder to `~/.claude/skills/warm-regards-signature/`:

```sh
git clone https://github.com/azsitesolutions/warm-regards-plugin
mkdir -p ~/.claude/skills && cp -R warm-regards-plugin/skills/warm-regards-signature ~/.claude/skills/
```

### Set up Codex by hand

In Codex, set the key before the first use. Codex does not start the server while `WARM_REGARDS_AGENT_KEY` is unset, so without the key it has no Warm Regards tools.

Add the server. It reads the key from the setting it names.

```sh
codex mcp add warm-regards --url https://warmregards.app/api/mcp/v1 --bearer-token-env-var WARM_REGARDS_AGENT_KEY
```

Then get the skill and copy its folder to `~/.agents/skills/warm-regards-signature/`:

```sh
git clone https://github.com/azsitesolutions/warm-regards-plugin
mkdir -p ~/.agents/skills && cp -R warm-regards-plugin/skills/warm-regards-signature ~/.agents/skills/
```

## Use it

Ask your agent for an email signature. The skill tells it to ask for your details, make a preview and give you a link. The link opens only for the signed-in owner of the account, for 7 days. An account can make 20 previews a day.

If it answers without a preview link, call the skill by name: type this at the start of your request, inside a session.

- Claude Code, after the plugin install: `/warm-regards:warm-regards-signature`
- Claude Code, after the setup by hand: `/warm-regards-signature`
- Codex, after the plugin install: `$warm-regards:warm-regards-signature`
- Codex, after the setup by hand: `$warm-regards-signature`

For example: `$warm-regards:warm-regards-signature make me an email signature`

Open the link, press "Open in editor", then follow the editor's steps for your email app.

## Without a key

With no key, a refused key or the day's previews used up, the skill tells the agent to give you a link to the editor with a template picked. It does the same when Warm Regards is not connected in your app. The link looks like `https://warmregards.app/app?template=<id>`. For example, https://warmregards.app/app?template=pure-typography opens the editor on the Pure Typography template. Type your details in the editor, then follow its steps for your email app.

## Remove it

Claude Code, with the plugin:

```sh
claude plugin uninstall warm-regards@warm-regards
claude plugin marketplace remove warm-regards
```

Claude Code, by hand: run `claude mcp remove warm-regards --scope user`, then delete the folder `~/.claude/skills/warm-regards-signature/`.

Codex, with the plugin:

```sh
codex plugin remove warm-regards@warm-regards
codex plugin marketplace remove warm-regards
```

Codex, by hand: run `codex mcp remove warm-regards`, then delete the folder `~/.agents/skills/warm-regards-signature/`.

If you cloned the `warm-regards-plugin` folder for a by-hand setup, delete that folder too.

To end a sign-in you made on the Warm Regards page, open https://warmregards.app/account and press "Disconnect" beside the app under "Connected apps".

To stop a key from working, open https://warmregards.app/account and press "Revoke" beside it under "Agent keys". Then take the key out of your shell's start file, or delete the user environment variable on Windows.
