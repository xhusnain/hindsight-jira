# Hindsight for Jira

Hindsight remembers the decisions your team makes in Jira comments and Confluence pages, and warns you when new work
goes against one.
Built on Atlassian Forge for Codegeist 2026.

**[Install Hindsight on your Jira Cloud site](https://developer.atlassian.com/console/install/36668444-48a3-4268-9451-87edb1a4eebf?signature=AYABeDeIL5%2FCToMRG5m%2BsTPbfZsAAAADAAdhd3Mta21zAEthcm46YXdzOmttczp1cy13ZXN0LTI6NzA5NTg3ODM1MjQzOmtleS83MDVlZDY3MC1mNTdjLTQxYjUtOWY5Yi1lM2YyZGNjMTQ2ZTcAuAECAQB4CxqLTo9l4lqXuFjNim1xJM%2Bp%2F3TVP9xHS2BrU5DRRucBuxoO7GuTx2kNTr9n%2BD3DPQAAAH4wfAYJKoZIhvcNAQcGoG8wbQIBADBoBgkqhkiG9w0BBwEwHgYJYIZIAWUDBAEuMBEEDBgE6ogitg%2FpxQq2lQIBEIA7rk0OsWt73%2B6wYjve24qlEM6EnCHQ7eaDvEm2D1MFRZe9GppjolYaNNH6HAlM9j0eOrJkLJiEzi%2B6ZPEAB2F3cy1rbXMAS2Fybjphd3M6a21zOmV1LXdlc3QtMTo3MDk1ODc4MzUyNDM6a2V5LzQ2MzBjZTZiLTAwYzMtNGRlMi04NzdiLTYyN2UyMDYwZTVjYwC4AQICAHi9bVMAkme4qVQX1fQHo6ePw3H40A7cGfz7yrmSfBWMXgE8oXUkQBxpOsN16UJHnMARAAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMwqVWsP1zH8wc%2BHnEAgEQgDvEEh0%2BofOqq8xZ1t%2BtL0V%2BVdUPQo5KMXjB702VhBjyk90fqIzwoIqFPGqeIzICzeudIiQ8EdoNRQ7fjwAHYXdzLWttcwBLYXJuOmF3czprbXM6dXMtZWFzdC0xOjcwOTU4NzgzNTI0MzprZXkvNmMxMjBiYTAtNGNkNS00OTg1LWI4MmUtNDBhMDQ5NTJjYzU3ALgBAgIAeDYASx0XCjkny4iLV6vz%2BKtEGSGT6kdt0QRpkn6D%2FlVEAY64LobvcmSomRpHjDIwWiQAAAB%2BMHwGCSqGSIb3DQEHBqBvMG0CAQAwaAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAyfn8kXESewRVZlkqYCARCAO0H7JRhPI4%2Fx3DSXgqQJYxBOPvl9QLplKElIHIYcewwwVPNw9MP%2BoHBgbUe%2B4VuOLeBXbjq3afJ%2BELgkAgAAAAAMAAAQAAAAAAAAAAAAAAAAAP%2FBh%2BTxfC%2F59KJ3vIzNpEb%2F%2F%2F%2F%2FAAAAAQAAAAAAAAAAAAAAAQAAADJWEHl4XsjW6pJZISR%2BC59pDMzQ4SKSUw349B4b2E4yn3auIEvNJMui8qCPsD6OKk6%2BXDRxnXgm7mWLI5e%2FGDprwTA%3D&product=jira)** (Jira site admins).

## Use Hindsight from Claude Code, Cursor or any MCP client

1. A Jira site admin turns on **Atlassian Administration → Apps → Sites → (your site) → Connected apps → Hindsight →
   Tools → Enable tools**.
2. Add the server: `claude mcp add --transport http hindsight https://mcp.atlassian.com/forge/36668444-48a3-4268-9451-87edb1a4eebf`
3. Run `/mcp`, pick **hindsight**, sign in and approve.
4. Optional: copy [skills/decision-memory/SKILL.md](skills/decision-memory/SKILL.md) into your agent's skills folder
   (for Claude Code: `~/.claude/skills/decision-memory/SKILL.md`) so it knows when and how to use the tools.

Tools: `find-decisions`, `get-decision`, `check-contradiction`, `propose-decision`.

## Legal

- [Privacy policy](PRIVACY.md)
- [Terms of use](TERMS.md)

Questions or problems: open an issue in this repository.

The SKILL.md file is released under the MIT license.
