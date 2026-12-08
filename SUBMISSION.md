# Cursor Marketplace submission

## Listing details

- **Name:** Pageree
- **Organization handle:** pageree
- **Repository:** https://github.com/Pageree/cursor-plugin
- **Website:** https://pageree.com/
- **Documentation:** https://pageree.com/docs#cursor
- **Support:** support@pageree.com
- **Logo:** `assets/logo.svg`
- **Logotype URL:** https://raw.githubusercontent.com/Pageree/cursor-plugin/main/assets/logo.svg
- **Category:** MCP / publishing (choose the closest available category)

### Short description

Create and publish pages, forms, quizzes, presentations, demos and courses from Cursor, with hosting, form delivery and analytics through Pageree.

### Full description

Pageree gives Cursor the tools to take a page, a form, a deck, a narrated demo or a short course from an idea to a live URL, and improve it from real traffic data. Create a draft, review its private preview, publish it, have each form submission delivered to an email address or a webhook, and read analytics by section, scene or lesson from the same conversation. Demos and courses get a voice-over in any of 91 languages and music from Pageree's own library.

The plugin connects to Pageree's hosted MCP server. Sign in with your Pageree account using OAuth; no local server or API key setup is required. Page-building guidance is delivered by the service alongside its tools.

Start with: "Use Pageree to create a page for my product. Ask me about the product and audience, then show me a draft before publishing."

## Release checks

- [x] Validate the manifest, MCP configuration, and logo path.
- [x] Publish the repository with public visibility.
- [x] Install the plugin locally in Cursor and confirm it appears.
- [ ] Complete OAuth in Cursor with a Pageree test account.
- [ ] Call `whoami` and `list_pages` successfully through Cursor.
- [ ] Submit the repository at https://cursor.com/marketplace/publish.

Record actual results here before submission. Do not mark the Cursor checks complete based only on static configuration validation or an HTTP health check.

### Validation record — 2026-09-15

- Manifest name/version, HTTPS URLs, logo file, and exact MCP endpoint validated with Node assertions. The README JSON example matches `mcp.json`.
- SVG passes `xmllint --noout`.
- GitHub confirms the repository is public with `main` as its default branch.
- Plugin files copied to `~/.cursor/plugins/local/pageree/`. After sign-in, Cursor lists `pageree` as a plugin needing authentication and opens the Pageree consent screen. OAuth approval and tool execution remain pending.
- Marketplace application prepared in the browser; not submitted. Submission is on hold at the owner's request. Submission also accepts Cursor's [Publisher Terms](https://cursor.com/marketplace-publisher-terms).

Cursor's [submission checklist](https://cursor.com/docs/reference/plugins) and [local testing guide](https://cursor.com/docs/plugins#test-plugins-locally) are the source of truth for packaging and review requirements.
