# Oscars 2027 Pool

A mobile-first app where 10–20 invited friends predict the winners of the 99th Academy Awards
(ceremony: **March 14, 2027**), earn points for correct picks, and follow a live leaderboard.

- **Built and hosted on Lovable** (Lovable Cloud / Supabase backend)
- Editor: https://lovable.dev/projects/5fbfb2f4-70e5-4aba-b286-feba8d3c77b1
- Preview: https://id-preview--5fbfb2f4-70e5-4aba-b286-feba8d3c77b1.lovable.app

## How it works

| Topic | Decision |
|---|---|
| Joining | One shared link. Players enter a name plus a 4-digit PIN, which they use to recover their entry on another device. No accounts. |
| Categories | 10: Picture, Director, Actor, Actress, Supporting Actor, Supporting Actress, Original Screenplay, Adapted Screenplay, Animated Feature, International Feature |
| Scoring | Weighted: Picture 5 · Director/acting 3 · Screenplays 2 · Animated/International 1 (max 26). The admin can edit the point values. |
| Tiebreaker | Guess the ceremony runtime in minutes. Closest guess wins. |
| Lock | Default 2027-03-14 23:00 UTC (7 pm ET). The admin can change it. |
| Visibility | Before the lock, each player sees only their own picks. After the lock, everyone's picks are visible. The server enforces this. |
| Leaderboard | Updates in real time as the admin marks winners during the ceremony. |
| Admin | Lives at `/admin` behind a password (Lovable secret `ADMIN_PASSWORD`). The admin edits nominees (with bulk paste), sets the lock time, marks winners live and enters the runtime. |
| Language / UI | English, mobile-first, black-and-gold "red carpet" theme. |

## Timeline / to-do

- [ ] Set the `ADMIN_PASSWORD` secret in Lovable.
- [ ] **Late Jan 2027:** nominations are announced. Replace the placeholder nominees in `/admin`.
- [ ] Publish the app in Lovable and send the share link to players.
- [ ] Mar 14, 2027: votes lock just before the show. Mark winners live in `/admin`.

## Source code

The app code lives in the Lovable project. To keep a copy in this repo, connect the project to
GitHub from the Lovable editor (GitHub → Connect). Lovable syncs into its own repository,
which you can mirror into this folder if you like.
