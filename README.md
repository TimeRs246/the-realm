# The Realm — Bank & Lobby Edition
Upload all five files to the GitHub Pages root. Requires internet for Three.js. Select a character name and a local world in the lobby. You spawn inside the bank. Click a teller booth from nearby to open storage. Click inventory or bank items for transfer quantities. Deposit inventory and set/change a local PIN. Items and equipment persist per character name in this browser. Worlds are local labels, not separate multiplayer servers. PIN is stored locally and is not security. Edit news.js to change announcements. Spawn with ::item 995 1000000 or ::item 1038 1. Original procedural scenery and characters, not actual RuneScape assets. Skills remain placeholders. JavaScript syntax checked; browser gameplay not tested.

World update: right-click trees, doors, booths, NPCs, ground items and new scenery. Spawn a hatchet (1351), tinderbox (590), knife (946), or logs (1511). Right-click logs to burn or fletch; bury bones (526). XP is local and saved with existing bank data. Spellbook has free Greenvale Home Teleport. Lobby button returns to world selection. Worlds remain local previews. Other skills remain unimplemented; scenery is procedural. JavaScript syntax checked, browser testing not performed.

## Foundation update
Upload all six files together to the repository root. items.js contains original SVG icon generation and expanded legacy item definitions. IDs are provisional, not a verified full RS3 database. Mining: right-click copper rocks west of town with a pickaxe. Fishing: right-click fishing spots east of town with a small net. Cooking: right-click raw food near a player-lit fire. Crafting: right-click cowhide. Existing bank, lobby, spawning, teleport and local saves remain. No actual multiplayer, full combat system or complete skill implementation. Browser testing is still required. Original procedural world and character art remain placeholders. No RuneScape cache or client assets are included.

## Lobby upgrade
Edit `lobby.js` for world names and lobby text, `lobby.css` for styling, `news.js` for announcements, and `music.js` for the original synthesized music. Optional `extra` array in REALM_NEWS contains objects with title, message and date. Music starts on Play Now (browser audio policy). Friends are local contacts only; shared friends/clan chat requires a backend. Upload every file including lobby-art.svg. Existing game logic is retained; browser testing is still required.

Character update: characters.js contains original articulated procedural meshes and hand/head/body equipment attachment groups. Not a scanned or rigged external human asset. Browser gameplay not tested.

## Session controls
Return to lobby saves local progress and pauses gameplay. Log out returns to character selection. Play Now resumes the saved position when walkable. Names are local profiles, not authenticated accounts. Do not use real credentials. A VPS and server-side authentication/database are future work.

## Autosave
Inventory, equipment, bank and XP save on gameplay refresh; position saves every 10 seconds, when the tab is hidden, on pagehide and when leaving the game. A save status appears in the sidebar. Storage remains local to this browser and character name; clearing site data removes progress. Dropped items and temporary world objects are not persisted.
