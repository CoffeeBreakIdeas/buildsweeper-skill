# Connection and access

Read this when the BuildSweeper tools are absent, the connection fails, access is locked or macOS denies a folder. The skill is a workflow; it does not provide an MCP server or a license.

## When the BuildSweeper tools are missing

The skill can be installed without the app, so first find out which case applies. Ask the user rather than guessing, and check in this order:

1. **Is BuildSweeper installed?** If not, the user gets it from https://buildsweeper.com. Without the app there is nothing to connect to; say so and stop.
2. **Is it version 2.0 or later?** Earlier versions have no MCP server. The user updates the app.
3. **Is it running?** Closing the window leaves it running; quitting stops the server. The user opens it.
4. **Is the MCP server on?** Settings > MCP Server must show Listening.
5. **Is this client registered?** The client needs the endpoint and token from that installation, as described below, and usually a restart or reconnect to pick up new tools.

Report which step failed and what the user has to do. Until the tools are connected, do not clean anything another way: no shell deletion, no other cleaner, no guessing which folders are safe.

## App and client

BuildSweeper must be installed and running on the target Mac. Scanning and previewing always work; cleaning needs an active trial or license. Closing the main window can leave it running; quitting stops MCP. Use a local MCP client supporting Streamable HTTP and the revision advertised by the app. Contract 1.0.0 uses MCP revision 2025-11-25.

In BuildSweeper, open Settings > MCP Server, enable the server and accept the metadata-sharing disclosure. Wait for Listening. Use the actual running endpoint and the token from that installation. Do not assume a fixed port or URL, and do not use another person's credentials.

Use the app's Codex or Claude Code setup guide, or this skill's README, for client-specific configuration. Preserve other MCP registrations. Configure a private client credential or a supported token environment variable. Never ask the user to paste the token into chat, echo it into logs, or commit it with a skill or project. Do not read Keychain contents directly to bypass the app's controls.

MCP connects through the target Mac's IPv4 loopback interface. A cloud agent, another machine or an isolated container cannot reach that Mac by using its own loopback address. Installing the skill in a remote environment does not change this.

Connected clients receive paths, project names, sizes, timestamps, warnings and other scan/cleanup metadata, not file contents. They may forward metadata to an AI provider. Consent in BuildSweeper and client/provider privacy settings are separate decisions.

## Folder and cleanup settings

BuildSweeper reads folders directly, so MCP reaches whatever macOS lets the app read. Folders macOS protects, such as other apps' data and containers, need Full Disk Access for BuildSweeper, which the user turns on in System Settings > Privacy & Security > Full Disk Access. MCP cannot change folder access or grant Full Disk Access.

Use the app's Rules and cache controls for enabled ecosystems/categories. Settings > General owns cleanup confirmation, process warnings, high-risk cache visibility and Trash versus permanent deletion. Settings > MCP Server owns the countdown shown before agent cleanups and the agent cleanup rate limit. Only the enabled cache categories can be changed over MCP, with `setCacheCategories`; everything else is changed by the user in the app. Do not change or ask for a change to any of these to satisfy a tool request unless the user separately asks for that settings change.

If a scan reports skipped or permission-denied locations, describe that limit. A successful connection or successful scan of one location does not grant access elsewhere.

## Connection problems

For an unreachable server, check that the app is open, Listening and using the endpoint configured in the client. Do not launch another server or invent a proxy.

For authentication failure, ask the user to update the private client credential from Copy token and reconnect. Regenerating a token invalidates other clients and their state; do not rotate it automatically.

For `subscriptionRequired` on `cleanItems`, the trial ended: direct the user to activate a BuildSweeper license in the app (Settings > License). The token is not a license. Scans and previews keep working while cleanups are locked.

Once access is restored, discover the current tools and obtain fresh scan/preview handles. Do not continue with IDs copied from another context or another user.
