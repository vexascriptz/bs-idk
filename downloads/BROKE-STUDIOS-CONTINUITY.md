# Broke Studios — continuity checkpoint
Updated 2026-11-30.

## Studio
Broke Studios is a genre-independent Roblox studio. Brand: cheerful raccoon in cardboard box, warm cream, tan, cocoa-brown rounded lettering. Tagline: Good games. Bad budget. ChatGPT handles creative direction, research, original concepts, prompts, style and UI feedback; Claude Code builds and tests the games.

## General methodology
V9.1 (formerly BLACKLABEL) is current. Retain Discovery, Own, Remix, Claudette, style library, capability labs, reference fidelity, design-first menu-board UI, independent critics, reusable kits, actual playtesting, launch checks and fair optional purchases. Extend previous research, do not replace or forget it. Inspect actual runtime evidence, never claim screenshots, code tests or AI simulations prove quality. Review tools, licenses and scripts before installation. Avoid unnecessary paid APIs.

## Pocket Provinces
Separate project-specific 13-stage desk. Original direction: living miniature kingdom, close PEAK-inspired visual principles with original assets, Tiny Glade architecture, Bad North camera, Dorfromantik connected terrain, Territorial.io readable ownership. Existing screenshots showed distant board, noisy grass, disconnected tiles, generic UI and possible clipping. One approved vertical slice before scaling. Actual project rules override mockup details. Claude implements the game. Completion/deletion progress is browser-local and exportable, not stored in this file.

## Hub
https://github.com/vexascriptz/bs-idk
Expected Pages URL after enablement: https://vexascriptz.github.io/bs-idk/
The web portable skill includes the complete master, router, setup, and resources, but not the original full V9.1 archive's executable helpers, critic files and other modules. Keep the original full ZIP for production. Preserve the current prompt desk and browser storage key.

## Future roadmap — not launched
Build a Broke Studios development resource brand: free resources and original premium guides, prompt packs, skills and production kits, plus a Discord community and TikTok developer content. Focus on making resources useful and tested first. Follow licensing and age/account/payment requirements, including guardian involvement as appropriate. No storefront, payment account or social accounts were created.

## When a chat becomes too long
Save this checkpoint, newest master/full skill and project progress backup. Attach to a new chat and say: Continue Broke Studios from the attached continuity checkpoint and latest master prompt. Inspect current project files and GitHub state before editing. Preserve prior research, maintain separate general and project-specific knowledge, and do not invent missing details.

## Workspace update
The homepage is now the universal Broke Studios workspace. Built-in collections: Studio setup, Production prompts, Pocket Provinces, Guides & downloads, Claude commands, Art styles, Research & tools. Create a game with optional copies of the standard workflow; add/edit custom prompts; save generator output to a project; mark, soft-delete and restore items. Progress is saved in browser local storage `broke-studio-workspace-v1`; the previous `broke-pocket-v9-checklist` is migrated and synchronized for compatibility. Export the complete workspace JSON when moving devices or continuing a conversation. Custom projects and their prompts are local only; never upload private workspace backups to the public GitHub repository.

## Copy-first hub and maintenance rule
The owner wants this hub updated in the same turn whenever meaningful Broke Studios work changes, so they do not need to manually track progress. See AGENTS.md. This requires an available authorized GitHub connector; it is not a background service. The homepage now exposes one full self-contained ChatGPT game-generator prompt with Copy and ChatGPT links, and the workspace holds the remaining guides, commands, projects and tools. Long prompts are collapsed by default. The art library is moving to owner-selected game references, not generic palette presets: study each named game, make a short style-only brief, derive colors per project, and save it to the hub. PEAK is the first provisional reference; prior generic presets remain in version history and the retained master, not the active style list. All existing completion/trash and custom project keys remain unchanged.

## Named hub and automatic continuity — current operating contract
Read AGENTS.md and studio-register.json first when resuming. The site is the canonical public-safe studio tracker; it is not a complete private chat archive. Scout (game discovery), Claudette (concept-specific production contract), Workshop (Claude skill), Fieldbook (complete accumulated methodology and research), Lookbook (game-reference art), Projects (per-game prompts), To-do (shared assistant-maintained tasks), Dispatch (continuity and history). The owner should not have to add games, prompts or tasks by hand. On every meaningful Broke Studios request, update the relevant site records, register and this handoff in the same turn if authorized GitHub access is available. Add explicit new ideas/tasks automatically; move to done only on verified completion, keeping history. Never mark actual Studio work finished without evidence. Preserve the full research and source registry; do not replace it with a summary. The old full V9.1 methodology and portable Workshop ZIP remain available at their stable download paths; the original full 72-file archive with executable helpers must be retained separately. The assistant cannot work or sync between chats without an active invocation and access. In a new chat, give the hub URL and ask it to read Dispatch, AGENTS.md, studio-register.json and relevant Fieldbook/Project files. Do not ask the owner to reconstruct information available in the repository. If unavailable, state what is missing. Existing custom projects and local checkmarks are preserved locally, not part of the public register.

## Current action-first roadmap
The studio register now separates owner (`You`), Claude, ChatGPT and shared Studio work; each task has a phase and optional dependencies. Immediate owner actions: install or verify Workshop (prefer the original full package), open the actual Pocket Provinces project and verify tools, give Claude the handoff and stage 01, and name the next Lookbook game. These remain unconfirmed. Claude should establish the actual intent, benchmark art, mock up UI, then prove and expand a playable vertical slice before release. ChatGPT maintains research, feedback, Lookbook, the hub and continuity. Future: freeze proven reusable kits, select the next game with Scout, then pursue original resource products and community content. Default To-do view is the owner's tasks, with team filters and completed history. The homepage is action-first; Library groups less frequently used tools.

## Immediate Claude handoff / navigation revision
Overview now contains the direct three-step Pocket Provinces onboarding sequence: install Workshop, verify capabilities with the Claude starter, attach concept/current gameplay/current results images, then run stage 01. Do not send all 13 prompts simultaneously. Navigation uses a persistent desktop sidebar and mobile menu, with clear action labels. The next owner setup tasks remain open until confirmed. Live browser testing is still outstanding.

## Latest Pocket Provinces baseline and revised sequence
# Pocket Provinces — reported baseline and revised production order
Updated 2026-11-30 from the developer's supplied Claude briefing. This is a report, not independent verification. Private filesystem details omitted.

## Reported baseline
Competitive real-time territory strategy, 8/16/24 seats filled by bots as needed. Players use influence and treasury to claim, contest and develop generated provinces. Approximate phase lengths: 15 seconds, 30 seconds protected expansion, 8 minutes competition, 2 minutes final (10:45 total). Territory threshold or leading at time expiry wins. XP, levels, ratings and Crowns; cosmetic castles, flags and themes.
Rojo + Python place-file builder; shared Lua rules, server authority, DataStore profile layer and client-generated board/HUD. Historical suite: 94 tests. One preliminary Blender castle, remaining art mainly Parts. Reported clean checkpoint 09e900b (startup and shop fixes). Single player + seven bots reportedly completed full match/rematch, basic actions, invalid-request rejection, XP/Crowns and one Crown-funded castle purchase/equip.
Untested: multiple clients/humans, mid-match joins, intentional leave penalties, persistent saves, phone controls. Profile session lock absent. Robux commerce not implemented. Known issues: clipped scoreboard/action bar, possible invalid CAPITAL/BRIDGE development requests, failed sound asset. Simulations reportedly end nearly always on timer, neutral land consumed around 55 seconds and treasury left after development caps. Win threshold undecided.
Claude reported the visual overhaul never started; Workshop not installed as of that report. Current tools still need verification. No new implementation or test result verified by ChatGPT.

## Agreed revised recommendation (pending owner/Claude execution)
Install/verify Workshop, reconcile project intent and tool capabilities, then foundation sprint: functional HUD, validation, actual multi-client testing, safe persistence/session locking in separate private test experience with explicit owner permission, targeted balance experiments. Start a bounded visual benchmark after intent and functional baseline are understood; do not wait for optional commerce, do not expand assets until approved. Final board/camera and UI design → playable vertical slice → expand and playtest → release QA. Defer Robux until the game is enjoyable, reliable and approved; no public publishing or spending without separate approval.
Use official Roblox references for testing and data stores: see foundation sprint.
Full project-specific plan: downloads/POCKET-PROVINCES-FOUNDATION.md. Preserve stable prompt IDs; new foundation stage pocket:core sits between stage 02 and 03. Workshop installation remains unconfirmed; no production tasks were marked done from the report alone.

## Workshop installation checkpoint
Full edition: extract Broke-Studios-V9.1-Skill.zip, run INSTALL.cmd in the extracted broke-studios folder, and restart Claude Code. It installs into ~/.claude/skills/broke-studios by default and adds critic agents while preserving existing agent files. In the local Claude Code project session, run /broke-studios SETUP. Confirm SKILL.md and the reference folders are accessible, and report diagnostics before starting the Foundation Sprint. The website ZIP is the smaller portable fallback, not the full helper/critic archive. Installation and actual tool capabilities remain unconfirmed.

## Current session checkpoint
The owner reports Claude is actively working. Do not interrupt the current run to install Workshop. After it finishes, capture the result and checkpoint, inspect any changes, install the full Workshop, restart Claude, verify SETUP and adapt the Foundation Sprint to the latest evidence. No current-run completion or new game results have been confirmed.

## Foundation sprint checkpoint — latest
Claude report: full Workshop loaded; baseline 96 tests, now 97/97, clean Luau checks across 39 files. Development founding validation, HUD scaling and failed-load save protection changed in code; uncommitted. Studio has no place loaded. Rebuilt build/PocketProvinces.rbxlx. Multi-client, live persistence, sound and visual verification remain open. Session lock absent. Bot balance matrix completed: 30 seeds per row, baseline neutral exhaustion 58s, 6s claim trial 86s; default 8-player threshold wins 0/30, 40% threshold 3/30. No balance values changed. Next: load rebuilt place, run Studio checks, review local commit and lock proposal, private persistence only after separate approval, then art benchmark. Reported results, not independently verified.
Owner has received a proposed approval message, not yet confirmed as sent. Do not treat any commit, session-lock implementation or publishing approval as completed. Do not expose private paths or raw session logs.
