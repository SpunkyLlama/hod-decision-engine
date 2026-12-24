# HoD Decision Engine plan

This plan covers the website in this repo only. The data pipeline is planned separately.

## Order of work

1. Finish the launch checks for commissioners.
2. Add the front page.
3. Add the Hoops site.
4. Add owner sign-in and decision submissions. This has to be ready before the next baseball decision deadline.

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

Status: live at https://spunkyllama.github.io/hod-decision-engine/. Two commissioners have access. The third is added once testing is done.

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
- [x] The site has a permanent web address, and only that address is allowed as a sign-in redirect
- [ ] All three commissioners can sign in and save
- [ ] A Discord account that is not on the list cannot save

## Front page

Status: planned. Details for the front page and the Hoops site are in https://github.com/SpunkyLlama/hod-decision-engine/issues/5.

Visitors land on a page with one icon for each league and pick where to go.

| Icon | Goes to |
|---|---|
| Baseball | The Decision Engine in this repo |
| Hoops | The new Hoops site, below |
| Football | [GM Desk](https://benjamininja.github.io/Python-PowerBI-DynastyFantasyFootball/), built by benjamininja, as a plain link. Nothing from it is copied or hosted here. |

- The page is static and needs no sign-in.
- The front page takes over the site's main address, and baseball moves to its own page, such as `/baseball/`.
- Moving baseball changes where Discord sends people after sign-in. Allow the new address in Supabase before the move, and test sign-in after it.
- Each page links back to the front page. The football site links back only if benjamininja wants to add that.

Done when: all three icons open the right site on a phone and a computer, and commissioner sign-in still works at the new baseball address.

To decide:

- [ ] Confirm with benjamininja that GM Desk is the right page to link to
- [ ] Icons for the three leagues. Avoid official league and team logos, which are trademarked.

## Hoops site

Status: planned. The data is already in Supabase: 28 teams in two divisions, with standings, rosters, salaries, contract types and draft picks.

First version, view only:

- Standings by division
- A page for each team: record, points, roster, salaries, contract types and draft picks
- Draft results
- Search for a player to see which teams have them. The same player can be on one team in each division, so always show the division.

Rules:

- It lives in this repo at its own address, such as `/hoops/`, and shares the baseball site's look.
- It reads only data that visitors are already allowed to see. It needs no sign-in and saves nothing.
- It shows when the data was last updated.
- Baseball calculations are not reused. Projections, trade values and scoring are specific to baseball.

Done when: every one of the 28 teams opens with its current roster, and the totals match Fantrax for a few teams checked by hand.

To decide:

- [ ] The name shown on the site

Later, as separate work: contract decisions for Hoops. They need Hoops contract rules and their own tables, and commissioner access must be set per league first, because today it covers everything.

## Owner sign-in and decision submissions

Status: planned. Baseball only at first.

Owners sign in with Discord and submit Keep or Release for their own players. Commissioners no longer have to type decisions in for them.

### How an owner gets access

1. The owner signs in with Discord. This creates an account that can see and save nothing extra.
2. A commissioner opens an approval screen, picks the owner's team or teams, and approves.
3. The owner sees their own team's decisions and can submit them.

Commissioners do all of this on the website. It needs no SQL and no Supabase access.

### What each person can do

| | Own team's decisions | Other teams' decisions |
|---|---|---|
| Owner, before the deadline | See and submit | Hidden |
| Owner, after the deadline | See only | To decide |
| Commissioner | See and submit | See and submit |
| Signed in, not approved | Hidden | Hidden |
| Visitor | Hidden | Hidden before the deadline, to decide after |

### Rules

- The database enforces team ownership and the deadline. Hiding a button is not enough.
- An owner can change only the decision and note, never salaries or contract details.
- Every change records who made it and when, so a dispute can be settled.
- Commissioners can correct a decision after the deadline, and the correction is recorded too.
- When a team changes hands, a commissioner moves it to the new owner and the old owner loses access at once.

### Before sign-ups open

- [ ] Review every database rule that applies to signed-in accounts
- [ ] Confirm that an unapproved account can read and save nothing beyond what a visitor can
- [ ] Confirm that an owner cannot read or change another team's decisions, or change anything after the deadline
- [ ] Try it with two or three owners before inviting the rest

Until these pass, public sign-ups stay off in Supabase.

To decide:

- [ ] The decision deadline, with its time zone
- [ ] Whether all decisions become public after the deadline
- [ ] Whether a commissioner who owns teams can see other teams' decisions before the deadline
- [ ] Whether co-owners are allowed. Today a team can belong to only one person.
