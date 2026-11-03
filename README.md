# datalake-auth

The OAuth consent page of the data lake's MCP server (`Colvaq/datalake`, Edge Function `mcp`), served with GitHub Pages at https://colvaq.github.io/datalake-auth/.

- `oauth/consent.html`: Supabase Auth (OAuth 2.1 server) sends the user here with `authorization_id`. The user signs in, chooses the access (read, or read and propose) and the domains, and allows or denies; the connection is recorded with `core.connect_agent`.
- No secrets: only the project's publishable key, as in the apps.
- Supabase settings (PKA): Site URL `https://colvaq.github.io/datalake-auth`, Authentication ▸ OAuth Server enabled, authorization path `/oauth/consent`, dynamic client registration on.
