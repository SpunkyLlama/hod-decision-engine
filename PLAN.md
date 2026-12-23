# HoD Decision Engine plan

This plan covers the website in this repo only. The data pipeline is planned separately.

## Security

### Who can do what

| Role | People | Save on the website | GitHub (code, PRs) | Supabase dashboard |
|---|---|---|---|---|
| Commissioner and developer | 2 | Yes | Yes | Only if they maintain the database |
| Fantrax commissioner | 1 | Yes | No | No |
| Team owner or visitor | Everyone else | No, view only | No | No |

- Website access and developer access are separate. Being a commissioner never grants GitHub or Supabase access.
- Contract decisions and reputation scores are visible to commissioners only.
- Commissioners can save the same league data. Owner profiles are private to the commissioner who owns that team.

### Sign-in

Status: working for the first commissioner. The site is not published yet; the launch checks below remain.

- Commissioners sign in with Discord, through Supabase. Viewing needs no account.
- Signing in with Discord proves who someone is. It does not make them a commissioner.
- Commissioner access comes only from the commissioners list in the database, one entry per person. The database checks it on every save.
- Discord server roles are not used to grant access.
- Each commissioner turns on two-factor authentication in Discord, because their Discord account now protects league data.
- The Discord client secret is stored only in Supabase, never in this repo or the web page.

### Adding a commissioner

1. A developer creates their Supabase account, using the verified email on their Discord account.
2. A developer adds that account to the commissioners list, with the teams they own.
3. They sign in with Discord and confirm that the site shows "commissioner".

### Removing a commissioner

1. Remove them from the commissioners list. Their next save is refused, even if they are still signed in.
2. If they were a developer, also remove their GitHub and Supabase access, and replace any keys they held.

### Before launch

- [x] Public sign-ups are off in Supabase
- [x] Commissioner database rules are in place
- [ ] The site has a permanent web address, and only that address is allowed as a sign-in redirect
- [ ] All three commissioners can sign in and save
- [ ] A Discord account that is not on the list cannot save
