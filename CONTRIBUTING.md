# Before you change anything

Read this whole file before you touch the code, then the README. It applies to every change, small fixes too.

Everything down to "This project" is the shared part. It's worded the same in every one of my repos, sites, bots and extensions alike, so when a shared rule changes, change it in every repo's copy in the same go. A check in each repo compares this part with site-starter's copy and fails when they differ. The part from "This project" on belongs to this repo only: how changes go live here, its own decisions, a map of the code, what has broken before and a dated log of my decisions.

## When something breaks, or there are two ways to do it

Stop and ask me before going on. That covers a failing build, test or workflow, an API or site that refuses requests, data that looks wrong, and any choice between two approaches. Don't work around it quietly and tell me afterwards.

## Keeping this file current

- When I set a new rule, criteria or logic, write it into this file in the same task, in plain words. A rule for this repo goes under This project. A rule for every repo goes into the shared part of every repo's file, worded the same, starting with site-starter's copy.
- When the code's layout changes (a new folder, data file, workflow, page or shared helper), update the site map in the same commit.
- When something breaks and you find the cause, add a line under Watch out for, so it doesn't happen twice.
- Every decision I make gets a dated line in the decisions log at the end of this file, with the reason in a few words. The Decisions list holds only what's true now, so change it too when a decision replaces an old one.
- If anything you were told elsewhere disagrees with this file, ask me which one is right, then fix the wrong one.
- Every new project starts from the site-starter repo: this shared part, the rules check and an empty This project section.

## How changes go live

- Build on a preview first (a branch preview or a local run), check every page you touched, and only then show me.
- It goes live only when I say live.
- Commit messages are a few plain words starting with a capital letter, like "Add rankings page". No prefixes like feat: or fix:, no full stop, no body. A commit that only changes the look is "Minor UI patches".
- Commits are authored as Foraxsys with the account's noreply address. No co-author lines, tool names, session links or generated-by footers anywhere: commits, PRs, code, comments or the built site.
- Read the commit message and the diff back before every push.
- After fixing anything that runs by itself (a scheduled job, a workflow, a timer), run it by hand once straight away, watch it to the end and check what it wrote. Never wait for its next turn to find out.
- Keep libraries, actions and runtimes on their latest versions and check for known vulnerabilities.
- Images and charts carry no embedded generator metadata.

## Keeping the code clean

- Read the site map before adding anything. New code goes where its kind already lives, and a new file gets a plain, specific name, never something like utils2 or new.js.
- Reuse what's there: the shared helpers, pager, tabs, pickers and data loaders. Don't write a second version of something that exists or copy a block to tweak it, extend the original.
- One source for each piece of data and each rule. Where the same logic has to live in two places, the site map says so, and both change together.
- After replacing or moving a block, check that every name it used is still defined and that nothing else relied on what was removed.
- Take out dead code, unused files and debug output in the same change. No commented-out code left behind.
- Comments are short and plain. Files and functions stay focused on one job.
- A data job never replaces good data with less. A failed or partial fetch keeps the last good copy.
- When a script, stylesheet or data file changes shape, change its version or cache key so a browser never mixes old and new copies.
- Run the tests and a local preview before every push. A test that quietly skips counts as a failing one.
- Secrets live only in the repo's secrets, never in code or committed files.

## Page rules

They cover everything a project shows: site pages, popups, settings pages, panels and bot embeds. Where a rule only makes sense for a website, like page height, it applies to the sites. Check every page you changed against this list before showing it. When a page is edited, recheck the whole page, not only the part you edited.

Text
- Titles, short labels, bare numbers and one-line notes only. No intro paragraphs, explaining subtitles or method notes on screen, those go in the README.
- Short wording on every page, never the full wording for something obvious. A count goes in brackets after its name, Erangel (6), not "Erangel, 6 matches". A table heading is a word or the usual short form (Pts, Place, Kills). Text the page works without comes out.
- No leftover or placeholder text.
- Never name, list, link or credit data sources on screen. The only exceptions are a credit a licence legally requires, which I decide on, and the filing links on Market Study.
- No decorative foreign-language text.
- Never write the same name twice, like a tag next to its own name.

Layout
- No blank space. Cards side by side are the same height and fill their row, a lone last card takes the full row, the footer stays at the bottom.
- Cards stay a fixed size. Long lists page in place (‹ 1–8 of N ›), charts don't grow, no "Show all". Use one card with tabs or a switch instead of ragged grids or split pages.
- Every page is about the same height at desktop width, roughly 1,500 to 1,850px. Fill a thin page with useful side cards or merge it with another, don't leave it short or stretch it long.
- An empty chart or card drops out with one short line saying what's missing. A filter that leaves little data still fills the page, for example by showing every state together instead of a tab per state.
- Nothing repeats on a page, matching text in a row wraps the same way, nothing overlaps at any width.
- The header never scrolls sideways or gets cut off. When its links don't fit on one row, on phones and small tablets, it keeps only the logo with the name, the site-wide picker if there is one, and a menu button. The links to pages or sections open from it in a two-column panel under the header, the current one marked, with the theme switch below them. A tap outside, Escape or picking a link closes it. Check it at 320, 360 and 412px wide and in both themes.
- A site that doesn't have this phone menu yet gets it with its next change, whatever that change is.
- Cards show only what matters. Details already on an item's own page aren't repeated on its card.
- A redesign is a proper rethink, never a patch.

Data
- Accurate and consistent everywhere, no duplicates of one item, no stale states like a finished event still showing Live.
- Everything updates by itself, and every fix has to hold for all items without me checking each one.
- Show data on our own pages instead of linking out to other sites.
- Don't show anything that doesn't work right now: no empty feature boxes, no video or live parts when nothing is live.

Controls
- Pickers and dropdowns are custom and good looking, with logos where they help, search and keyboard support, each item shown once and sensible defaults. Never the browser default.
- No duplicate filters on a page.
- Charts adapt to how much data there is and react to filters.
- Rows and cards open their item on click.
- Live parts move by themselves at a sensible speed, with controls where they help.
- A loading animation only when a page really needs the time. Motion stays smooth.

Look
- Never generic or template looking.
- The homepage is attractive and smart, not crowded or repetitive.
- A polished footer with grouped page links.
- Icons, logos and artwork are artistic and original, never machine-made looking, and share images are rich, not bland. Show me a preview and get my OK before pushing any of them.

Security
- Strict security headers, right click and dev-tools shortcuts blocked, a console warning against pasting code.
- No personal details anywhere: no real names, gamer tags or personal addresses in pages, links or code.

## Suggest these first

Some choices depend on the project. For these, tell me in a line or two what you plan and wait for my OK: theme, a global filter, where data and logos come from, hiding inactive items, live features and refresh speed, video, and extras like share images, spoiler-free mode, a season recap, add to calendar or RSS. Smart ideas are welcome too, pitch them at the start and wait for my OK.

# This project

Tempestune is my Rimuru Tempest themed Discord music bot. It runs 24/7 on my PC and stays separate from every other bot in code and process.

## How changes go live here

- Changes are committed straight to main for now, PRs come later.
- Build in small stages and show me the plan for each stage before building.
- Test in my test server before pushing, never in its bar lupin channel. The PC picks up a push through the tray's update check.

## Decisions

- Completely free: no paid APIs or hosting, one-click start with boot.cmd, stop with stop.cmd.
- The persona is Rimuru: calm, friendly, a little playful, with the Great Sage voice for search and errors. Keep it light, no official anime artwork or long show quotes.
- Icons, avatar and emojis are original or properly licensed, previews first. The current set is the slime glow icons built on Lucide.
- Sources in order: JioSaavn first for known songs, then YouTube, SoundCloud only as a last resort. Spotify, Apple Music and Deezer links are read for their song details only.
- YouTube stays switchable and isolated, so the bot keeps working when it breaks. No spare YouTube account is logged into the bot.
- Full original songs, not remixes.
- The player card is buttons only, with a private Skills panel. Buttons edit the message they're on.
- It leaves an empty voice channel after 2 minutes.
- Last.fm scrobbles on its own once someone connects, no extra stats commands.

## Site map

How it fits together: the bot (TypeScript, discord.js) talks to a local Lavalink node that plays the audio. A local relay fetches audio with yt-dlp into a small cache and serves it to Lavalink on this PC only. The tray icon runs and watches both.

Folders
- src/: main.ts (start-up), commands.ts (slash and text commands), music.ts (queue and playback), card.ts (the player card), rank.ts (picks the right song and upload), relay.ts (yt-dlp cache), saavn.ts (JioSaavn), links.ts (reading Spotify and other links), sage.ts (the persona's lines), icons.ts (the emoji set), db.ts (SQLite in tempestune.db), settings.ts and config.ts (server settings and .env), lastfm.ts, stats.ts, library.ts, featured.ts, alerts.ts, upkeep.ts, keep.ts, log.ts.
- lavalink/: the Lavalink node config.
- tray/: the tray icon scripts. scripts/setup.ps1: first-run setup.
- assets/icons/: the icon set and its licence.

Running it
- Copy .env.example to .env, then boot.cmd. npm run dev for a watch run, npm run check for types.

## Watch out for

- Lavalink can't play SoundCloud's AAC-only streams, which is why SoundCloud goes through the relay.
- Spotify developer apps need Premium, so Spotify links are read from the public embed page.
- YouTube's bot checks come and go. When YouTube refuses a song, the bot falls back to SoundCloud.

## Decisions log

- 2026-11-15: Built in stages, free only, runs on my PC. SoundCloud through a local yt-dlp relay, Spotify links from the embed page.
- 2026-11-15: Slime-blue Lucide icon set approved, tray icon added.
- 2026-11-23: JioSaavn first, SoundCloud last. No spare YouTube account in the bot.
- 2026-11-23: Slime glow icons, button-only player card with a private Skills panel.
- 2026-11-23: Last.fm auto-scrobbling, no stats commands.
- 2026-12-21: The shared rules' master copy moved to site-starter, which is public, so no repo names another project.
- 2026-12-22: Phone menu made a rule for every site, rows of header links were getting cut off on phones. Worded the same in every repo.
- 2026-12-27: A job that runs by itself gets run by hand once right after a fix, made a rule for every repo, waiting for the next turn leaves a bad fix standing for hours.
- 2026-12-30: Short labels, short table headings and no text a page works without made a rule for every repo, long wording for obvious things looked bad on the pages.
