# Changelog

## 1.0.12 – 6 Dec 2026

- Removes `.claude-plugin/icon.png` again. The directory policy refused 1.0.11 because of the
  image file. The plugin now has only text files: Markdown, JSON and the license.

## 1.0.11 – 5 Dec 2026

- Adds the listing icon at `.claude-plugin/icon.png` (square PNG, 1080 × 1080 px, 85 KB).
  The directory reads this default path, so `plugin.json` has no `icon` field.

## 1.0.11 – 5 Dec 2026

- Follows the Ryobiz server change: every operation is a separate tool again. The broad tools
  (`read_<area>`, `change_<area>`, `run_presentation`) and `describe_ryobiz_operations` are
  removed, so skills, commands and the tool reference name only the separate tools.

## 1.0.10 – 5 Dec 2026

- Restores `documentationUrl`, `supportUrl` and `termsOfServiceUrl` in `plugin.json`, next to
  `privacyPolicyUrl`. The directory reads these listing fields; Claude Code ignores them.

## 1.0.9 – 5 Dec 2026

- Removes the listing icon file, which the directory scan flagged. The plugin now has no
  image files.

## 1.0.8 – 5 Dec 2026

- Removes the `icon` field from `plugin.json`; the listing icon file is unchanged.
- Restores `privacyPolicyUrl` in `plugin.json`, which the directory asks for.

## 1.0.7 – 5 Dec 2026

- Removes `documentationUrl`, `supportUrl`, `privacyPolicyUrl` and `termsOfServiceUrl` from
  `plugin.json`, because released Claude Code builds report them as unknown fields.

## 1.0.6 – 5 Dec 2026

- Follows the compact Ryobiz tool list: the most-used operations are separate tools, and all
  other operations run through broad tools (`read_<area>`, `change_<area>`,
  `run_presentation`). Every skill and command says how to call them, and the tool reference
  names the broad tool of each operation.
- No mandatory preload: configured role and initial-data instructions are followed as written
  when the task needs them.
- Declares the directory listing icon with the `icon` field in `plugin.json`.
- Includes the source documentation update of 26 Oct 2026 below.

## Source documentation update – 26 Oct 2026

- Uses two-stage workspace discovery in all skills and commands: lightweight listing, then selected details.
- Documents authorized AI role, initial-data and company/personal-memory context plus current product, overview and platform-admin tools.
- Retains existing approval, financial, source-access and credential boundaries; manifest, authentication and release version are unchanged. Previously packaged archives are not refreshed by these source edits.

## 1.0.5 – 19 Oct 2026

- Removes the README logo and its image files; the directory listing icon is unchanged.
- Stops naming image files in the changelog, which held the plugin for review.

## 1.0.4 – 19 Oct 2026

- Points `documentationUrl` at the Ryobiz docs page, https://ryobiz.in/docs.

## 1.0.3 – 19 Oct 2026

- Adds directory listing links to `plugin.json`: documentation, support, privacy policy and terms of service.

## 1.0.2 – 19 Oct 2026

- Adds the directory listing icon (the Ryobiz logo on white, 1080 × 1080).

## 1.0.1 – 19 Oct 2026

- Commands now trigger from plain requests in claude.ai chat, where they load as skills, and
  ask for missing details when no arguments are passed.
- README shows the Cowork command names (`/ryobiz:brief`, `/ryobiz:month-end-rent`,
  `/ryobiz:new-sale`) and explains that chat uses plain requests instead.

## 1.0.0 – 18 Oct 2026

Initial release.

- Connects the Ryobiz remote MCP server (`https://api.ryobiz.in/mcp`, HTTP, OAuth sign-in).
- Skills: `ryobiz-getting-started`, `daily-brief`, `shop-sales`, `shop-purchases-inventory`,
  `shop-deliveries`, `shop-finance-gst` (with GST reference notes), `rental-billing`,
  `rental-tenancy-lifecycle`, `work-management`, `team-capacity`.
- Commands: `/brief`, `/month-end-rent`, `/new-sale`.
- Safe defaults: workspace resolution first, preview before commit, explicit confirmation
  before destructive or financial changes, no workaround on permission denials.
