# Autopsy MCP for VS Code

Minimal VS Code MCP integration for Autopsy 4.23.0's built-in MCP bridge.
It launches the bridge executable that ships with Autopsy over stdio, so there
is no wrapper script and nothing to install.

Autopsy's MCP access is read-only. An MCP client can query the currently open
Autopsy case, but it cannot change evidence, tags, labels, or the case
database.

## Files

- `.vscode/mcp.json` - the entire integration. Launches Autopsy's
  `autopsy-mcp-stdio.exe` over stdio.
- `.gitignore` - keeps secrets and local auth cache out of git.

## Requirements

- Autopsy 4.23.0 installed. The bridge executable is expected at:

  ```text
  C:\Program Files\Autopsy-4.23.0\bin\autopsy-mcp-stdio.exe
  ```

  Change the `command` in `.vscode/mcp.json` if Autopsy is installed elsewhere.

## Enable the MCP server in Autopsy (application side)

Autopsy 4.23.0 ships with a built-in MCP bridge, but it is **off by default**.
Enable it once in the Autopsy desktop app before using this client.

### 1. Turn on the MCP Server option
1. Open Autopsy 4.23.0.
2. Go to `Tools > Options`.
3. Select the **AI: MCP Server** panel (named "AI" / "MCP Server" depending on
   build).
4. Tick **Enable MCP Server** and click **OK / Apply**.

### 2. Restart Autopsy and open a case
1. Close and reopen Autopsy. The bridge is only initialised on startup after
   MCP is enabled.
2. Open (or create) the case you want to query — `File > Open Case`.
3. Autopsy only creates the local bridge token **after** MCP is enabled **and**
   a case is open. Until then, the bridge has nothing to connect to.

### 3. Confirm a case is open
The bridge always targets the currently open case. If the MCP client reports a
missing token or no case, return here and confirm both: MCP is enabled and a
case is open.

> Access is read-only. An MCP client can query the open case but cannot change
> evidence, tags, labels, or the case database. No API key is configured on the
> client side — Autopsy manages the bridge token locally.

## Quick Start

1. Enable the MCP server in Autopsy and open your case
   (see [Enable the MCP server in Autopsy](#enable-the-mcp-server-in-autopsy-application-side)).
2. Open this folder in VS Code.
3. Run `MCP: List Servers`, then start `autopsyMcp`.
4. Use Copilot Chat Agent mode and ask it to use the Autopsy MCP tools.
5. Tip: ask the agent to run `get_server_status` first — it confirms the server
   is up and whether a case is open.

## Connected example

A live MCP handshake against Autopsy — the server is connected and all 18
read-only tools are returned for the open case:

![Autopsy MCP connected, showing a successful handshake and the full list of 18 read-only tools](images/autopsy-mcp-connected.png)

## Configuration notes

- The bridge connects to whichever case is currently open in Autopsy. If the
  token is missing, open the case in Autopsy first and confirm MCP is enabled.
- No API key or token is configured here. Autopsy manages the bridge token
  locally once a case is open.

## Available tools

The bridge exposes these 18 read-only tools for the open case (verified
against Autopsy 4.23.0). The exact set is always published by the running
server, so use `MCP: List Servers` or ask the agent to list tools to confirm.

- `get_server_status` - confirm the server is running and whether a case is open (call first)
- `get_case_summary` - case name, data sources, file/artifact counts
- `query_files` - search files with full metadata (timestamps, size, hashes, MIME, flags)
- `query_data_artifacts` - extracted facts: web history, messages, contacts, GPS, etc.
- `query_analysis_results` - ingest-module conclusions: hash hits, keyword hits, EXIF, encryption
- `query_data_sources` - list disk images / logical file sets with acquisition hashes
- `get_hosts` - list hosts grouping data sources
- `get_data_source_tree` - storage hierarchy: Image -> VolumeSystem -> Volume -> FileSystem
- `query_tags` - files/artifacts tagged by the examiner
- `query_timeline` - timeline events in a time range
- `summarize_timeline` - event counts grouped by category
- `get_os_accounts` - OS user accounts (SID/UID, login, type, status)
- `get_communications_accounts` - email/phone/social accounts from comms data
- `get_file_content` - read text content of a file by object ID
- `get_account_relationships` - who an account communicated with, and counts
- `get_object_children` - parent/children of any object in the case database
- `list_reports` - list generated case reports
- `get_report_content` - read a report's content by object ID
