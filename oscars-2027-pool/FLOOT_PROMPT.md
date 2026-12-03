# Prompt for rebuilding the Oscars 2027 Pool in Floot

Paste everything below the line into a new Floot project.

---

Build "Oscars 2027 Pool": a mobile-first web app where a small group of friends (10–20 people) predicts the winners of the 99th Academy Awards (ceremony: March 14, 2027), earns points for correct picks, and follows a real-time leaderboard on ceremony night. English only. Use the built-in database and server-side logic. Enforce all security and visibility rules on the server, not just in the UI.

## Look & feel (modern, premium)
- Sleek modern mobile app quality, with a subtle Oscars identity.
- Colours: a deep charcoal base (#0B0B0F) with layered surfaces and hairline borders at low opacity. Use a champagne-gold gradient sparingly as the accent (primary buttons, active states, progress bars, winner highlight). Add one muted teal accent for secondary info. WCAG AA contrast.
- Type: Inter for all UI text. An elegant display serif (Playfair Display) only for large page titles. Tabular numbers for scores and the countdown.
- Large rounded cards and soft shadows. The sticky header and the bottom tab bar are frosted glass. The bottom tab bar has icons and labels, and the active tab is shown as an animated gold pill.
- Horizontal category buttons stick to the top of Ballot, Watched and Categories so players can jump between categories.
- Nominee cards look like posters: the film poster if one is set, otherwise a tasteful gradient tile with initials. A selected pick gets a gold ring and a check badge with a spring animation.
- Leaderboard: a podium for the top 3, an animated reorder when scores change, points that count up, and the current player highlighted.
- A segmented countdown pill (days/hours/min/sec). Subtle, fast animations that respect reduced-motion settings. Skeleton loaders, toasts, safe-area padding, and home-screen icons and metadata.
- Landing page: a big title, the ceremony date, and a clean join card on a subtle spotlight background.

## Players (no accounts)
- Everyone uses one shared public link. To join, a player enters a unique name (case-insensitive) and a 4-digit PIN. The app stores a secret player token on the device, so the same device returns to the same player.
- "Recover my entry": a player enters their name and PIN on another device to get back into their entry.
- All writes are verified on the server with the player's token. Players can change only their own data.

## Categories (10) and points
Best Picture 5 · Director 3 · Actor 3 · Actress 3 · Supporting Actor 3 · Supporting Actress 3 · Original Screenplay 2 · Adapted Screenplay 2 · Animated Feature 1 · International Feature 1 (max 26). The admin can edit the point values.
- Each nominee has a name, a film, and an optional image/poster URL. Best Picture has up to 10 nominees; the other categories have 5.
- Nominations are announced on January 21, 2027. Until then, seed clearly labelled placeholder nominees and show a "Placeholder nominees" banner while any remain.

## Films & posters
- Use a `films` table with a unique, case-insensitive title. Nominees link to a film. In film categories (Picture, Animated, International) the nominee is the film itself; in person categories, link the nominee to the film they're nominated for.
- Each film has an optional poster URL. If a TMDB_API_KEY secret is set, fetch posters automatically from TMDB by title (the admin can override them). Show the TMDB attribution.

## Ballot
- One card per category; tap a nominee to pick it (one pick per category). Picks save automatically. Show the points per category and a progress count ("7 of 10 picked").
- Tiebreaker field: "How long will the ceremony run (in minutes)?"
- A countdown to the lock time. After the lock, the ballot is read-only.

## Lock & visibility (server-enforced)
- The lock time is stored in settings and editable by the admin. Default: 2027-03-14 23:00 UTC (7 pm US Eastern).
- Before the lock: a player can read only their own picks. Others see only that a player has joined and how many categories they've filled.
- After the lock: everyone's picks are visible, and nobody can change them.

## Watched tab (stored per player in the database)
- Players tick the nominated films they've watched. Each tick is saved to that player's account in the database, keyed by player and film, through a token-verified server function. Ticks are never stored only on the device, so they survive switching devices.
- A tick applies to the film everywhere it appears. Watching does NOT lock at the lock time.
- Two views: grouped by category, or one A–Z list of films with their categories shown as chips. A progress bar ("X of Y watched") and an "All / Not watched yet" filter.
- A "Group" section shows each player's "X/Y watched" count; tap a player to see their films. Watched lists are visible to everyone at any time. A 🎬 X/Y badge appears on the leaderboard, and a small "watched" mark appears on ballot cards.

## Leaderboard (real-time)
- Shows each player's points, number of correct picks, and the maximum points they can still gain. Updates live as the admin marks winners.
- Tiebreaker: the runtime guess closest to the actual runtime (over or under), otherwise a shared rank.
- After the lock: tap a player to see their ballot with ✓/✗. A Category view shows who picked which nominee, plus the winner.
- Confetti and a winner banner once all winners are marked.
- Compute scoring in one database function or view, so it's consistent everywhere.

## Admin (/admin, password from an ADMIN_PASSWORD secret, checked on the server)
- The admin can:
  - edit categories and point values;
  - add, edit, remove and reorder nominees, including a bulk paste with one "Name — Film" per line (films are created or linked automatically);
  - set the lock time;
  - mark and undo the winner of each category live;
  - enter the actual ceremony runtime;
  - remove a player or reset a player's PIN;
  - copy the share link.

## Pages
/ (join), /ballot, /watched, /leaderboard, /categories, /player/:id (after lock), /admin. Mobile tab bar: Ballot · Watched · Leaderboard · Categories.
