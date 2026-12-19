# Attillion: notes for Claude

Original web word game: 7 prompts, 30 s each, type the rarest still-reasonable answer, up to 100 points a round; the top tier is "1 in Attillion". Live at https://bryandickinson-create.github.io/attilion/ (GitHub Pages serves the root `index.html` of `main`). Repo name has one L, the game has two.

## Build
- `sh build.sh` concatenates `src/style.css`, every `src/prompts*.js`, `src/app.js`, `src/fx.js`, `src/sound.js` into one self-contained `index.html` (also `dist/index.html`, and `dist/artifact.html` for a Claude artifact preview). Commit the built `index.html` with the source.
- A new `src/*.js` file must be added to BOTH blocks in `build.sh` and to `src/index.html` (the dev page).
- `window.ATT_BUILD` (md5 of sources) powers Settings > Check for updates.
- The owner's iPad caches the site: after each change give a cache-busting link `https://bryandickinson-create.github.io/attilion/?v=N` (last used: 134).

## Code map
- `src/app.js`: everything (modes, scoring/rarity, `BOTS`, Elo, daily, friends, shop, avatars, codes, tour, settings, admin boosts, Supabase `cloud*` functions).
- Prompt files: answers ordered most → least common. Extra rare answers appended from `prompts_more.js`, `prompts_hand.js`, `prompts_wn.js`. Kids `prompts_kids*.js`, Big Kid `prompts_big*.js`, subjects `prompts4/5.js`, seasonal `prompts6.js`, newest `prompts_new*.js`. Check ids for clashes.
- Internal ids and storage keys still say "krillion" (old name) so saved progress survives. Don't rename them.
- Phone layout rules live in `style.css` under `@container app (max-width: 520px)`.

## Backend (Supabase)
- URL `https://ankwkrxetvwtbtfiawmw.supabase.co`, publishable key in `app.js` (public, browser-safe). Never ask for or commit the secret/service_role key or DB password.
- Tables: `profiles`, `answer_counts` (+ rpc `bump_answer`), `friendships`, `messages` (SQL in `supabase-setup.sql`, `supabase-friends.sql`; both already run, safe to re-run). New tables need RLS policies AND explicit grants (auto-grant is off). Email confirmation is off on purpose.
- The owner runs SQL in the Supabase dashboard. Cloud containers usually can't reach `*.supabase.co`.

## Rules from the owner
- Only `AdminAtticus` may use a name starting with "Admin" (`OWNER_NAME`, also enforced in SQL).
- Unlock codes are stored only as hashes (`codeHash`). Never commit plaintext codes; the owner keeps the list privately. New codes go in `ADMIN_CODES`.
- Keep it simple, minimal scrolling on phones. Keep the game original.
- About 1 in 10 listed answers is a 1 in Attillion at every level (`KRILL_TOP`); top-tier answers must be reasonable. Every bot level must be able to hit one; don't change bot strength without asking.
- No question repeats within 15 questions.
