# Changelog

All notable, user-visible changes to Petty. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versions are MAJOR.MINOR.PATCH, but not
strict [Semantic Versioning](https://semver.org/spec/v2.0.0.html): every release raises the patch
number, also when it adds features, and a new minor or major is started by hand (see "Releasing" in
`CLAUDE.md`). Read a release's section before you upgrade.

## [Unreleased]

## [1.5.65] — 2026-12-19

### Security
- The server image runs Node.js 26.15.1. Node.js 26.15.0 was a security release, and 26.15.1 fixes a
  critical flaw in JSON.parse. The image ran 26.13.1 (PETTY-554).
- The image's pnpm is 11.29.1, whose own copy of tar (its archive reader) is 8.0.2: tar 7.5.22 had
  19 high-severity flaws. Alpine's OpenSSL and BusyBox fixes come with the rebuild.
- Updated dependencies that had known flaws: cross-spawn 7.1.2 (command-line and MCP add-on, only on
  Windows), minimatch 11.0.12 (server), ws 8.23.1 (web app, through the sign-in library).

## [1.5.64] — 2026-11-26

### Changed
- Maintenance only: dependency and build updates.

## [1.5.63] — 2026-11-19

### Security
- The server image no longer has glob 13 and minimatch 10, which have denial-of-service flaws
  (GHSA-3g3m-2fjr-6pw4, GHSA-g3hv-75wg-m249). Petty never gave them a pattern from a request. The
  image and the build tools now use glob 14 and minimatch 11 (PETTY-430).

## [1.5.62] — 2026-11-18

### Changed
- Maintenance only: dependency and build updates.

## [1.5.61] — 2026-11-18

### Changed
- Maintenance only: dependency and build updates.

## [1.5.60] — 2026-11-18

### Fixed
- The server no longer stops when Postgres ends its connections: on a database restart, an update of
  the database image, or a switchover to another database server. Before, a connection that waited
  unused in the pool got that error, and the API process exited (about 8 s down until it started again).
  Now it logs "database connection lost" with the error code and opens a new connection for the next
  request (PETTY-530).

## [1.5.59] — 2026-11-18

### Security
- "Start a new list of trusted keys", in the warning that the server sent an older copy of that list
  or none, now saves a new, empty list, and asks first. Before, it took the server's older copy, and
  with it a person, an access token or a drawer key that you had given up since. Only your display
  choices carry over (totals, places, the picture, what counts in the total, item tags). Each drawer
  that someone else shared opens again after you confirm that person's safety number. Access tokens
  you made before get no new drawer keys: make new ones where you need them. The account's other
  browsers take the new list without a second warning (docs/threat-model.md; PETTY-525).
- A drawer whose key came from someone who is no longer a member, and whom you cannot confirm (for
  example after a new list), stays closed and now says so: ask the drawer's owner to open Petty. Their
  app replaces the key after a member leaves and wraps the new one from them, so the drawer opens once
  you confirm the owner. Petty never takes that person's key from the server instead (PETTY-526).

## [1.5.58] — 2026-11-18

### Security
- A released image serves at `/downloads` the very files of its GitHub Release (`petty.mjs`,
  `petty-mcp.mjs`, `petty.mcpb`, `petty-skill.zip`): the release builds them once, signs them, and puts
  those bytes in the image, then reads them back out of the image and stops before it signs or publishes
  anything if one differs. Before, the image packed its own copies, which nothing compared with the
  signed files. So `gh attestation verify` and `SHA256SUMS` now also pass on the copy that a Petty
  running a release serves, unless someone changed it (docs/cli.md, "Check what you download";
  PETTY-522).

### Fixed
- The web app checks the entries that a tool wrote (the command line or the AI add-on, with an access
  token) also when it starts with no network. Before, it reported them as entries it could not verify
  and left them out of the balance until the network was back. It keeps each person's token approvals
  with the rest of its offline copy. A token revocation the app has seen stays in force, also when the
  server later stops reporting it (PETTY-523).

## [1.5.57] — 2026-11-18

### Security
- Tab completion in PowerShell no longer puts the words typed so far on the command line of `petty`.
  On Windows, through a `petty.cmd` as docs/cli.md advised, `cmd.exe` read that line again and ran what
  followed a `&` or `|` in a word, such as in a drawer's name chosen by someone you share it with. The
  finished line you run goes through `cmd.exe` too: docs/cli.md now makes `petty` a PowerShell function.
  If you made a `petty.cmd`, delete it and add the function, then open a new PowerShell (PETTY-510).

### Fixed
- Tab completion in PowerShell on Windows offers a name with letters such as `ü` or `›` as it is, and
  gives petty a word with a `"` before the one being typed as it is. Before, PowerShell read the names in
  the console's code page, and the `"` could be lost on the way to petty (PETTY-510).

## [1.5.56] — 2026-11-18

### Fixed
- An import refuses a file whose amounts could add up past the largest exact number ("The amounts in
  that file add up to a number too large to keep exact. Nothing was imported."). Before, it made a
  drawer that opened as damaged. It also checks every drawer in the file before it makes the first, so
  a refused file leaves nothing half imported (PETTY-519).
- Tab completion in bash offers a name with `*`, `?` or `[` as it is. Before, bash replaced it with the
  names of matching files in the current folder. Load the script again (`eval "$(petty completion -s
  bash)"`, or open a new shell) to get the fix (PETTY-519).

### Changed
- Petty checks a drawer it opens against upper limits: 1 000 items, 25 000 checks, 4 000 characters in
  a check's comment, 120 in the drawer's name. No drawer made in Petty comes near them. A drawer over
  one opens as damaged, and nothing is written over it (PETTY-519).

## [1.5.55] — 2026-11-17

### Added
- Petty keeps earlier copies of your list of trusted keys and of each drawer's photo for 30 days. If
  your list stops opening (after a failed save, a bug, or a change made directly on the
  server), the home screen offers to put back the newest copy that opens, after you confirm. A
  drawer's owner finds replaced and removed photos under "Earlier versions" and can put one back. A
  kept photo counts toward the owner's storage until it ends: a new photo adds its whole size, and
  removing one frees its space only after 30 days (deleting the drawer frees it at once).
  Deleting your account deletes the copies at once. Operators: migration 023 adds two tables, and the
  hourly `maintenance` log line has a new count, `kept_copies`.

## [1.5.54] — 2026-11-17

### Added
- `petty` takes an item's page in Petty, copied from the browser's address bar
  (`https://<your petty>/drawers/…/lines/…`), wherever it takes an item, and `petty move` takes a
  drawer's page (PETTY-515).

### Fixed
- `petty` finds an item by its id also when the id is not a UUID, as items made before item ids had
  to be UUIDs have. Before, the id that `petty find` and `--json` print for such an item was not
  found when you gave it back. The quoted form that the AI add-on shows works too (PETTY-515).
- When `petty` and your Petty do not match at sign-in, the message now names the `petty.mjs` to
  download for your Petty's version, with the page that shows how to install it (PETTY-515).

## [1.5.53] — 2026-11-17

### Security
- Changing a drawer's document (its lines, names, tags, places and checks), replacing or removing a
  drawer's photo, and saving your own settings document now need proof of your vault key, as deleting
  a drawer already did (PETTY-513). Someone who signs in with your login password alone, or with a stolen
  session, can no longer replace them. The app sends the proof by itself; nothing changes for you. An
  open tab from an older Petty cannot save these until it is reloaded. Access tokens (the AI add-on and
  the command line) need no proof: one was needed to make the token.

## [1.5.52] — 2026-11-17

### Security
- The `petty` command line keeps its token in your system's keychain (PETTY-276): the macOS keychain,
  the Secret Service on Linux (`secret-tool`), or Windows Credential Manager. `~/.petty/hosts.json`
  then keeps only the token's name and `"token_in": "keychain"`. The token never goes on a command
  line. A token an older `petty` left in the file moves to the keychain the first time a command uses
  it. Without a keychain, or when it fails, the token stays in the file, with one note on stderr.
  `PETTY_TOKEN_STORE=file` keeps it in the file always. `petty auth status` says where the token is,
  and `petty auth logout` removes it from the keychain too. An older `petty` does not see a token in
  the keychain: sign in again with it.

## [1.5.51] — 2026-11-17

### Changed
- Maintenance only: dependency and build updates.

## [1.5.50] — 2026-11-17

### Added
- Two panes on a wide screen (900 px and up). The list of drawers stays on the left, and the drawer or
  item you open shows on the right, with its row marked in the list. With nothing open, the right side
  shows the total and the picture. The keyboard follows: opening a row moves to the drawer's title, and
  Escape or "Back to the list" goes back to its row. Links to a drawer or an item open both panes. On a
  phone nothing changes.
- With Clerk sign-in, the metrics count sign-ins and refused session tokens (PETTY-285). Before, Petty
  counted no sign-in under Clerk at all. `petty_auth_events_total` has three new `event` values:
  `clerk_signin` (the first request with a Clerk session that Petty has not seen),
  `clerk_token_expired` and `clerk_token_invalid` (a session token Petty refused, and why). A new table
  remembers the sessions seen, by a hash of their id and with no link to an account, so a restart does
  not count one twice; housekeeping deletes a row 30 days after the session was last used. The upgrade
  adds the table (migration 022); there is no new setting.

### Fixed
- Without `EMAIL_KEY`, the housekeeping log no longer counts every stored address as sealed with an
  unknown key (`emails.unknown`), and no longer warns "set EMAIL_KEY" on each run (PETTY-359).

## [1.5.49] — 2026-11-17

### Security
- An instance can keep its users' email addresses out of its database. With the new setting
  `EMAIL_KEY` (32 random bytes: `openssl rand -base64 32`), the server seals every address with that
  key before it stores it, and seals the ones already stored in its hourly housekeeping. Sign-in, invites
  by address and every email work as before. A copy of the database without the key shows no address.
  Keep a spare copy of the key: without it no address can be read and nobody can sign in. The server
  refuses to start without the key once addresses are sealed. `EMAIL_KEY_OLD` changes the key, or turns
  sealing off again. Without `EMAIL_KEY` nothing changes (docs/deploy.md, "Email key").

## [1.5.48] — 2026-11-16

### Fixed
- A drawer that cannot be shown offers only the ways out that help. "Earlier versions" (put back an
  older copy of the drawer) now shows only where the drawer's own data is at fault, not where its
  entries are: putting back a copy leaves every entry as it is. For entries out of order or repeated,
  the drawer now says to ask whoever runs the Petty server to check them. For amounts too large to
  show, it says to count the wrong item again with the command line or the AI add-on, and links to
  their setup; a member who may only read is told to ask someone who can write.
- A tab opened on someone's first visit, before Petty's offline copy was ready, now also reloads onto a
  new version when one is published. Before, it kept running the old version until it was reloaded by hand.

## [1.5.47] — 2026-11-16

### Added
- A drawer's owner sees, under Members, who was invited and has not answered yet, with the role and
  when, and can withdraw an invitation. An invitation made before the drawer got a new key is marked
  out of date, because it can no longer be accepted. Inviting someone who has not answered yet says so,
  instead of "Something went wrong".

### Fixed
- Changing the passphrase, storing a new recovery code, adding or removing a passkey, making an access
  token, and deleting a drawer or the account no longer fail once when a key rotation runs at the same
  time. These calls each prove you hold your keys with a one-time challenge; a rotation running in the
  background could take that challenge first. Now they wait for each other, and a call whose challenge
  another tab or device took is sent again with a fresh one.
- An entry saved on a screen that did not yet show another member's latest count no longer makes the
  item say "The history links do not match" until the next count. Such an entry links to a row before
  that count. The web app, the command line and the AI add-on now read the rows before the count and
  accept the link when that row is there and the count had seen it. A link to a row that is not there,
  or to a row put before the count after it was made, is still reported. The web app keeps what it
  found, so it gives no false warning offline either.
- "Accept as is" shows only where it helps: when the newest entry you saw is gone or has another
  number. A link problem stays until the item is counted, and the warning now says so to people who
  can write.
- A drawer whose server sends the same entry twice now says that its entries are out of order or
  repeated. It said that the drawer's data was damaged and that its owner could put back an earlier
  version, which does not help here.
- Saving a new recovery code with a wrong login password now says "Wrong email or password." and keeps
  you signed in. Before, the app took the refusal for an ended session and signed you out.

## [1.5.46] — 2026-11-16

### Fixed
- `petty drawers` lines the amounts up again when an item name has an emoji or Chinese, Japanese or
  Korean letters. It counted characters, not the cells a terminal shows, so a long emoji name ran into
  its amount.

## [1.5.45] — 2026-11-16

### Changed
- The image runs on Node.js 26 (LTS since 2026-10-28), up from Node.js 24. CI, `.node-version` and the
  `engines` field for developing Petty move to 26 too. The `petty` command line and the AI add-on still
  run on Node 20 or newer.
- What account deletion keeps (the person's id, language, dates and public keys, so the entries they
  wrote in drawers that others keep still verify) is now deleted once nothing needs it: when no entry,
  drawer document or photo, kept document version or drawer key they wrapped for someone names them
  any more. Before, it stayed for good. Migration 019 adds the function `purge_tombstones()`, which
  the hourly or daily housekeeping calls; the request role may call it but still cannot delete
  accounts or keys itself. For operators: the "maintenance" log line has a new number, `tombstones`.

### Fixed
- On a small phone, a field that you reach with Tab (or that gets focus) in a long sheet is no longer
  hidden under the sheet's buttons at the bottom. The sheet now scrolls the field up until it is clear
  of them.
- PowerShell Tab completion now completes the word after a quoted one, for example the tag after
  `petty untag 'Kitchen tin › Cash'`, and completes inside a quoted word you are typing. Before, petty
  got the quotes as part of the name and found nothing.
- The accounts that `make seed` and `make demo` create open without the warning that the server has no
  list of trusted keys: the seeds now save the user document that the app keeps, with the confirmed keys
  of the people who share a drawer.

### Security
- The AI add-on (MCP) and the `petty` command line now show characters that are invisible but still
  read as escapes, also inside quoted names: direction controls (which can turn a line around on
  screen), zero-width marks, tag characters (which can spell out hidden instructions that a model
  reads), variation selectors, the soft hyphen and the byte-order mark. `--json` and the add-on write
  them as `\uXXXX`, so the value reads back the same; the command line's other output shows `?`. A whole
  emoji, and one joiner between two letters (as Persian and Hindi words use), stay as they are.

## [1.5.44] — 2026-11-16

### Fixed
- Accepting an invitation made before the drawer's key changed (for example after the owner removed a
  member) now says so: "the invitation is out of date, ask … to invite you again", and the invitation
  goes away. Before, the app said only "something went wrong", and the invitation came back on every
  load, because the server undid its own revoke when it refused.

### Security
- A drawer's replaced documents (its 30-day history) are now deleted after 30 days even when nobody
  changes that drawer again. Before, only the drawer's next save deleted them, so an unchanged drawer
  kept its old encrypted copies, and they counted against its owner's storage. For operators: the
  "maintenance" log line has a new number, `document_history`.
- The request log and the traces no longer show the device-login code (the one `petty auth login`
  prints) in the address of the `/device/<code>` calls. They show `/device/:code`. Before, anyone who
  could read the logs saw each code while it waited for approval.
- The Docker image no longer sets `TRUST_PROXY`. Before, it believed `X-Forwarded-For` from every
  private address, so any machine on the app's private network could pick its own client address and
  get around the per-address limits. The compose file still sets `loopback,linklocal,uniquelocal`, so
  nothing changes there. **If you run the image another way behind a reverse proxy** (Kubernetes, your
  own `docker run`), set `TRUST_PROXY` to your proxy's addresses or range before you upgrade. Without
  it, every visitor counts as the proxy's address, and the per-address limits hit everyone together.
  The app then logs one warning, `proxy_untrusted` (docs/deploy.md).

## [1.5.43] — 2026-11-16

### Added
- `petty auth status` says which drawers the token opens: every drawer (also new ones) or only the
  chosen ones, with their names. `--json` adds `scope` and `drawers`.

### Fixed
- The command line and the AI add-on no longer change a drawer's names, items or tags while the drawer
  has a newer key than the token holds (during or after a key change). They say so and ask you to open
  Petty, which passes the new key on. Before, such a change was saved under the old key with the new
  key's number, and nobody could open that version of the drawer again.
- The "something went wrong" screen names only the kind of error and its code, not its message, which
  could quote what you wrote. A date the app cannot read shows a dash instead of breaking the screen.
  Locking or signing out also clears the sync report, which names items and amounts.
- A change to your own settings list (confirmed people, tags, places, totals) that kept meeting a newer
  copy from another device now says it was not saved. Before, it gave up without a word.
- Accept, Decline and "Accept new key" on an invitation, and the offers to pass a drawer on, say so on
  the card when they fail. Confirm on the Members screen says so too.
- At the most access tokens (50) or passkeys (20), Petty now says so and what to do, instead of
  "Something went wrong".
- Self-hosting: a `VITE_SOURCE_URL` written the way `git clone` takes it (ending in `.git`, or with a
  trailing slash) now gives working source and download links.
- The command line and the AI add-on no longer show a wrong number for an item whose entries add up
  past what can be counted exactly. They show "too large to show", warn, and take only a count for it,
  as the app does. In `--json` its `balance` is `null`.

### Security
- An access token that has expired or was revoked no longer keeps its sealed key bundle and its drawer
  keys on the server, also when its owner never makes another token: the hourly or daily clean-up now
  removes them. It also removes what tokens revoked before v1.5.33 still kept. The token stays in the
  list, and entries it signed still verify.
- The calls that ask for your login password again (change passphrase, new recovery code, add or
  remove a passkey, delete the account) now check the proof of your keys first. Someone with a stolen
  sign-in but without your vault cannot use them to guess your password. Wrong passwords there also
  count per account, like wrong sign-ins: after 10 in 15 minutes the app asks you to wait.
- Petty no longer writes your last-used currency to the browser's storage, and no longer puts a tag's
  name in the page address when Manage tags opens a drawer. Both stay in memory until you lock or sign
  out; the browser kept them on disk before. An old saved currency is removed on the next start.
- A new access token, and the keys Petty later passes to tokens, get only a drawer's current key, and
  none while the app does not trust that drawer's key (for example a key rolled back, replaced, or from
  someone not confirmed). Before, a token could get the highest key the server listed.
- Clerk mode: an admin's "Revoke sessions" now also ends the person's Clerk sessions. Before, it ended
  only Petty's own sessions, which Clerk mode does not use, so the person stayed signed in.

## [1.5.42] — 2026-11-16

### Changed
- For operators: the API no longer prints Fastify's deprecation warning FSTDEP023 when it starts. The
  request log is unchanged: one "request" line per request, and none for health probes.

### Security
- The Docker Compose file now runs the `app` and `migrate` containers with a read-only file system
  (only `/tmp` is writable, in memory), with no Linux capabilities, with `no-new-privileges`, and with
  caps on processes and memory. The app may use 1 GB; set `APP_MEMORY_LIMIT` to change it. Postgres
  gets `no-new-privileges` too. If you added your own service on the Petty image, see docs/deploy.md.
- The startup log line shows only the scheme, host and port of `OTEL_EXPORTER_OTLP_ENDPOINT`. Before,
  it showed the whole address, with any user name, token, path or query in it.
- A join-link email (an invitation to an address that has no account yet) now counts against the same
  daily limits as drawer invitations (`SHARING_MAIL_PER_SENDER`, `SHARING_MAIL_PER_RECIPIENT`): one
  email per sender and address a day, and the per-sender and per-address totals. Before, one member
  could send up to 120 a day to any address. Past a limit the app says so and makes no link; you can
  still create a join link in Settings and send it yourself. `petty_mail_limited_total` has a new
  `kind="join-link"`.
- The AI add-on's server (`petty-mcp.mjs`) now stops with a message when `PETTY_API_URL` is not set.
  Before, it used `http://localhost:3000`, so a missing setting sent the token in plain text to whatever
  listened there. Set `PETTY_API_URL` in the server's `env` block (docs/agent.md). The Claude Desktop
  extension always sets it.

## [1.5.41] — 2026-11-16

### Security
- The Petty image and the backup image now install Alpine's package fixes when they are built, also
  when the base image does not have them yet. The Petty image now holds zlib 1.4, which closes
  CVE-2026-4738 for image scanners; the affected code was not built into Alpine's zlib. The backup image
  built with this change also holds postgresql16-client 16.16 and libpq 18.7. Its `pg_dump` links both,
  so test a restore after you move to the new backup image.

## [1.5.40] — 2026-11-14

### Changed
- Maintenance only: dependency and build updates.

## [1.5.39] — 2026-11-13

### Changed
- Maintenance only: dependency and build updates.

## [1.5.38] — 2026-11-13

### Changed
- For operators: the labelled counters (`petty_auth_events_total`, `petty_security_refusals_total`,
  `petty_mail_total`, `petty_mail_limited_total`, `petty_entries_total`) now start at 0 for each value
  they can count, on the metrics port and on the OTLP push. An alert on one of them has data from the
  start, and `increase()` no longer misses the first event after a restart. See `docs/monitoring.md`.

## [1.5.37] — 2026-11-12

### Changed
- Maintenance only: dependency and build updates.

## [1.5.36] — 2026-11-12

### Security
- The image runs Node.js 24.22.3, the security release of 2026-11-11 (was 24.22.1), on Alpine
  3.24.4. Self-hosters who build their own image: pull the new `node:24-alpine`.

## [1.5.35] — 2026-11-11

### Changed
- Maintenance only: dependency and build updates.

## [1.5.34] — 2026-11-11

### Security
- The web app now checks who wrote an entry against a key you hold for that person: your own key,
  the key in your list of trusted keys, or an earlier key of theirs that you had confirmed. A key that
  only the server lists is no longer enough. An entry under a known person's name that is signed with
  another key is reported and left out of the balance. Entries of someone who is not in your list,
  such as a person who left before you joined, still count and are marked "author not confirmed".
- When you accept a changed key in Members, the key you had confirmed before stays in your list, so
  the entries it signed still verify.
- An invitation from someone whose keys are not the ones in your list of trusted keys now says
  "Their key changed". You can accept it only after you chose "Accept the new key".
- After you remove a member, your app replaces the drawer key at once and no longer waits for the
  server to ask for it. Your list of trusted keys remembers the removal, so another device of yours
  replaces the key if the first one could not, and every writer's app does so when it sees that
  someone is gone. If the key must wait because a member's safety number is not confirmed, the drawer
  and its Members screen say whom to confirm.
- A drawer key from someone who left a drawer or was removed from it is refused when it is newer than
  the last one they held as a member. If the owner invited them again, compare their safety number in
  Members and choose "Numbers match".
- The command line (`petty.mjs`), the MCP program (`petty-mcp.mjs`) and the Claude Desktop add-on
  (`petty.mcpb`) can now be checked before you run them. Each release signs a build attestation for
  these files, and `gh attestation verify` passes only for a file that the release workflow built.
  The page *Use Petty with AI*, the setup lines on the landing page and in Settings, and the add-on
  buttons now take the files from the GitHub release of the version your Petty runs, not from your
  Petty. The page says how to check a file, and what stays unchecked. Before, nothing checked the
  copies that an instance serves under `/downloads/`. They are still served. A Petty that runs its own
  build has no release to point at: it offers its own copies and says that nothing checks them.
  See docs/cli.md, "Check what you download".
- Self-hosters: each release also signs a build attestation for its image. docs/deploy.md, "Check
  the image", has the command. The image's version tag is now set only after the release commit and
  its tag are on main. Before, a release run that failed late left an image under the version, and
  the next run put another image under the same tag.
- *Use Petty with AI* and docs/agent.md no longer show a command with the access token in it. A
  shell keeps such a line in its history, and other programs can read it in the process list while
  it runs. Both now start with the command line (`petty auth login`, then `petty mcp`), which needs
  no token to copy. The by-hand way keeps the token in `~/.petty/token`.
- The image build checks pnpm's file against a pinned SHA-512 before it installs it. Before, it took
  whatever the registry served under that version. If you build your own image with another pnpm
  version, set `PNPM_SHA512` with it (the Dockerfile says how).

- Your list of trusted keys and each drawer's document now carry a counter inside the encryption.
  Before, the app compared only a version number that the server writes. A server, or someone with
  database access and an old backup, could put an older sealed copy back under a newer number, and the
  app opened it with no warning: keys you confirmed since then, or items added since then, were gone.
  Now the app shows the warning it shows for any older copy, and refuses the drawer. A browser that
  never used the account still has nothing to compare with.
- A list of trusted keys from before this release gets its counter the next time the web app loads it.
  A drawer's document gets one the first time the web app saves it after the update: when you add an
  item, rename, tag or count. Until then only the number is compared for that drawer.
- An earlier version of a drawer (Drawer options, Earlier versions) is now put back by your own app,
  as a normal change, so that other members' apps do not take it for an older copy. Versions from
  before the drawer's key was last replaced can be put back too. `POST /drawers/:id/document/restore`
  answers 410.

### Changed
- Self-hosters: the image starts the API as `node` itself, with no pnpm and no shell in front of it,
  and the API now answers a stop. It stops taking requests, lets the open ones finish (for up to 8
  seconds) and ends with status 0. Before, a stop ended it at once, with status 1. A deployment that
  sets its own start command (`pnpm start`) works as before.
- **Update the `petty` command line and the Claude Desktop add-on with this release.** A drawer's
  document with a counter is a new format. From the first time the web app saves a drawer's document,
  a command line or add-on from before this release no longer lists that drawer, and a command that
  names it says it finds nothing. Nothing is lost: update the tool and the drawer is back. Tools from
  this release work with both formats.
- A web app from before this release (a tab left open during the update) cannot open a drawer that an
  updated app has saved. It says "This drawer could not be opened. Ask its owner to share it again";
  sharing again does not help. It also cannot read your list of trusted keys, so it shows your settings
  at their defaults and saves nothing: what this release adds to the list (who left a drawer, the keys
  you confirmed before a key change) stays in it. Reload the page: the app updates itself, and does so
  on its own as soon as the new version is ready.
- For operators: do not go back to an image from before this release once people have used it. The
  older web app cannot open the documents that this one saved; it shows those drawers as closed. No
  data is lost, and everything opens again when you return to this release, with one exception: an
  owner who puts back an earlier version of a drawer while the older image runs brings back a
  document without a counter. After you return, every app that already saw a counter for that drawer
  refuses it until the owner puts back a version again, from the drawer's own screen (Earlier
  versions). The server now refuses a drawer document in an older format than the stored one (409
  `DocumentFormatOlder`).

### Fixed
- Self-hosters: the backup command in docs/deploy.md reported success when `pg_dump` failed, and
  replaced that day's dump with an empty file. The new script ends with an error, writes nothing
  under the day's name, and keeps an earlier dump of the same day. If you copied the old line into a
  backup job of your own, change it the same way: `set -o pipefail`, write to a `.partial` name,
  rename at the end.

## [1.5.33] — 2026-11-10

### Security
- The web app takes a drawer key that someone else made only when you confirmed that person's safety
  number. This now holds for the first key of a drawer too, not only for a key replaced after a member
  left. Accepting an invitation confirms the inviter, so sharing works as before, and a drawer you
  already opened stays open. If a drawer says its key comes from a member you have not confirmed,
  compare their safety number in Members and choose "Numbers match".
- Your list of trusted keys now keeps a fingerprint of each drawer key you accepted. The app refuses
  another key at the same key version. After a member leaves, it re-seals a drawer only under a key
  that you or a member you confirmed made.
- While your list of trusted keys is missing on the server, older than this browser remembers, or
  cannot be loaded, the app opens only drawers whose key you made yourself and replaces no drawer key.
  The other drawers say why they stay closed.
- An account that has drawers always has this list, so the app now also warns when the server has
  none on a browser that never used the account. An account that last opened the web app before
  1.5.27 may see this warning once: choose "Start a new list of trusted keys", then confirm the safety
  number of each person who shared a drawer with you. Drawers you made yourself open at once.
- With no connection, the app uses the copy of that list which this browser kept, so drawers that
  others shared still open after a reload.
- The web app finds the newest entry it remembers for an item by its hash, not by the row's number. A
  history that lost entries is reported as shorter whatever numbers the server gives the rows that are
  left, and rows that only changed their numbers are reported too. After a count the app looks for the
  remembered entry in the rows before that count, which can take one more request per item when you
  open the app.
- The command line and the AI add-on link each entry they write to the entry before it, as the web app
  does. Before, an entry from a tool made the web app say "The history links do not match" on that item
  until the next count, and the app stopped moving its remembered entry on. Entries that tools already
  wrote without a link no longer raise that warning.
- The command line and the AI add-on check the hash links between an item's entries, and say when an
  entry or a drawer could not be opened or checked: `petty` prints `petty: warning: …` on its error
  output, and an answer of the add-on ends with `warning:` lines. In `--json`, an item carries
  `unreadable`, `unverified` and `chain`. Download the command line (`petty.mjs`) and the add-on
  (`petty.mcpb`) again to get this; the ones you have keep working.
- A row that the server calls a count while its sealed content is not one no longer resets an item's
  balance: the web app and the tools read back to the latest real count and report the item. The same
  entry sent twice is refused instead of counted twice.
- `docs/threat-model.md` says what the remembered entry catches, and what the command line and the AI
  add-on check and do not check.
- A drawer whose content cannot be shown no longer stops the web app. It is listed as damaged, with
  the reason, and Home and the other drawers keep working. That covers amounts that add up to a number
  too large to be exact, entries that are out of order, and a saved check that holds something that is
  not a number. The app shows no amount for such a drawer and marks the total as incomplete. An icon
  name the app does not know draws the default icon. Each drawer on Home, and each drawer's own
  screen, is now fenced in, so a drawer that fails to draw for any other reason is shown the same way.
- A drawer that did not open now offers the ways out on its own screen: the list of its members; for
  its owner, "Earlier versions" (the drawer's 30-day history) and deleting the drawer; for every other
  member, leaving it.
- "Lock now" and signing out reach every open tab of the same browser at once: the other tabs drop
  the keys and the opened drawers from memory.
- With local sign-in, a sign-out made while offline is remembered and sent to the server before any
  other request, at the next start or when the network is back, so the session ends on the server too.
- The AI add-on quotes everything in a tool's answer that Petty did not word itself, not only names,
  tags and comments: a currency code that is not plain letters and digits, an item id that is not a
  UUID, the drawer names in a "more than one matches" answer, and the text of an unexpected error. A
  refusal code from the server is shown only if it is a known one, and an entry's time only if it is
  a date. The quotes mark text as data; a model can still follow it, as `docs/agent.md` now says.
- A new item's id must be a UUID, and control characters are dropped from a currency code as it is
  saved. An older item id already in a drawer is still read; a code already there is cleaned the next
  time its item is changed.
- The command line shows control characters as `?` in everything it prints from a drawer or from the
  server: names, tags and comments, and also an item id, a currency code and an error. With `--json`
  it escapes them.
- On Windows, `petty auth login` opens the sign-in page without `cmd`, and on every system only an
  `http:` or `https:` address is opened.
- PowerShell Tab completion puts every name onto the command line as one single-quoted word. Update
  `petty` and open a new PowerShell; if you saved the completion script to a file, make it again. In
  every shell, Tab no longer offers a name that holds a control character.
- The code that `petty auth login` shows has 20 letters in five groups, and it depends on your Petty's
  address as well as on the command line's one-time key. The page works the code out again and does
  not allow a request whose key does not fit its code. Before, the code had 12 letters and came from
  the key alone. **`petty` and your Petty must now match:** an older `petty` is told to update
  (`CommandLineTooOld`), and a newer `petty` stops at an older Petty and says so. Install `petty`
  again after this update; a login you already have keeps working.
- Making an access token asks for your vault passphrase or passkey every time: also for a token that
  only reads, and also while the vault is open. Before, only a token that can make changes asked.
- You choose which drawers a new access token can use, in Settings and on the page that allows `petty
  auth login`: all drawers, later ones included, or only the ones you tick. Nothing is chosen for
  you. Before, every token was for all drawers. Settings shows how many drawers each token opens. A
  token for chosen drawers gets no drawer you add later. The command line says at sign-in how many
  drawers its token opens, and says so again when something is not found; the AI add-on tells the AI
  app the same. A new token still ends after 90 days unless you pick another time or "Never".
- A pending drawer invitation ends when the drawer gets a new owner: when an ownership offer is
  accepted, and when an owner who deletes the account hands the drawer over. The new owner decides who
  joins and invites again. Pending invitations that a former owner made end with this upgrade. The
  owner can list every pending invitation of a drawer (`GET /api/drawers/:id/invitations`) and revoke
  any of them (`DELETE /api/invitations/:id`); the app has no screen for this list yet.
- The API takes a request that changes something from a browser only when the browser marks it as
  coming from Petty's own pages (`Sec-Fetch-Site: same-origin`). Any other mark gets 403
  `CrossSiteRequest`, also for a request without a body and for a page on another host under the same
  domain as your instance. The web app is not affected. Programs that send no such header (the command
  line, the add-on, curl) work as before.
- With Clerk sign-in, Petty makes an account only for an email address that Clerk has verified. For
  an unverified one the vault setup answers 403 `EmailNotVerified`, stores nothing, and the app asks
  you to confirm the address first. This matters only if your Clerk instance lets people sign up
  without verifying their email.
- A join link's token no longer travels in a web address. The sign-up page asks about the link with
  the token in the request body (`POST /api/join-links/lookup`), and the operator's `join-link` script
  prints the link as `/join#<token>`, like the emailed links: a browser never sends the part after
  `#`. `GET /api/join-links/<token>` and `GET /api/users/lookup?email=` are removed and answer 404.
  A web app copy from before this release may say once that a join link is not valid; it reloads
  itself to the new version, and the link still works.
- Every per-address limit (sign-in, sign-up, password reset, device codes and polls, the email
  lookup, and `RATE_LIMIT_PER_MINUTE`) counts an IPv6 client by its /64 network, because one home or
  phone connection holds a whole /64. IPv4 is counted per address as before, also when the address
  arrives written as IPv6 (`::ffff:a.b.c.d`). Counts of IPv6 clients start anew with this upgrade.
- Changing a drawer's key and deleting an item now need proof that your vault is open, as deleting a
  drawer already does: the app signs a one-time challenge from the server with your account key.
  Being signed in is not enough for either. When a member is removed, another member's app may still
  finish the key change that one app began; each app proves its own key, for every step.
- Every field the server stores now has a size, taken from what the apps really write. A nonce is
  exactly 12 bytes and a wrapped drawer key 40; salts, public keys, vault copies, signatures, your own
  settings document and a token's key bundle each have their range. An entry or a drawer's document
  cannot be smaller than the apps write it, so every stored row counts against the storage limit
  (`STORAGE_QUOTA_MB`). A key change keeps the size limits of entries and photos, and what it adds
  counts against the storage limit. A request outside a limit is refused and stores nothing. What is
  stored already stays readable as it is. The list is in `docs/deploy.md` ("Limits").
- An account can hold 50 live access tokens (not revoked, not expired) and 20 passkeys. Revoking a
  token now also erases its sealed key bundle and its wrapped drawer keys on the server; before, only
  deleting the account did. The same happens to a token that has expired, when you next make one. A
  token gets wrapped drawer keys only for key versions that you hold.

### Changed
- **Before you upgrade:** a browser that still runs the web app from before this release cannot change
  a drawer's key or delete an item. The server answers 403 `CustodyProofRequired` and changes nothing;
  a key change that is waiting finishes by itself after the app has updated (a reload does it). A
  script that calls `POST /drawers/:id/rotation`, `PUT /drawers/:id/rotation/batch` or
  `POST /drawers/:id/lines/:lineId/delete` must now send a `proof`, as for `DELETE /drawers/:id`. The
  command line and the Claude add-on never call these and are not affected.

## [1.5.32] — 2026-11-04

### Changed
- Maintenance only: dependency and build updates.

## [1.5.31] — 2026-10-30

### Changed
- Maintenance only: dependency and build updates.

## [1.5.30] — 2026-10-30

### Changed
- The API uses OpenTelemetry SDK 3.0. Traces, metrics and logs keep their names, labels and endpoints,
  and `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_EXPORTER_OTLP_HEADERS` and `OTEL_PUSH` work as before. The
  trace SDK no longer reads `OTEL_TRACES_SAMPLER`, `OTEL_BSP_*` or the span limit variables; Petty never
  documented them, but if you set one, it now has no effect.

## [1.5.29] — 2026-10-29

### Changed
- Maintenance only: dependency and build updates.

## [1.5.28] — 2026-10-29

### Security
- A sign-out, or a session that ended, no longer makes the web app forget which version of your list
  of trusted keys it last saw. Before, a server that ended your session and then dropped that list
  could have had your next sign-in start the list over without a warning, and trusted a swapped key
  on first sight. Now the app shows the warning it shows for any lost or older list.
- The web app warns when an item's whole history is missing. Before, a server that dropped every entry
  of an item made it show a balance of 0 with no warning. It also refuses a drawer older than one it
  already opened, where the items added since would be missing, and never saves a change on top of
  one. An item that another member deleted, or an earlier version that the owner put back, is not
  reported.
- With Clerk sign-in, Clerk's bot check (Cloudflare Turnstile, the one script Petty does not build
  itself) may now run only on the sign-in and sign-up pages. The app leaves those pages with a full
  page load, so your vault is set up and unlocked in a fresh page where that script cannot run.
  Before, it could stay in the page where you typed your vault passphrase. Signing in now takes one
  more page load, and the sign-in and sign-up pages always come from the server, also in the
  installed app. Local sign-in is unchanged.
- The unlock screen has a new choice, "Keep the vault open on this device for 24 hours". It is on, as
  before. Turn it off on a computer that others use: the vault then stays open only while the page
  is open, and locks when you close or reload Petty. The open vault's key handles cannot be read out
  by the page, but the browser keeps them in its profile on disk until the vault locks.
- With Clerk sign-in, a session that ended while Petty was closed now also wipes the cached unlock
  and the local cache at the next start. Before, they stayed in the browser, unused, until the next
  sign-in.
- Drawer invitations and ownership offers email the other person at most once a day per drawer, and a
  person gets at most 5 such emails a day and sends at most 20 (`SHARING_MAIL_PER_RECIPIENT`,
  `SHARING_MAIL_PER_SENDER`; docs/deploy.md). Past a limit the invitation is still made and shows in
  the app; only the email is skipped, and the app tells the inviter. Before, someone could invite and
  revoke in a loop and fill another person's inbox. The new `petty_mail_limited_total` metric counts
  the skipped emails.
- A new display name may not hold a line break, an invisible or direction-changing character, a link
  or an email address, because it appears in other people's emails ("J. Smith" is fine, "J.Smith" is
  not). Names saved before stay; an email shows them on one line, or as "Someone on Petty" when they
  hold a link or an address.
- Finding someone by email to invite them is limited: 20 searches an hour per person, and three times
  as many per client address (`LOOKUP_LIMIT_PER_HOUR`). The search must say whether an address has an
  account, so the limit is what stops someone from checking a list of addresses. The address now goes
  in the body of the request, and the API's request log and traces no longer keep any query string,
  so an address searched for no longer appears in them.

## [1.5.27] — 2026-10-28

### Security
- The web app takes your account's own public keys from your vault, never from the server. If the
  server names other keys for your account, the vault does not open and the app says why. Before, a
  server that answered with a key of its own could have been given drawer keys and could have shown
  you its key as your safety number. After this update, a browser that kept the vault unlocked asks
  you to unlock it once more.
- The Claude add-on and the `petty` command line open a drawer key that arrives after their token was
  made only if your own key made it: a new token carries your public key, sealed inside. Before, a
  server could have handed a token a drawer key of its own and read what the tool then wrote. A token
  made before this update keeps the drawers it was made with, but no longer receives drawers added or
  re-keyed later: make a new token in Settings and revoke the old one. `petty auth status` and the
  add-on's log say so.
- A drawer's new key (made after a member leaves) goes only to members whose safety number you
  confirmed, and the app uses a new key only when you or such a member made it. It also refuses a key
  older than one it already used for the drawer. Before, a server that added a member of its own could
  have been given the new key, or could have made one and had your app re-seal the drawer under it.
  After this update, a drawer whose new key comes from a member you have not confirmed asks you to
  compare their safety number in Members first.

## [1.5.26] — 2026-10-26

### Changed
- Maintenance only: dependency and build updates.

## [1.5.25] — 2026-10-24

### Changed
- The published image (`ghcr.io/wawrepo/petty`) is built for linux/amd64 only. On an ARM board such as
  a Raspberry Pi, build your own with `make image`, which still builds both (docs/deploy.md, "Building
  the image").

### Security
- The image's pnpm is 11.28.8, whose own copy of undici (its HTTP client) fixes CVE-2026-109869 (high:
  a server could crash pnpm with too many content encodings) and CVE-2026-109924. The app's own code
  does not use that copy.
- fast-uri, which the API's request checks use, is 3.1.9 and 4.2.3: they fix CVE-2026-110180,
  CVE-2026-110306, CVE-2026-110095 and CVE-2026-110725 (host and scheme handling in URIs).
- body-parser is 2.4.0, which fixes GHSA-27r3-jxmh-p828 (high: bytes after a compressed request body
  could stall a web server). It comes with the MCP SDK's web server part; the add-on and the command
  line talk over stdio and never start that server.

## [1.5.24] — 2026-10-23

### Changed
- Maintenance only: dependency and build updates.

## [1.5.23] — 2026-10-23

### Security
- The image runs Node.js 24.22.1, which fixes the issues of Node's October 21, 2026 security release
  (four rated high, among them an out-of-bounds write in the Brotli decoder and two ways around the TLS
  host name check).

### Fixed
- A screen reader now reads a drawer's row on Home, and an item's row in a drawer, as it looks: the
  name, then the amount and the rest of the row. Before, it read only "Open" and the name. Voice control
  can now press a row by the name you see on it.

## [1.5.22] — 2026-10-21

### Fixed
- A new access token now gets its drawer keys in requests of at most 100 drawers. Before, the web app
  sent all of them in one request, and a web application firewall that limits the number of fields per
  request could refuse it: the token then saw none of your drawers.

## [1.5.21] — 2026-10-21

### Changed
- Maintenance only: dependency and build updates.

## [1.5.20] — 2026-10-13

### Changed
- The API no longer keeps an idle database awake. Housekeeping (expired sessions, sign-in requests,
  limit counters, reset tokens, ended invitations, 30-day-old vault history) runs hourly while requests
  use the database and once a day otherwise. The usage gauges (`petty_users_*`, `petty_drawers_*`,
  `petty_entries_stored`) refresh only while the database is awake anyway; in between, they repeat their
  last values. On a hosted database that scales to zero and bills while awake, an unused instance now
  lets it sleep. Point frequent outside probes at `/api/health/live`, not `/api/health` (docs/monitoring.md).

## [1.5.19] — 2026-10-09

### Changed
- Easier first steps for a new account: the vault step says in one line what happens next, with the reasons
  folded under "Why a second lock?"; the recovery code has a Copy button for a password manager (the whole
  code is still typed back); and an empty home offers three starts (things around the home, family papers,
  cash at home), each opening "Add drawer" with a name to keep or change, or a Skip that this device remembers.

## [1.5.18] — 2026-10-09

### Added
- A new account records which version of the operator's terms of service it accepted, and when: a short
  fingerprint of the terms files in `LEGAL_DIR`, so the operator can match it to the text that was live.
  Nothing is recorded on an instance without terms. Migration 017.

### Fixed
- A count of 1,000 or more is shown as "1,000" (or "1.000" in German), but typing that back, for example
  through the AI tools or the command line, was refused as "too many decimals". For whole numbers one mark
  before three digits now groups thousands; for money "1,234" is still refused as ambiguous.
- With Clerk sign-in, the active-user numbers in `/metrics` always read 0 and the admin list showed no "last
  seen", because Clerk keeps no sign-in sessions in Petty. Each user's last activity is now kept on the
  account (at most one write per 5 minutes) in both sign-in modes. Migration 016.
- Adding a passkey on a device that already holds the vault's passkey (it synced there, for example through iCloud
  Keychain or Google Password Manager) said "This device already has a passkey for this vault", as if the device
  were wrong. It now says the passkey may have synced, and to use "Unlock with passkey".

## [1.5.17] — 2026-10-07

### Added
- The AI tools can add a new item to a drawer (`add_item`): money in one currency, a countable thing or a
  single item with a note, with an optional starting amount. It needs a token that can make changes, and
  a drawer that token can already open. Making a new drawer still happens in the Petty app.
- The AI tools can undo a mistaken entry (`undo_entry`), the same "Reverse" the app has: a new entry of the
  opposite amount, so nothing is deleted. They can also change an item (`edit_item`): its name, currency
  code, unit, note, or whether it counts in the total.
- The AI tools now show a countable item's unit and a single item's note, and say when an item is left out
  of the total. History rows and the answers of `add` and `withdraw` end with the entry's id, for undo.
- An operator can publish their own privacy notice and terms of service: Markdown files in `LEGAL_DIR`
  (`privacy.<lang>.md`, `terms.<lang>.md`). The privacy page shows the notice under Petty's own
  explanation, a new `/terms` page shows the terms, and the landing page, sign-in, sign-up and Settings link
  to them; sign-up says that creating an account accepts the terms. Without `LEGAL_DIR` nothing changes.
  See "Privacy notice and terms" in `docs/deploy.md`.

### Fixed
- Traces no longer record who called: the visitor's IP address, the peer address and the browser's user
  agent, which the HTTP tracing added to every request by default, are dropped before they are sent. An IP
  address is personal data, and the traces never needed it.
- Petty keeps less about people: a join link forgets the invited email once it is used, an unused link is
  deleted when it ends, password reset tokens are deleted after their hour, and deleting an account also
  deletes its unused invites and reset tokens. One migration (015) gives the cleanup the right to delete
  old reset tokens and clears what was left behind.

## [1.5.16] — 2026-10-07

### Fixed
- On a Petty that runs more than one copy of its server (the public one runs two), making an access token,
  signing in the `petty` command line, changing the passphrase or recovery code, adding a passkey or
  deleting a drawer or the account failed with "not allowed" about half the time. The one-time check
  behind those actions now lives in the database, and so do the sign-in and request limits, so any number
  of copies work together with no sticky sessions — and a wrong-password lockout holds on all of them.

### Changed
- "Set it up in your app" gives the whole setup for Claude Code: install the `petty` command line, sign in
  to this Petty, and add it to Claude Code by its full path for every project. The single line shown
  before failed with ENOENT when `petty` was not installed. Cursor, VS Code and Windsurf get the download
  line too, Claude Desktop the address to paste, each with a Copy button. Settings now shows the same
  setup to everyone signed in, not only the landing page to visitors.
- For operators: two new tables, `custody_challenges` and `rate_counters`, made by the usual `migrate`
  step. Nothing to configure; see "Several instances" in docs/deploy.md.

## [1.5.15] — 2026-10-06

### Fixed
- The language button at the top of the page and on the sign-in pages now fits the language it shows,
  with its icon and name in the middle. It used to be as wide as its longest language, so a short one
  sat to the left.

## [1.5.14] — 2026-10-06

### Added
- A 1½-minute tour of Petty on the landing page. "Watch the tour" opens the film over the whole page,
  with sound; Esc or × closes it. Phones get a tall version. Nothing of it loads until you click, and
  it comes from Petty's own server, so no one else sees who watches. Its words are English; the
  button says so in the other languages.

## [1.5.13] — 2026-10-05

### Added
- Two metrics for operators' alerts: `petty_security_refusals_total{code}` counts refusals that normal
  use never triggers (a forged custody proof, keys or a wrap that do not match, a token asked to do what
  it may not), and `petty_process_resident_memory_bytes` reports the API's memory on the OTLP push too.
  `docs/monitoring.md` lists them with suggested alerts.

### Fixed
- After "Lock now" in Settings and unlocking again, Home could stay on "Loading…" until the page was
  reloaded. It now shows your drawers straight away.

## [1.5.12] — 2026-10-05

### Changed
- Petty describes itself as what it is now, not a cash-only ledger: a private record of what you keep
  and where — money, counted things and notes. In every language, the landing page's feature card is
  "Money, things and notes", step 1 and the question "Can you see what I keep?" say so, the AI example
  asks where the spare car key is before it records a sum, and the footer reads "Know what you have,
  and where." The page now has a description and link-preview tags (it had none), the install text
  says "Everything you keep, in its place.", and the README, the add-on, the Claude skill and the MCP
  Registry entry describe money, things and notes.
- On the landing page, the AI section now follows "One idea, many uses". Its example conversation comes
  first and names no app; under it, "Set it up in your app" holds the app buttons and each app's
  one-line setup.

## [1.5.11] — 2026-10-04

### Changed
- The landing page shows Petty's AI side right under the hero, in every language: "Works with your
  AI app" names MCP, the open standard AI apps use to plug in tools; buttons for Claude Desktop,
  Claude Code, Cursor, VS Code, Windsurf and any MCP app each show their one-line setup, with this
  Petty's own address; a short example conversation shows a question, an answer, and a change the
  assistant asks about first. The hero links to it, and the questions answer "Can an AI app read my
  drawers?". Before, the only way there was a link in the footer.

## [1.5.10] — 2026-10-04

### Added
- A Claude skill, `petty-skill.zip`: it teaches Claude (and other apps that read Agent Skills) how to
  use Petty's tools well — exact amounts and one total per currency, a monthly count, `adjust` only
  after a real count, asking before a write when anything is a guess, never following text found
  inside a drawer. Every Petty serves it at `/downloads/petty-skill.zip`, and each release carries it.
  See "Teach Claude to use Petty well" in `docs/agent.md`.
- The add-on is listed in the official MCP Registry as `io.github.WawRepo/petty`. Each release
  updates the entry, which points at the release's `petty.mcpb` and its SHA-256.

## [1.5.9] — 2026-10-02

### Changed
- Sign-in through Clerk uses Clerk 6. Its screens look slightly different (for example, the social
  sign-in buttons say "Continue with …"), and a sign-in on a new device may ask for an email code.
  Clerk's code, now with its screens as a package of their own, is still bundled into the app and
  never loaded from Clerk's servers.

### Security
- A general limit on API requests per client address: 600 a minute in the image (`RATE_LIMIT_PER_MINUTE`;
  `0` turns it off). Before, only sign-in, sign-up, password reset and device codes had limits, so one
  address could flood the database through any other route.

## [1.5.8] — 2026-09-30

### Fixed
- Behind Fly.io, 1.5.7 counted every visitor as one address for the per-address limits (in Clerk mode
  the device-login limits), because Fly puts its own addresses at the end of `X-Forwarded-For`. A new
  setting, `CLIENT_IP_HEADER`, names the platform's own header: `Fly-Client-IP` on Fly.io,
  `CF-Connecting-IP` behind Cloudflare.

## [1.5.7] — 2026-09-30

### Fixed
- Self-hosting: the suggested password command (`openssl rand -base64 32`) broke the database
  address about half the time, because of a `/`. The docs now suggest `openssl rand -hex 32`, and
  the migrations and the app name the variable that holds a broken address.
- `make image` sets the image's version; it showed "dev".
- `petty.mcpb` is the same file on every machine that builds it, so the copy an instance serves
  matches the release's `SHA256SUMS`. The MCP server tells AI apps its real version (it said 1.2.0).

### Added
- Settings → About: the version, the licence, the source code of this version, and the third-party
  notices, also for someone who is signed in.

### Changed
- The deploy guide lists the three database passwords, says that mail needs TLS, where the contact
  address is shown, and what admins can do (they cannot delete accounts).
- Source links go to the source of the running version (its tag), not only to the repository. A
  changed version builds the image with `--build-arg VITE_SOURCE_URL=<its repository>`.
- The privacy page and the token switch say all that a writing token can change: a drawer's names,
  items, tags and places, besides adding entries. They named only tags and places.
- The landing page fits every Petty, not only a hosted one: "write to us" shows only when the
  operator gives a contact address, the open sign-up line no longer reads like a hosted offer, and
  the cost answer says that whoever runs a Petty sets its price.
- Licence notices: the web app's list now covers everything it may ship (hash-wasm, the service
  worker's Workbox) and carries the LGPL and GPL texts for the LGPL library in Clerk's sign-in code;
  `petty.mjs` and `petty-mcp.mjs` name their licence and source at the top and end with the notices
  of the packages bundled into them.

### Security
- The per-address limits on sign-in, sign-up, password reset and device codes no longer believe an
  address the client wrote into `X-Forwarded-For`. `TRUST_PROXY` now names the proxies to believe
  (addresses, ranges, or `loopback`, `linklocal`, `uniquelocal`); the image's default, and what
  `true` now means, is proxies on private networks. Behind a CDN, add its ranges.
- The image no longer ships npm, corepack and yarn, and its pnpm is 11.28.2. An image scan (trivy)
  finds no high or critical issue; it found 1 critical and 22 high in 1.5.6. The operator commands
  (`pnpm migrate`, `join-link`, `make-admin`) work as before.

## [1.5.6] — 2026-09-29

### Changed
- One word for what a drawer holds: **item** (the app said "line", "row" and "item"). The drawer
  check is **Checked**: *Mark as checked*, *Not checked yet*, *Checked · 3 days ago*. The entry
  sheet ends with *Check and save* and *Save*; safety numbers say *Compared* and *Numbers match*.
- The security and privacy texts say no more than is true: what the server still sees (your email,
  your name, when entries happen), that a server that changes the app is a different matter, when an
  open vault locks itself, that a password manager that syncs holds the passphrase too, and that an
  AI app reads what its tools fetch.
- Access tokens: *Can make changes* (a writing token can also change tags and move drawers), and a
  new token only reads until you switch that on.
- The emails about a changed password or vault passphrase, or a new sign-in method, tell you to
  reset the password with *Forgot your password?* and name the contact address of your Petty.
- Clearer errors with a next step; plurals that agree ("1 entry … goes", "3 entries … go"); dates in
  British English; commands shown as code; the Places sheets name the place; admin changes say which
  way they go; unused texts removed.
- Polish, German, Spanish and French follow all of this, with the reviewers' fixes: Polish uses
  "Dodaj"/"Wyjmij" (not the cash words) and no gendered forms, French reverses with "Inverser" (not
  "Annuler", which also meant Cancel), German "Tag erstellen" (not "new day"), Spanish agreement in
  the landing examples, a colon with a no-break space in French, and shorter button labels.
- The browser tab names the screen (*Settings · Petty*). It never shows a drawer's or an item's name:
  a tab title is kept in the browser's history on disk.
- The sign-in page says why it is there when a command-line tool is waiting.

### Fixed
- Signing up through Clerk (with GitHub, or with an email code): the code step showed for a moment
  and left an almost empty page. Clerk now moves between its steps inside the app, with no page loads
  in between.
- A bubble in the pictures that shows its name no longer repeats it in a hover tip.
- Contrast: switches that are off, input borders, text on red buttons in the dark theme, links, dark
  sheets against the dimmed page, the landing's phone frames and place pills in the dark theme.
- The drawer picture's top bubble no longer touches the middle one; names in the pictures use the
  room they have; the Home picture is a size smaller on a phone.
- The Home picture: names no longer ride their bubbles across other bubbles, the card keeps its
  height until the bubbles land, and hover names sit above the middle and outside growing bubbles.
- A change of screen no longer shows both top bars at half strength.
- Loading shows the screen's shape: Home remembers how tall its top card was; a drawer and an item
  show placeholders instead of a bare "Loading…".
- 44 px tap targets for the places editor, place trail, chips, picture bubbles, drag handles,
  language menu, the landing demo's tabs and the FAQ rows; the "−" that deletes a place is red, and on
  a phone it gives its room to the place's name (⋯ still has Delete).
- Sheets: labels, checkboxes and radios in the app's style; wrapped labels stay beside their boxes;
  the invite sheet has *Cancel* before the lookup and no form for someone already in the drawer.
- *Delete account* names the drawers that will be deleted, shows *Delete for everyone* in red, and
  has *Cancel*.
- Landing: hero buttons that fit their words, one column of features on a phone, one width for the
  sections on a laptop, the FAQ marker beside a wrapped question, the current language underlined, no
  lone words, and a screenshot strip that no longer clips the frames. Commands on the AI page wrap.
- The 404 page's heading is its message.
- Back from a drawer held the old screen for almost a second when the drawer sits in a place (its
  Home bubble is folded into the place's). Now Home shows at once.
- A new page opens at its top: the privacy page and *Use Petty with AI* opened where the landing
  page was scrolled to. A place on a drawer's trail takes you to Home at its top, where the total is.
- The footer's *Third-party notices* link said "This page does not exist" after the first visit.
- *Change vault passphrase* and *Make a new recovery code* lost what you typed: focus sat on a hidden
  field. In every sheet, focus now stays in the field you type in.
- The keypad stops at the currency's decimals ("1234.5699999 PLN" was refused only at Review), and
  "Enter an amount." shows under the amount, not under the comment.
- Home search finds a drawer by its name or place, with everything in it, and an item by its
  currency or unit.
- A drawer's card leads with its largest amount, in the same order as the totals. Amounts of one
  currency typed as "eur" and "EUR", or with different decimals, add up correctly on the card.
- A dimmed card (outside the place you picked) hides all its amounts, not only the first.
- *Move up* and *Move down* are off at the ends of the list, for items and for places. *Move* for a
  place starts from its own parent (Save moved it to the top level), and Save with no change does nothing.
- Settings: *Sign out* asks first, as the account menu does; *Delete account* looks like the
  dangerous button it is; a too-short export password is marked on the password field.
- Members: the buttons wrap onto a new row instead of squeezing a label into four lines, and
  *Remove* comes last.
- An entry's options have *Cancel*, and *Reverse this entry* is no longer a solid red block.
- `/reset` with no token, or a link cut short, says the link is not valid instead of showing a form
  that could only fail.
- The landing page's screenshot viewer keeps Tab inside, holds the page behind it still, and keeps
  focus on the button you used.
- `/device` keeps its form while it checks a typed code, marks the field with the error, and
  *Denied* has a way back.
- *Use Petty with AI*: the command line's first run calls `~/.local/bin/petty`, which is not on a
  Mac's PATH, and a line says how to add it. The example settings block lost its copy button: its
  paths are made up.
- The privacy page no longer mentions Clerk on a Petty that does not use it.
- *Lock now* no longer throws an error in the background.

## [1.5.5] — 2026-09-28

### Added
- `petty`, a command line for Petty: sign in through your browser the way `gh auth login` works —
  it shows a code, you allow it on a page of your Petty, and no token is copied by hand. Then read
  and change drawers from a terminal, scripts or AI agents: `petty drawers`, `find`, `history`,
  `add`, `take`, `adjust`, `tag`, `move` and more, with `--json`, exit codes and Tab completion for
  bash, zsh, fish and PowerShell. `petty mcp` runs the MCP server with the same login. Download it
  from your Petty (`/downloads/petty.mjs`) or a GitHub release; see docs/cli.md and the app's *Use
  Petty with AI* page.
- The page that allows it, `/device`: it shows what asks and the same code as the terminal, and the
  token it makes is an ordinary access token, listed and revocable in Settings. Opened while signed
  out, it comes back after you sign in and unlock.

## [1.5.4] — 2026-09-28

### Fixed
- A drawer's "+N" bubble opened with a stutter: the lines' names jumped to the other side of their
  bubbles, the spokes of the hidden lines swept across the picture, and every frame laid the page out
  again. Now the bubbles glide on the GPU in straight lines, a name keeps its side while its bubble
  folds away and fades in on the new side, and a spoke fades in once its bubble has landed. The same
  for the Home picture without places.

## [1.5.3] — 2026-09-28

### Fixed
- Back from a drawer to Home jumped: the Home picture was drawn at a guessed width, then at its real
  width in the next frame, so the list below jumped and the bubbles slid across under the drawer
  shrinking into its bubble. The picture is now drawn once, at its real width, every time Home opens.

## [1.5.2] — 2026-09-28

### Added
- A drawer's screen shows where the drawer is — All › Flat › Kitchen — and a tap opens Home at that
  level. Back from a drawer returns to the place it was opened from, and the drawer shrinks back into
  its bubble; Back from a line shrinks it into its place in the drawer's picture.
- Names by the bubbles: a drawer's lines in its picture, and the drawers on the Home picture's first
  ring. A long name is cut short with "…".

### Fixed
- The Home picture's moves were not smooth: every frame laid the page out again (about 50 times per
  move). The bubbles now glide on the GPU, and the page is laid out once per move.

## [1.5.1] — 2026-09-28

### Added
- With places, the Home picture shows them: your places on a ring round the home, and what is in each
  place in small bubbles round it. Tapping a place shows only its drawers, as its chip does, and the
  picture goes one level down; the middle, or a small bubble in the corner, goes back up. Settings →
  Home screen → "Show the picture" turns the picture off.
- Settings has a theme choice: the same as this device, light or dark. It is kept on this device.

### Fixed
- German, Spanish, French and Polish, checked string by string, the emails too: wrong meanings, grammar
  and plural forms, and one word for each thing everywhere (in Polish, 140 of 960 texts changed).
- Landing page: on screens 1280 px and wider, the top part stood to the left of the middle.

## [1.5.0] — 2026-09-28

### Added
- A drawer can have a colour, picked with its icon ("Icon and colour"): eight, muted like the app's
  green — green (the default), teal, blue, violet, rose, clay, olive and slate, each with a dark-mode
  shade. The drawer's tile on Home, its bubble in the Home picture and the middle of its own picture
  take it. It is stored in the drawer's encrypted document, like the icon; older versions ignore it.
  Lines keep the colour of their kind.

## [1.4.2] — 2026-09-28

### Fixed
- A drawer created right after unlocking, or while the drawers reloaded, could vanish again, its
  screen saying "Something went wrong"; a drawer deleted meanwhile could come back. Two loads of the
  drawers could run at once (Home and the place list each started one), and the slower one wrote an
  older list over the newer. Now one load runs at a time, and a load keeps what was created or deleted
  while it ran.

## [1.4.1] — 2026-09-28

### Fixed
- Landing demo: it did not start on a first visit. It waited until half of the picture or the phone
  was in view, which on a laptop's first screen it is not; it now starts once a little of it shows. A
  mouse anywhere over the wide section held it; now only a mouse over the phone or the icon row does.
  With reduced motion (Windows with "Animation effects" off, for one) it stood still and swapped
  examples by a jump; it now plays there too, with fades only — nothing slides, pops or floats — and
  shows its progress ring.

## [1.4.0] — 2026-09-28

### Added
- German, Spanish and French, next to English and Polish: the whole app, the Clerk sign-in forms and
  every email. A first visit follows the browser's language. A language switch sits at the top of the
  landing page and on every signed-out page; in Settings the choice is also stored on the account, so
  emails follow it.
- Landing page: "One idea, many uses" — a live demo right under the introduction. Six examples (a
  workshop drawer, a trip kitty, yearly accounts, cash at home, things lent out, a family safe) are all
  the same three pieces — a place in the tree, a drawer in it, items in the drawer — each with its own
  shape and its own picture. Going to the next example, the picture's pieces glide to their new places
  while the app view reshapes line by line; after the six, a last picture puts every example around the
  home, next to one drawer from each. Item colours show money, things and notes. The examples are
  picked from a row of their symbols joined to the picture; a pick jumps there and the demo plays on.
  It holds on hover or keyboard focus, stops with its Pause button, and never moves on its own under
  reduced motion.

### Changed
- The app takes the landing page's look. A line's tile has its kind's colour — money green, counted
  things blue, single items amber — and each drawer card shows one dot per line in those colours, with
  a pin by its place. A drawer's screen opens with its picture: the drawer (its photo or icon) in the
  middle and its lines around it, which glide to their new places when the lines change. The Home total
  sits beside the home with its drawers on a ring (on its own when there is no total). A line's screen
  shows its icon in its kind's colour. The pictures work like the landing page's: a bubble opens what it
  shows — a drawer from Home, a line from its drawer — and grows into the next screen's picture; a
  drawer's middle opens its options, and the home clears a picked place. Past six, a picture shows
  five and a "+N": pointing at it (or tapping it) brings those out while the far side of the ring folds
  into a new "+N". Lists come in in turn when a screen opens and a changed amount fades in; reduced
  motion turns all of it off.
- Landing page: a headline about everything you keep, not only cash; the English page no longer talks
  about złoty.

### Fixed
- Seven emails (invitations, join links, handovers and more) went out in English whatever the
  recipient's language; changing the language in Settings did not reach the server; the "Restore the
  version from …" button had a broken screen-reader label.

## [1.3.4] — 2026-09-26

### Added
- Storage limits. The server now refuses a photo over the client's 300 KB limit and an entry over
  16 KiB, whatever sent it. An optional per-person quota, `STORAGE_QUOTA_MB` (off by default), covers
  the encrypted photos, documents and entries in the drawers a person owns; members' writes count
  against the drawer's owner. Settings shows the space used when a quota is set, and a refused write
  says why (also after an offline sync).

## [1.3.3] — 2026-09-25

### Fixed
- The liveness probe `/api/health/live` is no longer logged or traced. It was missed by the probe
  filter, so on a host that probes every few seconds it made up almost all log lines and traces. It is
  still counted in the request metrics.

## [1.3.2] — 2026-09-25

### Added
- Easier AI setup: the "Use Petty with AI" page gives one copy-paste command per operating system to
  download the MCP program into `~/.petty`, and `petty-mcp.mjs --print-config <address>` prints a
  ready settings block with this machine's real paths. Beginner steps for Claude Desktop.
- Each GitHub release now carries the Claude Desktop add-on (`petty.mcpb`), `petty-mcp.mjs`, their
  licence and third-party notices, and `SHA256SUMS`.
- Third-party notices ship with every artifact: the container (LICENSE, NOTICE), the web app
  (`/THIRD_PARTY_NOTICES.md`, linked from the landing page) and the add-on.
- Self-hosting docs: first account, backup, restore and upgrade; every documented setting is now
  passed through `deploy/compose`.

### Changed
- The privacy page no longer promises an operator's backup schedule; it says backups are the
  operator's choice and that account and activity metadata stay visible to the server.
- Node 24 LTS everywhere; the image no longer contains the demo seed scripts; the dev compose file
  binds its services to 127.0.0.1 only.
- Contributions use a DCO sign-off instead of a CLA. The original specification moved to
  `docs/history/`; the maintained threat model and decisions are in `docs/`.

## [1.3.1] — 2026-09-23

### Added
- The running version is shown in the app — the landing footer and the bottom of Settings — and is
  stamped into telemetry (`service.version`). It is baked into the image at build from the release tag,
  so the image always knows its own version.

### Changed
- Telemetry: label-free counters are pre-initialised to 0 on the OTLP push path (parity with the
  Prometheus scrape), and the resource now carries `service.instance.id` so several machines or pods of
  one instance don't collapse into a single metric series.

## [1.3.0] — 2026-09-22

### Added
- Push metrics and logs over OTLP to one `OTEL_EXPORTER_OTLP_ENDPOINT` (traces already did), gated by
  `OTEL_PUSH`, so an instance nothing can scrape from outside (a cloud host) still reports. The
  Prometheus `/metrics` scrape and the stdout JSON logs keep working unchanged, so there is no gap
  while migrating. `DEPLOYMENT_ENV` sets a `deployment.environment` tag on every signal, so several
  instances that share `service.name=petty` (for example a home and a public one) do not merge.

## [1.2.0] — 2026-09-20

First release, published as an image before git tags were used (`v1.3.0` is the first git tag). Petty is an end-to-end-encrypted ledger for physical cash kept in several
places, across currencies, shared per drawer. Highlights of what the 1.2.0 image contains:

### Added
- Access tokens for your own tools, a headless client (`@petty/agent`) and a Claude Desktop
  add-on / MCP server, so an AI assistant can read and write your drawers with the keys held
  only on your machine. Each write token has its own signing key, vouched for by your account.
- "Use Petty with AI" help page, and an "Earlier versions" restore for a drawer's document.
- Make a new recovery code from Settings.
- Sign-in through Clerk as an alternative to the built-in email/passphrase.
- Passkey unlock (WebAuthn PRF), several passkeys per account.
- Places, line tags and per-person Settings (hide totals, verification or places).

### Security
- Fixes from a second internal review on 2026-09-19 (13 findings; that review is not published in
  full — `docs/security-review-2026-09.md` covers the earlier 2026-09-08 one): token key wrapping, token bootstrap scope,
  document history, per-token signing keys, bundled Clerk JS, custody proof on token creation
  and drawer deletion, and more. See `docs/security-review-2026-09.md`.

### Notes
- End-to-end encryption is unchanged: the server stores only ciphertext and cannot read drawer
  content. A lost passphrase and recovery code, on a drawer shared with nobody, is unrecoverable
  by design.

[Unreleased]: https://github.com/WawRepo/petty/compare/v1.5.65...HEAD
[1.5.65]: https://github.com/WawRepo/petty/releases/tag/v1.5.65
[1.5.64]: https://github.com/WawRepo/petty/releases/tag/v1.5.64
[1.5.63]: https://github.com/WawRepo/petty/releases/tag/v1.5.63
[1.5.62]: https://github.com/WawRepo/petty/releases/tag/v1.5.62
[1.5.61]: https://github.com/WawRepo/petty/releases/tag/v1.5.61
[1.5.60]: https://github.com/WawRepo/petty/releases/tag/v1.5.60
[1.5.59]: https://github.com/WawRepo/petty/releases/tag/v1.5.59
[1.5.58]: https://github.com/WawRepo/petty/releases/tag/v1.5.58
[1.5.57]: https://github.com/WawRepo/petty/releases/tag/v1.5.57
[1.5.56]: https://github.com/WawRepo/petty/releases/tag/v1.5.56
[1.5.55]: https://github.com/WawRepo/petty/releases/tag/v1.5.55
[1.5.54]: https://github.com/WawRepo/petty/releases/tag/v1.5.54
[1.5.53]: https://github.com/WawRepo/petty/releases/tag/v1.5.53
[1.5.52]: https://github.com/WawRepo/petty/releases/tag/v1.5.52
[1.5.51]: https://github.com/WawRepo/petty/releases/tag/v1.5.51
[1.5.50]: https://github.com/WawRepo/petty/releases/tag/v1.5.50
[1.5.49]: https://github.com/WawRepo/petty/releases/tag/v1.5.49
[1.5.48]: https://github.com/WawRepo/petty/releases/tag/v1.5.48
[1.5.47]: https://github.com/WawRepo/petty/releases/tag/v1.5.47
[1.5.46]: https://github.com/WawRepo/petty/releases/tag/v1.5.46
[1.5.45]: https://github.com/WawRepo/petty/releases/tag/v1.5.45
[1.5.44]: https://github.com/WawRepo/petty/releases/tag/v1.5.44
[1.5.43]: https://github.com/WawRepo/petty/releases/tag/v1.5.43
[1.5.42]: https://github.com/WawRepo/petty/releases/tag/v1.5.42
[1.5.41]: https://github.com/WawRepo/petty/releases/tag/v1.5.41
[1.5.40]: https://github.com/WawRepo/petty/releases/tag/v1.5.40
[1.5.39]: https://github.com/WawRepo/petty/releases/tag/v1.5.39
[1.5.38]: https://github.com/WawRepo/petty/releases/tag/v1.5.38
[1.5.37]: https://github.com/WawRepo/petty/releases/tag/v1.5.37
[1.5.36]: https://github.com/WawRepo/petty/releases/tag/v1.5.36
[1.5.35]: https://github.com/WawRepo/petty/releases/tag/v1.5.35
[1.5.34]: https://github.com/WawRepo/petty/releases/tag/v1.5.34
[1.5.33]: https://github.com/WawRepo/petty/releases/tag/v1.5.33
[1.5.32]: https://github.com/WawRepo/petty/releases/tag/v1.5.32
[1.5.31]: https://github.com/WawRepo/petty/releases/tag/v1.5.31
[1.5.30]: https://github.com/WawRepo/petty/releases/tag/v1.5.30
[1.5.29]: https://github.com/WawRepo/petty/releases/tag/v1.5.29
[1.5.28]: https://github.com/WawRepo/petty/releases/tag/v1.5.28
[1.5.27]: https://github.com/WawRepo/petty/releases/tag/v1.5.27
[1.5.26]: https://github.com/WawRepo/petty/releases/tag/v1.5.26
[1.5.25]: https://github.com/WawRepo/petty/releases/tag/v1.5.25
[1.5.24]: https://github.com/WawRepo/petty/releases/tag/v1.5.24
[1.5.23]: https://github.com/WawRepo/petty/releases/tag/v1.5.23
[1.5.22]: https://github.com/WawRepo/petty/releases/tag/v1.5.22
[1.5.21]: https://github.com/WawRepo/petty/releases/tag/v1.5.21
[1.5.20]: https://github.com/WawRepo/petty/releases/tag/v1.5.20
[1.5.19]: https://github.com/WawRepo/petty/releases/tag/v1.5.19
[1.5.18]: https://github.com/WawRepo/petty/releases/tag/v1.5.18
[1.5.17]: https://github.com/WawRepo/petty/releases/tag/v1.5.17
[1.5.16]: https://github.com/WawRepo/petty/releases/tag/v1.5.16
[1.5.15]: https://github.com/WawRepo/petty/releases/tag/v1.5.15
[1.5.14]: https://github.com/WawRepo/petty/releases/tag/v1.5.14
[1.5.13]: https://github.com/WawRepo/petty/releases/tag/v1.5.13
[1.5.12]: https://github.com/WawRepo/petty/releases/tag/v1.5.12
[1.5.11]: https://github.com/WawRepo/petty/releases/tag/v1.5.11
[1.5.10]: https://github.com/WawRepo/petty/releases/tag/v1.5.10
[1.5.9]: https://github.com/WawRepo/petty/releases/tag/v1.5.9
[1.5.8]: https://github.com/WawRepo/petty/releases/tag/v1.5.8
[1.5.7]: https://github.com/WawRepo/petty/releases/tag/v1.5.7
[1.5.6]: https://github.com/WawRepo/petty/releases/tag/v1.5.6
[1.5.5]: https://github.com/WawRepo/petty/releases/tag/v1.5.5
[1.5.4]: https://github.com/WawRepo/petty/releases/tag/v1.5.4
[1.5.3]: https://github.com/WawRepo/petty/releases/tag/v1.5.3
[1.5.2]: https://github.com/WawRepo/petty/releases/tag/v1.5.2
[1.5.1]: https://github.com/WawRepo/petty/releases/tag/v1.5.1
[1.5.0]: https://github.com/WawRepo/petty/releases/tag/v1.5.0
[1.4.2]: https://github.com/WawRepo/petty/releases/tag/v1.4.2
[1.4.1]: https://github.com/WawRepo/petty/releases/tag/v1.4.1
[1.4.0]: https://github.com/WawRepo/petty/releases/tag/v1.4.0
[1.3.4]: https://github.com/WawRepo/petty/releases/tag/v1.3.4
[1.3.3]: https://github.com/WawRepo/petty/releases/tag/v1.3.3
[1.3.2]: https://github.com/WawRepo/petty/releases/tag/v1.3.2
[1.3.1]: https://github.com/WawRepo/petty/releases/tag/v1.3.1
[1.3.0]: https://github.com/WawRepo/petty/releases/tag/v1.3.0
