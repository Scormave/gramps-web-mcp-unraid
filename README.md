# gramps-web-mcp-unraid

Unraid [Community Applications](https://forums.unraid.net/topic/38582-plug-in-community-applications/) templates for [gramps-web-mcp](https://github.com/Scormave/gramps-web-mcp).

## Templates

| Template | Image | Description |
|----------|-------|-------------|
| [gramps-web-mcp](templates/gramps-web-mcp.xml) | `ghcr.io/scormave/gramps-web-mcp:3.1.1` | MCP server for Gramps Web over HTTP |

## Prerequisites

- [Gramps Web](https://www.grampsweb.org/) 26.10.0 or newer (API 3.23+) with API credentials
- The `ghcr.io/scormave/gramps-web-mcp` package must be **public** on GitHub Container Registry so Unraid can pull it without authentication

## Upgrade notes

Newest first. Read the notes for every version after the one you run now.

### 3.1.1

Fixes the `create_records` change card, which stayed empty in the Claude desktop app with 3.1.0. After the update, ask for the records again: a card shown by 3.1.0 can no longer be saved.

### 3.1.0

Adds two optional advanced settings:

- **Card Language** (`GRAMPS_CARD_LANGUAGE`) sets the language of the change cards; `auto` follows the app that shows them.
- **Tag for New Records** (`GRAMPS_CREATED_TAG`) names a tag, such as `MCP`, that the server puts on every record it creates, so you can find and check them in Gramps. Blank adds no tag.

If your existing container does not show these fields, add the variables yourself.

### 3.0.0

Renames tools and arguments, and changes how updates and confirmations work:

- **Gramps Web 26.10.0 or newer** is required. With an older version the health check is unhealthy and all tool calls fail.
- **Migration:** review the [2.x to 3.0 migration guide](https://github.com/Scormave/gramps-web-mcp/blob/v3.0.0/GrampsWeb.Mcp/docs/MIGRATING_TO_3.md), then reconnect MCP clients so they refresh the tool list. Update saved prompts, scripts and per-tool permissions.
- **Tools:** `get_records`, `list_records`, `delete_records`, `merge_records`, `get_media_image` and `upload_media` replace their 2.x counterparts, and `create_records` replaces the individual create tools. `list_records` uses GOQL `query` instead of `gql`.
- **Links:** the default `linkMode` for `update_*` is now `add`. Saved calls that replace or clear links must pass `linkMode: "replace"`.
- **Change cards:** in clients that show MCP Apps change cards, `create_records`, `delete_records`, `merge_records` and `undo_change` wait for a user to confirm the card. For unattended runs that must make changes immediately, set `GRAMPS_CONFIRMATION=off`.

<details>
<summary><b>Notes for 2.0.0 to 2.12.1</b></summary>

### 2.12.1

Fixes HTTP 412 errors when updating large records through a proxy or CDN that requests compressed responses from Gramps Web API 3.26.

### 2.12.0

Adds citations and notes to person and family event links through `eventRefs`, including in `create_records`. These describe a particular person's or family's participation in an event, while citations on the event itself apply to everyone sharing it. In `replace` mode, pass an empty list to remove the corresponding link citations or notes.

### 2.11.6

Fixes confirmation behavior for clients that advertise elicitation over stateless HTTP and enables stateful HTTP sessions with `MCP_API_KEY`. It also updates ImageSharp to 4.1.4 to address security issues in media thumbnail decoding.

### 2.11.5

Verifies `GRAMPS_TREE_ID` against Gramps Web before writes. Use the `database.id` shown under **Settings → System Information**; a mismatch makes the health check unhealthy. Invalid Read Only Mode values now stop startup instead of enabling writes. Concurrent record edits now report conflicts rather than overwriting newer changes.

### 2.11.4

Confirms chat attachment uploads in ChatGPT on the web. For ChatGPT, set Media Upload Hosts to `oaiusercontent.com,oaisdmntpr*.blob.core.windows.net`. A host entry may contain one `*` in its first label to match characters within that label; it cannot match a dot. Keep Media Resources enabled.

### 2.11.0

Adds experimental uploads of files attached in chat. Set Media Upload Hosts to the trusted file host names served by your client, separated by commas, and enable Media Resources. Enter host names only, without `https://`, a port or a path. The default blank value keeps chat attachment uploads disabled. The new Require User Interaction setting controls client permission metadata for delete, merge and undo tools; it does not disable the server's confirmation dialogs.

### 2.8.1

Defaults new families to an Unknown relationship type unless `relationshipType` is supplied. MCP clients creating a family with a documented marriage should pass `relationshipType: "Married"` explicitly.

### 2.7.0

Adds `undo_change` and optional confirmation dialogs for `delete_object` and `undo_change`; since 2.9.0, dialogs also cover `merge_objects`. The template defaults to `GRAMPS_CONFIRMATION=when-supported`. To enable dialogs over Streamable HTTP, set the advanced MCP Stateless field to `false` and use a client that supports MCP elicitation. Setting Confirmation to `required` refuses these operations when a dialog is unavailable. With the default stateless HTTP mode, `when-supported` proceeds using the client's permission prompt and confirmation in chat; `required` refuses the operation.

### 2.6.0

Uses a smaller container image without a shell or curl. The image has its own health check; if you configured an external curl-based health check, replace it with `dotnet /app/GrampsWeb.Mcp.dll --health-check`.

### 2.5.2

Rejects HTTP/SSE requests carrying an unlisted browser `Origin`. For a trusted browser-based MCP client, set the advanced MCP Allowed Origins field to its origin (for example, `https://app.example.com`); separate multiple origins with commas. Clients that do not send `Origin` need no change.

### 2.5.0

Replaces `sortEvents` with `sort: "Events"` on `update_person` and `update_family`. To upload media from a host folder, set the advanced Media Upload Folder to a directory containing the files, Media Upload Directories to `/uploads`, and Enable Media Resources to `true`. Leave the upload folder, directories, and hosts blank to keep uploads disabled. The folder is mounted read-only; Media Upload Max Bytes defaults to 50 MiB.

### 2.3.1

Removes the unsupported `text` argument from `create_citation` and `update_citation`. Store transcripts in a Transcript note and link it to the citation through `noteHandles`.

### 2.3.0

Removes `quick_add_person` and `add_event_to_person`. MCP clients using those tools must switch to the `create_event`, `update_person`, and `create_person` workflow described in the [2.3.0 release notes](https://github.com/Scormave/gramps-web-mcp/releases/tag/v2.3.0).

### 2.1.0

Ignores `GRAMPS_MEDIA_ALLOWED_MIME_TYPES` and logs a startup warning while it is set. When upgrading from an older Unraid template, remove the saved variable.

### 2.0.0

Changes several MCP tool names and arguments. Review the [1.x migration guide](https://github.com/Scormave/gramps-web-mcp/blob/v2.0.0/GrampsWeb.Mcp/docs/MIGRATING_TO_2.md) before upgrading clients.

</details>

## Manual test on Unraid

1. Docker → Add Container → **Template URL**:
   `https://raw.githubusercontent.com/Scormave/gramps-web-mcp-unraid/main/templates/gramps-web-mcp.xml`
2. Set `GRAMPS_API_URL`, `GRAMPS_TREE_ID` to the Gramps Web `database.id`, and either `GRAMPS_USERNAME` plus `GRAMPS_PASSWORD` or `GRAMPS_REFRESH_TOKEN`
3. Apply and confirm the container stays running
4. From another machine, connect an MCP client to `http://<unraid-host>:8080/mcp`

## Submit to Community Applications

1. Push this repository to a **public** GitHub repo
2. Open [ca.unraid.net/submit/new](https://ca.unraid.net/submit/new)
3. Sign in and enter your repository URL (e.g. `https://github.com/Scormave/gramps-web-mcp-unraid`)
4. Run **Validate**, then **Scan**
5. Fix any reported issues and submit for review

Official guides:

- [Builder guide](https://ca.unraid.net/submit/help/builders)
- [Repository XML format](https://ca.unraid.net/submit/help/repository-xml)
- [Repository info XML](https://ca.unraid.net/submit/help/repository-info-xml)

## Pre-submission checklist

- [x] GitHub repository is public
- [x] `ca_profile.xml` has a non-empty `<Profile>` section
- [x] `TemplateURL` in each template points at the raw GitHub URL for that XML file on `main`
- [x] `ghcr.io/scormave/gramps-web-mcp:3.1.1` is public and pullable
- [x] Clean install tested on Unraid with valid Gramps Web credentials
- [x] Validate and Scan pass in the submission portal

## Support

- Unraid install help: [forums support thread](https://forums.unraid.net/topic/199622-support-gramps-web-mcp-mcp-server-for-gramps-web-ai-genealogy)
- MCP server bugs and features: [gramps-web-mcp issues](https://github.com/Scormave/gramps-web-mcp/issues)
- Template issues: [gramps-web-mcp-unraid issues](https://github.com/Scormave/gramps-web-mcp-unraid/issues)

## License

MIT — see [LICENSE](LICENSE). The gramps-web-mcp container image is licensed separately under [AGPL-3.0](https://github.com/Scormave/gramps-web-mcp/blob/main/LICENSE).
