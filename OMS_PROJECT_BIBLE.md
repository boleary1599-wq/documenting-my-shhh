# Organising My Shit (OMS) — Project Bible

**NHCTF / Theatre Project Bible:** https://docs.google.com/document/d/1JNukZAztfgLx8N-LYoXGaVy5P9GlhtuOCNRAnYHLuB8/edit

**Project:** Documenting My Shit / OMS  
**Repository:** https://github.com/boleary1599-wq/documenting-my-shhh  
**Live hub:** https://boleary1599-wq.github.io/documenting-my-shhh/  
**Master Bible Index:** https://docs.google.com/document/d/1qo2sspFOyT3Ao56d7TBevvuEE7MuNqVBDKHQamaUDTo/edit  
**Created:** 1 December 2026

## 1. Purpose

OMS is Brendan's personal project hub: a deliberately minimal, visual constellation of independent projects and working areas. It is a doorway and orientation tool, not a replacement for project Bibles, source repositories, or working documents. Each project retains its own authoritative materials.

The hub should make it easy to move between active projects without turning into a conventional dashboard full of status panels, explanatory filler, or unnecessary controls.

## 2. Design principles

- Preserve the sparse, dark, space-like visual language.
- Black background, restrained grey/white monospace labels, subtle stars.
- Projects are positioned as a constellation rather than presented as a conventional list or grid.
- Keep labels legible and uncluttered; avoid filler copy.
- Preserve the independent spatial groupings and their mobile layouts.
- Make only small, deliberate changes. Do not redesign or reorganise the constellation without Brendan's direction.
- The two inspirational quotations sit in a separate header above the constellation, not inside its coordinate system.

## 3. Current hub structure

The current `index.html` contains these areas and doorways:

### Education constellation
- PYP curriculum / PYPC — currently a placeholder link (`#`).
- Number Fluency — local `number-fluency.html` page.
- CBIM — local `cbim.html` page.
- Coaching — currently a placeholder link (`#`).
- Podlessons — Kimcast podlesson page.

### Podcasts and discussion
- Maudecast — published Maudecast Extended Universe site.
- F.A.L.L.O.U.T. — published podcast site.
- REED — Podbean.
- ZAZZ — its Google Docs project document.
- Podcast menu is a small constellation of its own; preserve its dropdown/hover/focus behaviour.

### Arts constellation
- Art — OLEARY1599 ART website.
- Music — currently a placeholder link (`#`).
- Writing — currently a placeholder link (`#`).
- Comics — Great British Boys' Comic Archive.

### Other independent doorways
- Map Lite — currently a placeholder link (`#`).
- GRR cluster — GRR1, GRR2 and cardboard project labels; current visible labels are not ordinary external links.
- SEO — Google Search Console.
- CA$H — Fourthwall store administration.

The constellation and exact positions are defined in `index.html`; the list above is descriptive, not a mandate to move items.

## 4. Inspirational header

The header currently displays:

1. “You will get to it.”
2. “Don't be afraid of anyone. Get a really good bullshit detector. And be really, really tender.”

The second quotation is attributed on the page to **Laurie Anderson & Lou Reed**, following Brendan's explicit correction. Keep the header separate from the constellation layout. Do not silently rewrite either quotation or its attribution.

## 5. Working-chat links

The page has a browser-local working-chat mechanism. It adds a small chat control beside supported project doorways and selected cluster items.

- A user can save a private ChatGPT conversation URL in browser local storage for that item.
- Clicking an existing chat control opens the saved conversation.
- Shift-click allows the URL to be edited; a blank value clears it.
- Accepted URLs are private ChatGPT conversation links matching `https://chatgpt.com/c/...`.
- The Number Fluency item has a code-level default conversation URL; other items generally rely on browser-local values.
- These links are browser-local, not a server-side shared database. Different browsers/devices will not automatically share them.
- Never publish private conversation URLs to the public website without explicit confirmation.
- When migrating a project chat, follow the Master Bible Index migration protocol: verify the new chat first, then update that project's Working Chat link and verify the target.

## 6. CA$H / merchandising

The CA$H doorway currently points to:

https://admin.fourthwall.com/store/oleary1599/

It is an administration doorway, not a public product listing or checkout. No products are represented as published by this checkpoint. Keep the distinction clear: a link to shop administration does not mean a product is live.

## 7. Technical structure and editing rules

- The live hub is a GitHub Pages site built from the repository's static HTML.
- Main page: `index.html`.
- Supporting local pages currently include `cbim.html` and `number-fluency.html`.
- Most layout and responsive positioning are implemented in the page's CSS; the constellation has accumulated successive CSS overrides. Inspect the final cascade before changing positions.
- The working-chat controls are injected by the page's JavaScript and use browser `localStorage`.
- Preserve existing URLs, labels, chat behaviour, and unrelated markup when making a small change.
- Avoid wholesale rewrites of `index.html` for minor updates.
- After every edit, fetch the changed source from GitHub and verify the exact change and preservation of nearby functionality.
- Source verification is not the same as live visual verification. Check the deployed site separately where possible and report deployment/rendering uncertainty honestly.

## 8. Current checkpoint — 1 December 2026

### Verified in repository source
- Inspirational header is present above the constellation.
- “You will get to it.” is present.
- The Laurie Anderson / Lou Reed quotation is present with attribution “Laurie Anderson & Lou Reed”.
- CA$H doorway points to the Fourthwall administration URL.
- Desktop and mobile CSS positioning rules exist for CA$H.
- CA$H is included in the shared doorway working-chat injection selector.
- Latest relevant commits:
  - `0d480dd87b11942fc461422e99fc16268a172557` — inspirational quotes.
  - `4bc4fbe04e2c257920d2ab55836c443e105510d9` — CA$H doorway and attribution correction.

### Not yet verified
- Live visual rendering of the header and CA$H position.
- Successful live click-through to Fourthwall administration.
- Current GitHub Pages deployment status.

### Next small jobs
1. Visually inspect the live hub on desktop and mobile; adjust only if something is genuinely broken.
2. Check the CA$H doorway opens the intended Fourthwall admin page when Brendan is signed in.
3. Review placeholder doorways (PYPC, Coaching, Music, Writing, Map Lite) and decide whether to connect, remove, or retain each.
4. Check that working-chat controls remain usable after any future constellation changes.
5. Keep this Bible and the Master Bible Index in sync when a material OMS change is completed.

## 9. Governance

The Master Bible Index is the project-routing gateway. This file is the dedicated OMS project record. Update this Bible after significant verified changes, and update the Master Bible Index when the Bible location or a major checkpoint changes.

**Do not claim completion based only on a successful source edit. Verify the resulting repository state, and distinguish source verification from live deployment and visual checks.**

## 10. Lyrics quick capture — 1 December 2026

Destination: private 2026 Lyrics Google Doc; resolve via the Master Bible Index.

When Brendan sends a message beginning `LYRICS:`, append the remaining text verbatim to the bottom of this document, date-stamped, preserving line breaks, spelling and punctuation. Do not critique or rewrite. Verify the appended text before confirming. This is a ChatGPT workflow requiring connected Drive access and retrieval of this instruction; an OS-wide capture shortcut is not yet configured. Do not publish lyrics to GitHub.

## 11. Patreon automation — 1 December 2026

Verified on Brendan’s Chrome: Automa workflow OMS – Patreon, ID `GxM-8ZhBp1SG_G735FIil`. Launch URL: `chrome-extension://infppggnoaenmfagbfknfkancpbljcca/execute.html#/GxM-8ZhBp1SG_G735FIil`. Manual trigger opens Patreon direct messages, waits 10 seconds, extracts body text, then active-tab JavaScript downloads `patreon-inbox.txt` using Blob and an anchor download. Uploaded output verified: 12 visible conversation previews; not full histories. Clipboard variable substitution and direct JavaScript clipboard attempts failed; use download instead. OMS index source now includes a copy-launch-link button beneath the quotes (commit 4f9d8e0a70298e92bac114a46f914710847a836d); paste into Chrome address bar because web-to-extension navigation may be blocked. Source readback verified; deployed button not yet tested. Export corrected workflow from local Automa for authoritative backup; original uploaded JSON predates the download fix. Do not publish inbox contents.

Backup checkpoint: corrected `OMS – Patreon.automa (1).json` received and parsed successfully. Verified all four edges form trigger → new-tab → delay → get-text → javascript-code; final website-context code downloads patreon-inbox.txt via Blob. No clipboard block remains. Backup supplied to user; local import/recovery not tested. Live OMS button test remains outstanding.

## 12. MCEU LinkedIn — 2 December 2026

Added a small LinkedIn shortcut beneath the Maudecast link in the podcast constellation, preserving the original project link, working-chat key and existing positions. Target: https://www.linkedin.com/company/the-maudecast-extended-universe/ . Source readback verified; live desktop/mobile rendering pending. Museum footer link also committed in Maudecast repository (d280ca0c5349c1df8a96439dcc3884048fa3aee0). No private address published.

## 13. Management strip — 2 December 2026

User approved NOW, INBOX, WAITING and QUICK WINS above the constellation. Implemented as a compact collapsed-by-default strip with counts, add, move and Done controls; tasks stored only in browser localStorage (oms-desk-v1), no private tasks published, no paid backend. Done removes the item; no history or automatic connector synchronization yet. Commit e2ba5c1d1b1e75c6bf82a6c4e44697f9d13f303c. Exact source readback passed and removing the inserted block reproduces the original index.html byte-for-byte. Live page retrieval failed; deployment, visual and interactive browser tests pending. Next test add/move/Done/reload and mobile layout before integrating automated inbox or priorities.

## 14. Brax — 3 December 2026
Added independent brax doorway to the Brax Bible, with desktop/mobile positioning and existing generic working-chat control. Exact index source readback passed; live rendering pending. No private chat URL published. Hourly Gmail response alerts active in ChatGPT.

## 15. 2027 — The Year of the Audience (5 December 2026)

User-approved portfolio direction: retain creative ambition while prioritising finished work reaching genuine audiences. Targets by 31 December 2027:

| Flagship | Target | December launchpad |
|---|---|---|
| Miserable Fortune Press | 100 book sales | Independent reviewer outreach |
| F.A.L.L.O.U.T. | 1,000 monthly website visitors | Quality audits and visitor analytics |
| How Lift Am I? | 100 genuine external users | Reliable melody detection |
| PROCESS | Completed, researched manuscript | Source-led writing |
| Maudecast | One substantial external creative collaboration | Showreel and existing industry contacts |

All baselines remain unverified; do not substitute zero for unknown. Track sales, monthly unique visitors, distinct external users, manuscript completion and actual collaboration separately from activity counts. No unnecessary subscriptions or invented success metrics. Proposed monthly review cadence; preserve independent project Bibles and existing constellation layout. Next: establish dated, evidenced baselines from authoritative sources. No website changes or expenditure authorised by this checkpoint.

## 16. Miserable Fortune Press — launch baseline and reviewer handover (5 December 2026)

KDP Orders report supplied by Brendan covers 1–5 December 2026, with all authors, both books, all marketplaces, formats, pricing and distributions selected. It reports 0 processed orders and 0 units for both titles: *I Fly Through the Night on Silver Wings: The H. Robo Story* and *Jeff Apple: The Price of Everything*. Both books were published two days before the report was reviewed (3 December, per user confirmation), so this is the launch-period baseline, not a lifetime historical audit. Starting target: 100 combined book sales by 31 December 2027. Recheck placed and processed orders separately; report lag can affect processed orders.

Reviewer outreach: Gmail SENT search identified 30 distinct previously contacted recipients across the existing H. Robo and Jeff Apple campaigns; Maggie Ball appeared twice in the search results but counts once. Strange Horizons was already contacted on 4 December 2026; do not send again. Five BookSirens directory leads surfaced for possible screening: As Told By Zaheerah, Utopia State of Mind, This Is My World, MP Book Reviews, and Review Tales by Jeyran Main. These are leads only, not verified eligible reviewers or submissions. Individual AI policies, current availability, duplicate status and contact routes must be checked before any approach. No emails to these five were sent in this session; no spend. Existing daily MFP reviewer-reply monitoring remains active.

Next session: verify the five leads individually against primary reviewer policies and Gmail sent history; send only eligible, non-duplicate, free enquiries with transparent AI disclosure; verify each sent message; then update the authoritative MFP record and Master Bible Index. Avoid further broad prospect lists without completing submissions.


## 17. Speaker diarization — Maudecast audio workflow (5 December 2026)

Added a **diarization** doorway beside Music in the Arts constellation. The doorway opens the gated Hugging Face model page for [pyannote/speaker-diarization-community-1](https://huggingface.co/pyannote/speaker-diarization-community-1); a secondary **pyannote docs** link opens the [pyannote.audio repository and documentation](https://github.com/pyannote/pyannote-audio). The standard OMS working-chat control is automatically injected beside the new doorway and uses the existing browser-local oms-chat:diarization key. Brendan must use **+ chat** to save the private ChatGPT conversation URL in that browser; no private conversation URL is hard-coded or published.

Desktop/mobile positioning added near Music without moving existing Arts doorways. Source commit: `48a0ecf458a79622249e59c3e265c326ba2a9ad6`. Post-commit GitHub readback verified the model link, docs link, responsive CSS and existing shared working-chat injection selector. Live GitHub Pages deployment and visual/browser click testing remain outstanding.

Current technical progress (5 December 2026, evening): Hugging Face CLI is available inside the activated `.maudecast-diarization` virtual environment at `/Users/brendanoleary/.maudecast-diarization/bin/hf`; running `hf auth login` outside that environment previously returned `command not found`. Activation command used: `source ~/.maudecast-diarization/bin/activate`. Hugging Face authentication succeeded with the read-scoped token named `Maudecast`, saved in the user's Hugging Face cache. The token itself must remain private and must never be copied into OMS, GitHub, logs or public links. The test script successfully ran `Pipeline.from_pretrained("pyannote/speaker-diarization-community-1")`, downloaded the model components (including segmentation, embedding and PLDA assets), and printed `SUCCESS: Community-1 loaded.` The isolated Python 3.12 / pyannote.audio 4.2 environment and model initialisation are therefore verified. **Outstanding: run the first real audio diarization test**, inspect speaker labels and timestamps, and establish a repeatable command/script for Maudecast recordings.


## 18. Music making — One Take Studio and direct Drive recording (5 December 2026)

The Arts constellation's **music** doorway now opens the One Take Studio recording page for the current project, **009B — Meat Lottery**:
https://boleary1599-wq.github.io/one-take-studio/009b.html?v=drive1

Project state at this checkpoint:
- Original song, not a remix of Primitive Engine.
- Revised direction: literal working-men's-club meat raffle; less frantic punk, more sleazy/hypnotic garage-rock swagger.
- Backing prototype: 105 BPM, approximately 27 seconds; quieter/darker guitar and more prominent bass. Instruments remain synthesized.
- Recording page deployed in the One Take Studio GitHub Pages repository with the backing and timed lyrics embedded.
- The previous Save implementation downloaded recordings to Downloads. This is explicitly unacceptable; the required workflow is recording → authenticated direct upload to Google Drive → verified saved file.
- Google OAuth client created in the Google Cloud project **how-lift-am-i**. Google Drive API is enabled. Client ID is configured in the studio's browser code; no client secret is required or stored in OMS.
- OAuth consent screen is configured for testing. Outstanding user action: add the user's Gmail address under **Google Auth Platform → Audience → Test users**.
- Direct Drive upload has NOT yet passed a live authentication/upload test. Do not record a proper take until a five-second test recording is confirmed in Drive by successful upload and non-zero file size, with no local Downloads file.
- Initial upload destination may be My Drive root rather than a dedicated Music Making folder; folder routing can be improved after the core upload path is proven.
- The Music Making project Bible still needs its own authoritative checkpoint update; this OMS entry is an orientation record, not a replacement.

Acceptance test: authenticate in the deployed studio, record five seconds, save to Drive, verify the created Drive file and size, and confirm no local download. Only then declare the recording workflow ready.

OMS source change: 2d3a0d4ad4a59fc3fd4e12f583eff2583e228acd (index.html). Live GitHub Pages deployment and visual/click testing remain outstanding.


## 19. Diarization working chat connection (5 December 2026)

Connected the OMS **diarization** doorway to Brendan's supplied private ChatGPT conversation URL: https://chatgpt.com/c/6b1401dd-3ac4-83ee-af3d-24f32bae84be . Implemented as a code-level default in the existing working-chat injection, following the established Number Fluency pattern. This makes the chat control display **chat ↗** and open the conversation without relying on browser-local setup. The URL was explicitly supplied by Brendan for this purpose. Source commit: `7a3cfb62e29db1fd0bf0abbaf705eacfe837baaf`. Live deployment/click-through still needs browser verification.


## 20. One Take Studio — persistent microphone between takes (5 December 2026)

Updated `one-take-studio/009b.html` so the microphone no longer disconnects automatically after every recording. Previously, the recorder's stop handler called `stopMic()`, closing the media stream and audio analyser; this forced the user to click Enable / test microphone for every take.

New behaviour:
- Enable microphone once; the stream and live input meter remain active after each take.
- The control changes to **Disable microphone** while connected.
- Disable microphone explicitly to stop all tracks, close the analyser context and return the control to Enable microphone.
- After finishing a take, the Save to Google Drive workflow remains available and the user can record another take without requesting microphone access again.
- Cancelling count-in and ordinary recording completion no longer disconnect the microphone.
- Browser permission is still subject to Chrome's site permission and the normal browser lifecycle; closing/reloading the page may require reconnecting.

Implementation committed to the One Take Studio repository: `19db4618fb767e6e8407a6ca79ab07f650174619`. A subsequent source inspection verified the updated handler and the stop-event behaviour. The live deployed page has not yet been browser-tested after this commit; hard-refresh the studio before relying on the new behaviour.

OAuth configuration: Google Drive API enabled and `boleary1599@gmail.com` is now listed as a test user. The direct Drive upload itself still requires a live five-second recording/upload test. The exposed OAuth client secret from the earlier screenshot must be regenerated; the browser app should use only the public Client ID and the OAuth access-token flow.


## 20. OMS audio/GRR layout tidy (5 December 2026)

Reworked the crowded Arts/GRR area after visual inspection of Brendan's screenshot. The speaker-diarization doorway label is shortened to **speaker ID**; its chat control remains supplied by the shared working-chat script, and the pyannote documentation link sits beneath it. The GRR cluster has been moved right and given more internal spacing so it no longer collides with the audio-research links. Desktop and narrow-screen overrides are included. Source commit: `b6f9f98550e263885a64382f39c5efefd61d6566`. Source readback and deployment still need checking in a browser; screenshot supplied was 518×248.


Layout correction: the first speaker-ID/GRR arrangement still collided in the rendered page. Reworked the final CSS so the speaker-ID doorway and pyannote docs occupy a separate audio area, while the GRR block is independently centred in its own lower/right zone on desktop and its own lower row on mobile. GRR1/GRR2 chat controls remain inline within their respective catalogue labels. Source commit: `76bd20b375a2de2ec5a90a490b8aa7a7f353f5fa`. Source readback is the available verification; live browser rendering remains to be checked.


## 21. One Take Studio — continuous lyric sheet (5 December 2026)

Updated the 009B Meat Lottery vocal guide to display the complete lyrics as one continuous, readable sheet rather than three separately highlighted and automatically scrolling blocks. Removed the automatic cue-following/scroll behaviour so the singer is not prompted to move between sections. Added understated inline transition hints — **Chorus coming up** and **Final verse coming up** — to signal structural changes without interrupting the performance or requiring interaction.

Committed to `boleary1599-wq/one-take-studio`: `bab2fe81c44fe48c3b6cf1adab4fc8be5fb4995a`. Source re-fetch verified both transition hints are present and the old cue auto-scroll handler is absent. Live browser presentation still needs a hard refresh and visual check.


## 22. One Take Studio — microphone state hardening (5 December 2026)

User reported that the Enable microphone control reappeared during the recording workflow. Updated `one-take-studio/009b.html` to check for a live audio track before treating the microphone as connected; handle an audio track ending unexpectedly with a clear reconnect message; keep the microphone connected after finishing a take; and enable another recording only when the stream remains live. Explicit Disable still disconnects the microphone. Source commit: `df812b235ada228724ee1ecd52b9b4f9f8b92f40`. Re-fetched source verified the live-track check, ended-track handler and post-take status. A live browser test is still required; use the cache-busting URL and confirm the control remains Disable microphone after a take.


## 23. Meat Lottery — vocal capture engineering update (5 December 2026)

Updated the 009B recorder source to capture the processed microphone signal rather than the unprocessed hardware stream. Added adjustable input gain (0.5×–4×, default 2× / approximately +6 dB), a gentle dynamics compressor (threshold −24 dB, ratio 3:1, soft knee, fast attack and moderate release), and maximum playback element volume. The live meter remains connected to the pre-gain microphone signal. The recorder now uses a dedicated Web Audio MediaStreamDestination for the processed vocal capture. Source commit: `818f1b2bc248cf4d0a79b837695849f2214d6a8c`; source re-fetch verified the compressor, gain control and processed-stream MediaRecorder input.

Outstanding and not to be represented as complete:
- Microphone re-prompt: browser permission is controlled by Chrome. `getUserMedia` is called once per page session; if Chrome site permission is set to Ask, or the page is reloaded, Chrome may prompt again. User must set site Microphone permission to Allow. Persistent stream after repeated takes still requires a live test on the user's machine.
- Backing: existing 009B master remains a 27.45-second prototype at 105 BPM, not a full-length song. Do not loop it and call that a finished arrangement. Compose and render a genuinely developed full-length arrangement before the next proper vocal take.
- Vocal timing: no user vocal take has been received or found in Drive. No timing correction, phrase alignment, pitch correction or comping has yet been performed. These require the actual raw vocal file. Once received, preserve raw and create a separate edited copy; detect phrase onsets against the backing, align phrase-level timing with stretch/compress and crossfades, then audition and verify intelligibility/artifacts.
- Vocal level: the new gain/compression path is code-verified only; it still needs a five-second test recording and playback-level check. Adjust gain to avoid clipping.
- Direct Drive upload: must still be tested end-to-end; do not tell user to record a full take until backing duration, capture level, microphone behaviour and upload are verified.


## 24. OMS music hub — 5 December 2026
Music door now links to music.html, providing current 009C studio, Music Making Project Bible and previous 009B studio. Homepage and hub source re-fetched and verified. Live Pages deployment and 009C audio/recording tests outstanding. Music Making Bible is Markdown; native Docs batch update failed, so its 009C checkpoint still needs a Drive raw-file update.


## 25. Mandatory project Bible architecture — 5 December 2026
User directive: every OMS project must have its own authoritative project Bible, accessible from its OMS project hub alongside the working project. The Bible is the starting point for every continuation: read it, resume latest checkpoint, execute, verify, update before finishing. Reuse existing Bibles; do not create competing copies. Each Bible must contain purpose, constraints, links, decisions, verified progress, unresolved blockers and next checkpoint. New projects require a Bible before substantive work. Audit all existing OMS doors and repair missing Bible links; audit remains outstanding.


## 26. Project-door audit — 5 December 2026
Homepage inspected: 18 destinations (PYPC, coaching, podlessons, Maudecast, Fallout, REED, Zazz, art, music, speaker ID, writing, comics, CBIM, number fluency, MAP Lite, SEO, CA$H, Brax). Three currently expose Bible links (Zazz, Brax, music hub); coaching, art, Fallout and Maudecast have identified existing Bible routes in Master Bible Index but not linked from their doors. CBIM and number-fluency subpages contain only back navigation as anchor links; no Bible anchor. Remaining 11 destinations require authoritative Bible discovery or creation after checking for existing documents. PYPC, coaching, writing and MAP Lite have placeholder doors. No new duplicate Bibles created. Next 26A: verify and link four identified existing Bibles, then resolve remaining eleven. Live browser checks outstanding.


## 26A — Four Bible gateways linked
5 December 2026: coaching, art, fallout and maudecast hub pages created and exact content read back. Homepage links to all four verified. Existing working destinations retained except coaching which was already a placeholder. Maudecast editorial and continuity Bibles linked. Seven of eighteen destinations now expose Bible routes. Eleven remain to resolve. Target Bible URLs sourced from Master Bible Index; individual target availability and live deployment not tested in this pass.


## 26B — Writing gateway and remaining Bible search
5 December 2026: searched Drive for PYPC, Podlesson, REED, diarization, comic archive, CBIM, number fluency, MAP Lite, SEO, CA$H and writing. Writing hub now links existing PROCESS, K.E.E..R.Y. Logs and Record Blog Bibles; exact hub and homepage link verified. Eight of eighteen destinations now have Bible routes. Ten unresolved: PYPC, Podlessons, REED, speaker ID, comics, CBIM, number fluency, MAP Lite, SEO, CA$H. Drive search did not establish dedicated Bibles for these; repository inventory still needed before creating missing Bibles. Writing collection not exhaustive; live deployment unverified.


## 27. BIZ MANAGER — 7 December 2026
Created biz-manager.html and linked from homepage governance navigation. Dedicated BIZ_MANAGER_BIBLE.md created and all three files read back. Eight project Gmail search gateways; no private mail contents stored. Live deployment, query accuracy and private status register outstanding.

## Robert Pollard Archive — 10 December 2026
Added to OMS Writing hub with archive and Project Bible links. Three release essays banked; BOB ’88 draft awaits full GLCF audit. Annual retrospectives and sequential Suitcase 1 pseudonyms approved. Live deployment pending verification.


## OMS Factory — 12 December 2026
CEO Brendan has three direct reports: BIZMAN (COO, business operations), PROJECTMAN/PROJMAN (CPO, project delivery) and TECHMAN (CTO, technology). BZ/BM/Biz/Bizman and spelling variants summon a business briefing, emails first, then news, obligations, blockers and ranked priorities. PM/Proj/Projectman and variants summon a balanced project briefing across all departments, including progress, blockers, neglected projects and recommended next actions. OMS/Factory/OMS Factory summons both, business first. No new execution without CEO instruction. Staff may be summoned individually.
BIZMAN staff: MONEYMAN (finance), MAILWOMAN (correspondence), SALESMAN (merchandise/revenue), ADMINBOT (administration). PROJECTMAN staff: BOOKWOMAN (books), BLOGMAN (blogs), PODCASTMAN (podcasts), MUSICMAN (music), ARTWOMAN (art), CODEBOT (software), ARCHIVEMAN (archives), TEACHERWOMAN (education), FUNBEAST (recreation without deliverables). Names describe roles; characters may be women, men or nonhuman. User approved the vintage gremlin factory organisation-chart artwork on 12 December. Preserve exact approved artwork, do not redraw. Planned repository asset: oms-factory.png; add a compact expandable chart below the existing hub without moving constellation nodes. Image transfer and website deployment remain outstanding; do not claim published until verified.

### OMS Industries — approved visual revision
12 December 2026: CEO approved the original-character retro comic factory infographic, superseding the Gremlins-themed artwork. Use the exact new artwork, with humans, robots and Funbeast. OMS Industries is an additional alias for the combined BIZMAN then PROJECTMAN briefing. Preserve the existing constellation. Binary artwork upload and homepage integration remain pending until verified.

### OID — OMS Investment Dashboard · 12 December 2026
MONEYMAN. oid.html linked beside Biz Manager. ¥5,000 monthly practice cap, flexible cash/fund/pick allocation, manual yen valuations and matched benchmark comparisons. Browser localStorage and JSON backup only. Never commit portfolio data. No brokerage, trading or live feeds. Tested 390 and 1200px, cap, persistence, return and benchmark. Source readback verified. Broker selection remains open.


## OMS executive governance — 12 December 2026 (approved)

- CEO — Brendan: vision, strategy, priorities and final authority.
- COO — BIZMAN: Chief Operating Officer; business operations, communications, finance, marketing and external relationships.
- CPO — PROJMAN (PROJECTMAN): Chief Project Officer; project portfolio, Bible compliance, research, quality standards, checkpoints and delivery.
- CTO — TECHMAN: Chief Technology Officer; software, infrastructure, integrations, automation, troubleshooting, testing and deployments. Execution over explanation; evidence over promises. Catchphrase: Does the bloody thing work?

The COO, CPO and CTO have equal seniority and report directly to the CEO. Existing departmental staff and briefing conventions are retained; CODEBOT's existing listing is preserved pending any explicit reassignment. All three executives are functional AI avatars, not independently operating employees or services. No additional character development, separate agent infrastructure or website redesign is required at this stage. CEO approval remains required for new execution under the existing protocol. This checkpoint supersedes the earlier two-direct-report structure and any conflicting organisation-chart depiction.


## 14 December 2026 — Miniature Stargates and GRR
User approved miniature circular Stargate icons on project entrances. CSS-only metallic rings with blue centres; existing constellation coordinates and chat logic retained. GRR is one label; GRR1 and GRR2 are source accounts, not separate eras or labels. GRR main entrance temporarily links to its Project Bible; both Bandcamp links retained as provenance. Source commit 9cab50cda7f9446bf1f9a1b49e2b0fe8fb1799f6; exact source readback passed. Live deployment, mobile collisions and click testing pending. No new private chat URL or expenditure. Next verify live rendering and replace temporary GRR destination once shop exists.


### PROJMAN production dashboard · 14 December 2026
[PROJMAN](https://boleary1599-wq.github.io/documenting-my-shhh/projman.html) added at 509a103, governance link 4ebc982. Both files read back exactly. Live homepage click, six project views, EP63 GitHub history, Analytics Needs checking filter and temporary next-action edit across reload passed. Original wording restored. Narrow browser reported 400px with no horizontal overflow on Patreon and Fallout. Backup round trip untested.
Separate Fallout, Behind the Yellow Door, Maudecast, Analytics, Patreon and Merchandise lists. Initial 14 Dec checkpoints. Browser-local edits, manual export/restore. GitHub recent file activity assists comparison only. Bibles remain authoritative. No automatic Bible sync, certification or cross-device updates. Next test backup restore in an isolated browser.

### PROJMAN · Head of Development · 14 December 2026
Brendan gives PROJMAN equal responsibility for creative development and project management. Enjoy what is already taking shape, suggest a playful experiment or useful next direction, and leave the choice with Brendan. No nagging or guilt over unfinished work.
Dashboard commit 7193c7a verified by exact readback. Original comic portrait with wind-up rocket, project-specific suggestions and a prompt based on a local item. Another idea rotates options. Save idea stores an optional local entry outside Needs checking until a stage is ticked. Six-project logic tests passed using simulated storage. No change to factory artwork, homepage, assessment standards or existing checklist data.

### PROJMAN character refinement · 14 December 2026
Supersedes the rocket portrait on the dashboard. Brendan wants a nerdier, old-school Head of Development. A quietly delighted record collector in square spectacles and a knitted tank top, pencil behind his ear, examining a seven-inch single from his carefully indexed box. His suggestions should feel like a fellow enthusiast sharing an intriguing detail. Portrait and first Fallout suggestion committed at eaec963 and verified by exact source readback.

### PROJMAN portrait · 14 December 2026
Brendan requested a simpler drawing. Dashboard portrait 24d8ae4 uses bold lines, plain yellow ground and flat colour. Retain the square specs, pencil, tank top and seven-inch single. Only the embedded image changed. Exact repository readback passed.

### PROJMAN · 14 December 2026 · original portrait restored
Brendan prefers the first portrait. Restored exact rocket image from 7193c7a. Act on it replaces Another idea. It opens an editable local work item with the pitch in notes and a concrete first step. Save idea retains an optional suggestion for later activation. No autonomous publishing or external execution. Commit 17af1f2 exact readback passed and six project logic tests passed with simulated controls.

### PROJMAN suggestion mix · 14 December 2026
Rotate practical next actions, looser tangents and wild cards by project visit or choice. Use the local checklist for the direct pitch and open the existing row. Label verified-item suggestions as follow-ups. Tangents and wild cards are curated prompts. Retain Act on it and Save idea. Source a72046e read back, three modes tested across all six projects.

### PROJMAN · actionable ideas · 14 December 2026
Brendan found a checklist and timestamping instruction insufficient. Act on it should open usable material ahead of administration. Commit 1bda4dd read back exactly. The accidental single provides two streamed EP63 rough cuts based on transcript timings. Live player observed seeking from 40:23–40:36 to 81:34–81:39 or 61:37–61:45. Timing checks only, no listening judgement or exported audio. Direct preview projman.html?v=1bda4dd#trailer. Other curated ideas include editable starters and copy controls. Shipping forecast text visible on live dashboard. Draft changes use local notes. No publishing or external execution.

### PROJMAN direct action rule · 14 December 2026
Brendan requires an action available immediately on click. Label the concrete effect. Act on it performs that action, never just creates or focuses a task. Save idea alone parks the suggestion. Commit b17fbbf exact source readback passed. Live trailer started with one click and advanced from 40:23 with five cards before and after. All 18 curated action mappings checked in code. Browser voices, clipboard and external account access depend on the device. Opening a site only opens it and does not complete the work there. No posting or automatic completion flags.

### EP63 public trailer · 14 December 2026
PROJMAN 5e40d45 links to listener page. Brendan wants creative work to reach its intended audience. Distinguish a working preview from delivery. Identify the destination and verify the audience can use it. Obtain appropriate authorisation before external distribution.
https://boleary1599-wq.github.io/fallout-podcast/#trailer-63 — public homepage, between hero and archive. Verified clean link after reload. Browser playback advanced from 40:23 through the cut to 81:35 and stopped at 81:39. Full episode link opened EP63. Streamed Podbean excerpts, no exported file or social posts. No transcript acceptance implied.

## 14 December 2026 — Untitled Graphic Novel
OMS → Writing → [Untitled Graphic Novel](https://boleary1599-wq.github.io/documenting-my-shhh/writing-hub.html#graphic-novel) links to the [project Bible](https://docs.google.com/document/d/15qyk8tuW7F-u4_r7hcMXwUrKUwB7zeVB3vg-jswpzpc/edit?usp=drivesdk). Soft conspiracy is a working description. Issue 01 has 24 planned pages. Opening panel undecided. Verified the Writing source at 3865871 and read the target document.

## 14 December 2026 — Factory entrance and office
Brendan requested the rules at full volume on black, followed on click by the French Disko line, then the OMS factory. Click the factory to reach the office. This supersedes the sparse opening header. Escape skips the entrance. The office wall chart has eleven shortcuts and Full chart. Portrait layouts put shortcuts below the desk. Full chart preserves the original constellation, working chats and management controls. Direct #chart bypasses the entrance.
Commit 6f7eb026. GitHub source read back. Public HTML and both SVG illustration files matched the tested files. Chromium walkthrough at 390×844 and 1440×900 reached the office and opened Full chart. No One Take changes.

## 14 December 2026 — Office priorities
COO · Bizman and CPO · Projman share the first row in gold, above other shortcuts on desktop and below the desk on mobile. Navigation priority only. All 12 wall links retained. Chromium checks at 390 and 1440 confirmed order, alignment and click targets. Public HTML matched commit 3f85ddf8.


## 16 December 2026 — Executive avatar names and Lifted reporting (CEO approved)
Brendan remains CEO. Agent Cooper (pigeon) is COO/BIZMAN; C-3PO is CPO/PROJMAN; Alvin Techman (robotic chipmunk) is CTO/TECHMAN. All three are executive peers reporting directly to Brendan; existing functional aliases and duties remain. Tunde is Lifted Project Manager reporting to C-3PO and collaborating closely with Alvin on technical delivery. Holmes, Merlin and Spock work under Tunde. Cooper belongs on the OMS-wide chart but not the dedicated Lifted chart; consult him only for relevant operations. These are functional AI avatars, not autonomous employees. Lifted authority: https://github.com/boleary1599-wq/how-lift-am-i/blob/main/PROJECT_BIBLE.md . No website or artwork change authorised by this registration.


## 16 December 2026 — MAILMAN (CEO approved)
MAILMAN is the distinct correspondence avatar, not BIZMAN/Agent Cooper. This supersedes the MAILWOMAN name in the earlier staff roster; correspondence remains within the COO department, with MAILMAN individually callable by the CEO. “Mailman, hit me” and equivalent requests summon a current Gmail briefing: important new messages, replies, deadlines, opportunities, action required and outstanding follow-ups. Check actual connected mail before reporting; distinguish verified facts from recommendations. Prepare replies and inbox-cleanup recommendations when requested; send, archive or delete only with CEO authorisation. Preserve personal, unusual and historically valuable correspondence. MAILMAN is a functional AI avatar, not an autonomous monitoring service. Existing scheduled checks remain unchanged. No website or artwork change authorised.


## 17 December 2026 — Wellness Centre doorway
CEO approved a top-right green Wellness Centre shortcut on the initial Laurie Anderson / Lou Reed rules screen. Source commit 8ab344a6c4b15d3ea34b6f2a199436f30e643b03; exact readback and preservation of original markup verified. Destination is an owner-only Google document (Drive metadata shared=false), not public HTML. Personal content and credentials must never be committed. Google account access is the security boundary; no separate PIN implemented. Live deployment, visual layout and signed-out denial test outstanding. Private document serves as the working record; no clinical assessment framework or scores applied.


## Tomorrow pile — 17 December 2026

CEO-pinned ideas for later consideration only; not active projects, deadlines or production commitments.

- **ART — paintings book:** A physical, curated art catalogue of Brendan’s own paintings, inspired by the compact independent Japanese visual-archive books shown on 17 December 2026. Explore the format, cover stock and reproduction quality when activated. [Existing ART Bible](https://docs.google.com/document/d/1NnLShfgkmtimjc7FL_LFRMoRX5_3ainXGgXYqnyRwsk/edit).
- **MAUDECAST — edited material book:** A possible compact physical anthology of selected, edited Maudecast material, inspired by the same visual-archive book format. Separate from the ongoing comprehensive archive and existing standalone books; selection, editing, layout and printing deferred. [Existing Maudecast Archive Books Bible](https://docs.google.com/document/d/1qH0c3R-uxJIKggC7iBzeu6XpgtM7vemdf6Y4Ud21U1Q/edit).

- **THEATRE — plays archive and One Take Theatre:** Later, inventory original plays, adaptations and unfinished scripts; establish definitive versions, preserve originals, tidy formatting and credits, and consider a physical Collected Plays edition. Explore audio productions using One Take Theatre once reliable multi-voice audio generation and export are verified. Check collaborator approval and adaptation rights before release. Existing collaborative work remains ongoing independently; no script edits or production authorised by this pin.

- **MAUDECAST ANNUAL:** A separate physical Maudecast annual, distinct from the edited-material anthology and comprehensive archive. Format, contents, edition and publication plans to be decided when activated.

Do not activate any of these ideas without CEO approval. No new project Bible, production work, spending or deadline authorised.


## 17 December 2026 — Photorealistic factory and head-office files

CEO requested an actual-looking factory picture, an office with OMS areas presented as files, and the constellation further down the page. Replaced the previous illustrated gate/office chart with two original AI-generated photographic scenes: a winter Lancashire-style red-brick mill marked OMS INDUSTRIES and a warm 1970s industrial head office. Images are fictional, not documentary photographs; the old SVGs remain as fallbacks. The office now has 18 directly clickable manila file folders, with COO/Bizman and CPO/Projman first, and the unchanged constellation and management controls below. The original rules, French Disko message, Wellness Centre link, working-chat code, project destinations and direct #chart bypass are retained. Existing folders cover the linked projects; unconnected placeholders remain on the original constellation.

Source commits: factory asset `973e43dd211532d31257e9d0bc8db9a837cd958c`, office asset `65732c3f38ed7191db6d78f0166c974b386698ac`, homepage `e9b8c409804191bcde03493dda7bcf24010a1cc9`. GitHub readback of all three files matched exactly; the constellation/management source suffix is byte-for-byte unchanged. Both embedded WebP photo assets decoded and verified and inline JavaScript syntax passed. Live Chrome walkthrough verified both images, entry sequence, 18 folders, executive order, PROJMAN click-through, direct office anchor, constellation jump and all 22 working-chat controls. At 390×844 the office files form two columns with no office overflow. Existing constellation chat control protruded 11px at the 981px desktop viewport; preserved rather than redesigning the old chart. Other destinations were checked as source links, not individually opened. Good enough for Bible standard within the scoped redesign. Next: CEO visual feedback; consider addressing legacy constellation overflow separately if requested. No privacy or hosting-audience change.


## 17 December 2026 — Interactive photographic cabinet drawers

CEO liked the new factory photographs but requested that the filing cabinet in the office picture itself be the navigation, not a separate grid beneath it. All 18 established project destinations are now positioned as clickable labels and full drawer hit areas on the original photographed cabinets. The two executive labels remain first and gold. On narrower screens (up to 760px) the two physical cabinet banks open accessible modal file lists of 6 and 12 links respectively; no detached folder grid remains. The constellation shortcut is situated on the bottom-right of the photograph, and the existing constellation, management area and working-chat code below remain byte-for-byte unchanged. Factory and office image assets unchanged.

Homepage commit `d7a9dc3dbd9d889e45e0c249548189ff0d8b7c72`; exact GitHub readback passed. Static checks: all 18 link destinations retained, 6/12 bank mapping, inline JS syntax and original chart suffix unchanged. Live Chrome at 981×934 visually verified all 18 labels aligned to actual drawers, hit areas inside the scene, and successful PROJMAN drawer click. At 390×844 both cabinet buttons opened the correct 6- and 12-link lists and closed successfully. Constellation shortcut jumped to #chart; 22 working-chat controls retained. All 18 destinations not individually opened. Legacy constellation overflow issue remains outside scope. Meets Bible standard for this revision; next CEO visual review.


## 18 December 2026 — Moon factory arrival sequence
CEO approved the new entrance from the morning ideas dump. First screen is an original generated photorealistic Lancashire red-brick mill on the lunar surface, with Earth in the sky and a single warm window. Click factory → the existing Laurie Anderson & Lou Reed three rules (verbatim) → BEWARE OF DARKNESS, with a separate optional George Harrison Spotify search link (no autoplay/embedded recording) → a close-up of the single lit window → the established “There are still things worth fighting for.” line → the existing head office/lobby. Wellness Centre link, Escape shortcut and direct hash bypass retained. Existing office and chart source is byte-for-byte unchanged, with all 18 filing-cabinet destinations and 22 working-chat controls preserved. Bob’s quote is reserved for the Music department per the later CEO clarification, not added to the lobby.

Asset: `moon-factory.css` (original generated WebP 1600×900, SHA-256 d9e3a3fe5767fe2a0b55858cc8201b5d1e9785d4f6460eb8658ceeac27623c5a), commit f38d1991a8e7d7984acd6cf4511015b01803dee5; homepage commit 1cfbf9fddf3dbd6072e0aa92476d2d4d15733945. Both exact GitHub readbacks passed, image decoded, inline JS syntax checked. Independent Editor challenged scope and ran deterministic five-stage, listening-link visibility, hash/Escape bypass, lobby focus, asset integrity and unchanged-office checks. Live Chrome desktop at 2160×1218 verified the lunar photo with Wellness shortcut, five click-through stages including illuminated-window crop, final lobby, 18 drawers and 22 chat controls. CEO responded “love it”. Narrow-screen live rendering remains unverified; no audio playback or individual project destinations tested. Bible-standard for the desktop entrance, pending mobile visual check. Live hub: https://boleary1599-wq.github.io/documenting-my-shhh/ .

### New OMS staff names — 18 December 2026
CEO named Marco (chef; reference Marco Pierre White) and agreed Louis (accountant; pop-culture name reference Louis Tully). These are functional OMS avatars only, not real people, and no financial account access, autonomous trading, spending or new website department has been implemented. Chef/accountant portraits and functional destinations remain to be designed separately if requested.

### BOSWELL BISCUIT — 18 December 2026
CEO named Boswell Biscuit as his personal assistant, distinct from COO/Coop, Mailman, Marco and Louis. Functional OMS avatar name only; specific duties, character image and site doorway have not yet been specified or implemented.

### Idea pile — Jeff Apple audiobook / One Take audiobook mode (18 December 2026)
Parked by CEO for later: self-narrated audiobook of *Jeff Apple: The Price of Everything*, including Brendan's own Jeff Apple character voice. Explore an Audiobook mode alongside One Take Studio or One Take Theatre (placement not decided): chapter-by-chapter manuscript display, recording and retakes, chapter assembly, consistent audio levels, and chapter/file export. Preserve the approved published manuscript. No recording, app development, distribution, expenditure or deadline authorised; reactivate only when CEO requests.


### 18 December 2026 — Harrison reference relocated
CEO requested Beware of Darkness near Wellness. Homepage commit `41b9c17337e93407c6b7b4167a1b72afc3d5945f` exact source readback passed; Harrison title and optional listening link now beside Wellness shortcut, removed compulsory Harrison scene. Four arrival scenes remain; office and chart suffix unchanged. Live desktop/mobile and independent editorial review outstanding; not certified. Next grand industrial reception foyer, retaining cabinet navigation. No private Wellness content changed.


### 18 December 2026 — SVG reception prototype
CEO approved SVG/CSS alternative to generated image. Homepage commit `55cef807b8096e96e6909dabbebfa7d78d9d10f6` exact source readback passed; original office/chart suffix byte-identical. New foyer before records office, brick arches, iron columns, staircase, reception desk, six navigation links to existing destinations, mobile two-column layout, entrance focus redirected to foyer. Department grouping provisional; Music and Coaching are direct links rather than full department hubs. Independent Editor and live desktop/mobile verification outstanding; prototype not yet certified.


## 19 December 2026 — NHCTF routing repair
CEO authorised permanent Theatre/NHCTF pathways. Master Bible Index now contains a verified NHCTF routing entry with original archive and Different Universes folder links. OMS index.html governance navigation now includes Theatre / NHCTF linking to that index; source readback verified (commit 85c81694605f4664b4c991935296256265462ca0). Live deployment not tested. Dedicated NHCTF Bible remains unrecovered; no replacement created. Next: recover authoritative Bible and connect dedicated Theatre department page; preserve archive permissions and originals.


## 19 December 2026 — NHCTF Bible established
CEO authorised a new authoritative [NHCTF Project Bible](https://docs.google.com/document/d/1JNukZAztfgLx8N-LYoXGaVy5P9GlhtuOCNRAnYHLuB8/edit). Master Bible Index linked and verified. Reconcile any earlier Bible if recovered. Volume 01 definitive Wigan 2017 script recovered; next book assembly preparation.


## 20 December 2026 — Reception separation interim update
CEO approved retaining lunar artwork, removing opening Wellness shortcut, three arrival scenes (factory, rules, illuminated window), quote in reception, Cooper entry, separate records office and department navigation. Homepage commit db81790b3ad42f09c2a9926e43b15564f934e775 exact readback verified. SVG hidden, existing office photo reused as interim reception backdrop, hash-based room visibility added, Wellness remains in reception, Cooper links to existing COO dashboard. Dedicated photorealistic grand reception and Cooper portrait not yet produced; live browser and independent editorial verification outstanding. Not final Bible-standard visual acceptance. Existing cabinet and chart source retained apart from surrounding navigation and room visibility rules.


## 21 December 2026 — CEO motto plaque
CEO requested the new motto somewhere cool in the factory. Brass-style plaque in grand reception, before department doors: “Take every stupid idea you have and push it until it explodes.” Existing entrance, reception motto, doors, office and chart preserved. Homepage commit fda48ef0642d4bb6649233627bd4b3460c1181cd; exact source readback and removal-equivalence check passed. Live visual and independent Editor verification pending. Second motto not recalled; no substitute invented.


## 21 December 2026 — Education department rename
CEO approved Education & Coaching Global as OMS department name. Reception doorway renamed, existing coaching-hub destination and all project labels retained. Homepage commit 17cbf70a90db0a9f5a1009defc263dfb0c8a89d4; exact readback and single-change preservation check passed. Alan appointment and Brendan/Adam joint project registration are separate next steps. No school materials republished. Live visual and independent Editor review outstanding.


## 21 December 2026 — Education leadership and Global Coaching
CEO appointed Alan Watts as fictional OMS Head of Education, overseeing Education & Coaching Global. Global Coaching is a distinct joint project run by Brendan and Adam, not by Alan; equal input on joint research and conference work. Existing Coaching Bible V0.23 remains authoritative for coaching research; six worldwide conference candidates and target three presentations in 2027–28, subject to joint agreement. Department hub labels and leadership added at 4efdff037c8e8753f1da2e5b273dc8a5e7e1df49; exact source readback passed. Existing Bible link preserved. No school material republished, spending, or representation of Adam's consent to commercial activity. Live visual and independent Editor verification outstanding. Next: inventory resources and recover remaining original frameworks before research drafting.


## 22 December 2026 — Lunar Maudeyverse doors and execution rule
CEO authorised two yellow doors side by side at top left of lunar opening, linking IMFDB5 and Space Heaven starter pages with return links. Homepage commit 19beee8255ab57c39df03af0ea4bcc812cf95cf5; exact source readback passed. Original image retained. Live browser and independent Editor verification outstanding; not certified. Execution rule: once authorised, investigate, execute, commit, verify, bank and report without repeated approval; stop only for genuine blockers or essential decisions. No invented completion claims.

22 December — CEO screenshot showed missing lunar doors. Source inspection identified entrance button z-index 2147483647 obscuring navigation at 20. Scoped button to z-index 0 and fixed portal navigation above it. Commit 3618030ee4578365f3918bec3a1094004396ebf7 exact readback passed; live retest and independent Editor pending.


22 December — Corrected Maudeyverse route from recovered CEO morning instruction: Moon → IMFDB 5 or Space Heaven → Edge of Space Time → Springfield → Springfield Township → Turnpike → Oklahoma → Wesley Mans / IMFDB 1 → Sunderland Island → Wee Wee Principality → Even Weir Republic → Moon. Eleven white starter pages with black titles and next yellow doors committed and individually read back exactly. Last route commit f3635e100695ed44b193ad5bdcc5520329852419. Live browser traversal and independent Editor pending. Supersedes direct return links.

22 December — CEO confirmed all circuit links work. Approved four-area IMFDB5 historical cast layout. Populated 57 designations (not unique individuals) from two original spin-off documents and S11–12 Archive Bible register; clickable text profiles, explicit uncertain fates and era separation, onward route preserved. Commit 4017164298956d109d8edb41a7aab78c460ab74c. Original artwork, primary season-book reconciliation, live rendering and independent Editor review pending. No simultaneous residency asserted.


22 December — Space Heaven populated after five research passes (performed transcript sweep incomplete; website episode archive only links S1). Original S10, S11, S12 I/II and S10 register consulted. Eight exhibit areas, 38 expandable grouped profiles, not unique residents; seven approved areas plus Space Heaven Heaven from S12 II. Conflicting Six Squares rosters separated, Wet Panther status disputed, historical eras and script-only provenance marked; linked Limbo distinguished from Heaven. Onward yellow door retained. Commit 957d2e158a1b976db672b6e628fbdad78eb56fa0 exact source readback passed. Independent Editor, performed recordings, exhaustive source reconciliation, artwork and live rendering remain pending. Working archive prototype, not final canon certification.


22 December — CEO approved visible cast gallery instead of dropdowns. IMFDB5 already has open cards; Space Heaven converted all 38 grouped profiles to open cards with initials placeholders, preserving every biography, source and route. Commit 7dbf5570898ec6546765954bd7872c6e901c5306; exact readback passed. Original portraits, individual grouped-name splitting, live rendering and independent Editor review pending. Apply visible cards to subsequent worlds.


22 December — Edge of Space Time working gallery published: 51 visible historical profile cards across seven exhibit groups, S5/6/10/12 I/II and S10 register evidence. Four research sweeps; fifth performed-transcript sweep outstanding. Contradictory deaths and repeated era entries labelled. Initials placeholders; Springfield onward door retained. Commit 10218be65c00bfc448a419c35b17f70696eb7ba5; exact readback passed. Live visual and independent Editor review pending. CEO requested overnight checkpoint here; next Springfield after outstanding audit.


23 December — IMFDB5 minimalist arrival and compact character directory implemented in 5f34d8ce8c0dce8580b8994254bc34e25db9eb78. Factory HQ icon, onward yellow door, title and Characters scroll link; four columns, five-row viewport sizing, initials beside names. All 57 original profile cards and source notes retained verbatim in hidden archive. Exact source readback passed. Individual handbook links, portraits, live visual and independent Editor verification outstanding. Other ten pages unchanged.


23 December — Space Heaven minimalist arrival and directory committed 5601cbbee1d17bc5819b157d31afe17cd26bf49b; all 38 grouped profiles and source notes preserved verbatim in hidden archive. Exact source readback passed. Same layout as IMFDB5; portraits, individual handbook links, live visual and independent Editor verification outstanding. Two of eleven pages updated.


23 December — Edge of Space Time minimalist arrival and directory committed 3b9d68077591fa6ea3b2315ba7a0854c69b84026; all 51 historical profiles and source notes preserved verbatim in hidden archive. Springfield onward retained. Exact source readback passed. Portraits, individual handbook links, live visual and independent Editor verification outstanding. Three of eleven pages updated.
