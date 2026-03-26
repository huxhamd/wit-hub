# Product Requirements Document: WitHub

**Version:** 1.1
**Date:** 2026-03-26
**Status:** Draft

---

## Table of Contents

1. [Overview](#1-overview)
2. [Tech Stack](#2-tech-stack)
3. [Theme & Branding](#3-theme--branding)
4. [Players](#4-players)
5. [Room & Lobby](#5-room--lobby)
6. [Page Layout](#6-page-layout)
7. [Game Structure](#7-game-structure)
   - 7.1 [Interstitial Screens](#71-interstitial-screens)
   - 7.2 [Configuration](#72-configuration)
   - 7.3 [Regular Rounds](#73-regular-rounds)
   - 7.4 [Final Round](#74-final-round)
   - 7.5 [Round End Screen](#75-round-end-screen)
   - 7.6 [Sudden Death Tiebreaker](#76-sudden-death-tiebreaker)
   - 7.7 [Game Over Screen](#77-game-over-screen)
   - 7.8 [Leaderboard](#78-leaderboard)
8. [Disconnection & Rejoin](#8-disconnection--rejoin)
9. [Prompt Content](#9-prompt-content)
10. [Audio](#10-audio)
11. [Avatars](#11-avatars)
12. [GitHub-Flavoured Copy](#12-github-flavoured-copy)
13. [Non-Functional Requirements](#13-non-functional-requirements)
14. [Architecture Decisions](#14-architecture-decisions)
15. [Out of Scope](#15-out-of-scope)

---

## 1. Overview

WitHub is a lightweight, browser-based multiplayer party game for remote software developer teams. It is inspired by Quiplash and designed to be played over the internet from work laptops, with no installation and no dedicated host device.

The name is a pun on GitHub. Players join via a single URL, enter a room code, pick an avatar and a name, then play through structured rounds of prompt-answering and peer voting — the goal being to write the funniest answer and earn the most votes.

**Primary audience:** A remote software development team playing together over video call.
**Player count:** 3–10 players per game.
**Tone:** British, dry, safe-for-work, developer-flavoured humour.

---

## 2. Tech Stack

| Layer | Technology |
|---|---|
| Frontend (UI, routing, client state) | SvelteKit with TypeScript |
| Backend (API routes, game logic) | SvelteKit server routes (`+server.ts`) + custom Node.js server entry point |
| Adapter | `@sveltejs/adapter-node` |
| Real-time communication | Socket.io (server and client) |
| Game state | In-memory on the Node.js server process |
| Hosting platform | Azure Container Apps |
| Unit testing | Vitest |
| End-to-end testing | Playwright |

SvelteKit covers both the frontend and the backend. Server-side game logic is written as SvelteKit API routes (`+server.ts` files) and compiled to a standard Node.js server via `@sveltejs/adapter-node`. A thin custom server entry point (`server.js`) creates an HTTP server, passes all HTTP requests to SvelteKit's compiled handler, and attaches a Socket.io server instance to the same port. All game state is held in memory on the Node.js process as a `Map` keyed by room code — no external database is required. Real-time updates (phase transitions, avatar lighting, score updates) are pushed to all connected clients via Socket.io room broadcasts. The application is packaged as a Docker container and deployed to Azure Container Apps.

---

## 3. Theme & Branding

### 3.1 Name & Logo

- Product name: **WitHub**
- Logo: to be designed; a placeholder is acceptable during development

### 3.2 Language & Copy

- All UI copy uses **GitHub-flavoured terminology** (see [Section 12](#12-github-flavoured-copy) for the full glossary)
- **British English spelling** throughout: colour, favourite, humour, behaviour, recognised, etc.
- Tone is dry, understated, and lightly self-aware — consistent with British comedic sensibility
- No crude, offensive, or NSFW content anywhere in the product

### 3.3 Visual Design

- No specific colour palette mandated at this stage
- No dark mode required or in scope
- Primary target is laptop/desktop screens; mobile-friendly layout is a nice-to-have

---

## 4. Players

| Property | Detail |
|---|---|
| Minimum players | 3 |
| Maximum players | 10 |
| Device | Each player uses their own browser on their own device |
| Access | All players access the same URL |

### 4.1 Player Identity

- On joining a room, each player enters a **display name**
- Names must be **unique within a room**; the system rejects duplicates
- Each player selects one **avatar** from a curated set of quirky animal illustrations
- Once an avatar is claimed by any player in a room, it is **unavailable** (visually greyed out) to all other players in that room for the duration of the session

---

## 5. Room & Lobby

### 5.1 Room Creation

- Any player can create a room
- Room creation generates a unique **4-letter room code using letters A–Z only** (e.g. `WXYZ`) — no digits, to avoid ambiguous characters such as `0`/`O` or `1`/`I`
- The room code is displayed prominently so players can share it

### 5.2 Joining

- Players join by navigating to the game URL and entering the room code
- The player then enters their name and selects an avatar before entering the lobby

### 5.3 Lobby State

- The lobby shows all currently connected players with their names and avatars
- Any player can click **"Start Game"** once at least 3 players have joined
- There is no dedicated host role; control is distributed among all players

### 5.4 Game Lifecycle

| Action | Who can trigger | Condition |
|---|---|---|
| Start Game | Any player | ≥ 3 players in lobby |
| Abort Game | Any player | At any point during the game — requires confirmation |
| Play Again | Any player | After game ends |
| Auto-abort | System | All players simultaneously disconnected |

- **Play Again** returns all players to the lobby with the same room code and the same set of players. The previous game's configuration (rounds, prompts per round) is pre-populated. Avatars are retained but any player may swap to a different available avatar before the next game starts. Scores do not persist.
- **Abort** requires a confirmation step to prevent accidental triggering, then immediately terminates the current game, removes the room from in-memory state, and returns all players to the lobby
- **Auto-abort** removes the room from in-memory state immediately; no cleanup of external resources is required

---

## 6. Page Layout

The game uses a **single-page layout** split into two persistent panes. The split direction is responsive to the viewport orientation:

| Viewport | Layout | Shared view | Personal view |
|---|---|---|---|
| Landscape (laptop/desktop — primary) | Left / right split | Left pane (wider) | Right pane (narrower) |
| Portrait (mobile — nice-to-have) | Top / bottom split | Top half | Bottom half |

| Pane | Content |
|---|---|
| Shared view | Current prompt, voting screen, scoreboard, round announcements, results |
| Personal view | Text input, answer submission, voting buttons, waiting messages |

This design means every player's screen functions as both a display and an input device simultaneously. There is no requirement for a separate host/display screen.

---

## 7. Game Structure

### 7.1 Interstitial Screens

WitHub uses four types of interstitial screen to pace the game and build anticipation between phases.

| Interstitial | When | Layout | Character |
|---|---|---|---|
| **Game introduction** | After the lobby, before round 1 | Full screen | Brief welcome screen introducing WitHub, explaining the rules in a sentence or two, and setting the tone. Personal view suppressed. |
| **Round announcement** | Before each regular round | Split | Announces the round number in the shared pane. Personal view shows a large countdown number with GitHub-flavoured copy beneath (e.g. *"Deploying round 2..."*). |
| **Final round announcement** | Before the final round | Full screen | High-drama moment with distinct visual treatment and copy signalling this is the last chance to claw back points. Personal view suppressed. |
| **Sudden death announcement** | Before sudden death, if triggered | Full screen | High-drama moment revealing which players are tied and that sudden death is about to commence. Personal view suppressed. |

Players cannot skip interstitials. Each has a fixed server-assigned `phaseEndTime`. The server advances automatically when the timer expires, exactly as with timed gameplay phases. Clients use `phaseEndTime` to synchronise animations and transitions.

---

### 7.2 Configuration

These settings are configurable before the game starts, with the following defaults:

| Setting | Default | Notes |
|---|---|---|
| Number of rounds | 3 | Excludes the final round |
| Prompts per player per round | 2 | Each player receives this many prompts per round |

The final round (see [Section 7.4](#74-final-round)) is always appended after the configured regular rounds. Configuration UI is accessible in the lobby before the game starts. Any player may adjust settings; if two players change settings simultaneously, **last write wins**.

---

### 7.3 Regular Rounds

Each regular round consists of a **Submit Phase** followed by a **Vote Phase** for each prompt pair.

#### 7.3.1 Prompt Assignment

- Each prompt is assigned to exactly **2 players**, who both answer it independently
- Pairs are assigned **randomly** each round; the same two players may be paired more than once within a round
- With an **odd number of players**, the player currently in **last place** on the leaderboard is paired against a **fallback commit** rather than a human opponent — the fallback commit is presented anonymously during voting, indistinguishable from a human answer, and only revealed as a fallback commit on the results screen (creating a moment of surprise for players who voted for it)
  - If multiple players are tied for last place, one is selected randomly
- No prompt is shown more than once within the same game session (deduplication is enforced by the game engine)

#### 7.3.2 Submit Phase

- Duration: **90 seconds**
- The **shared view** displays a countdown timer and all player avatars — all avatars start greyed out and light up as each player submits their answer, building tension without revealing any prompt or answer content
- Every player is assigned their own prompt(s) for the round and answers simultaneously — there are no spectators during the submit phase
- Each player sees their assigned prompt and a text input in the personal view
- Once a player submits their answer, the personal view switches to a **waiting state**: a GitHub-flavoured message (e.g. *"Answer pushed. Waiting for commits..."*) is displayed
- A **fallback commit** is assigned to each player at the start of the phase and can be revealed and optionally used via the Hidden → Reveal → Use mechanic (see [Section 9.2](#92-fallback-commits))
- If a player does not submit before the timer expires, their assigned fallback commit is substituted for their response automatically
- Timer audio behaviour:
  - Subtle ticking sound plays throughout
  - Escalating urgency sound plays in the **final 10 seconds**
  - A distinct "time's up" sound plays when the timer reaches zero

#### 7.3.3 Vote Phase

After all prompts in a round are submitted, each prompt is presented one at a time to all players for voting.

**Display:**
- Both answers are shown **simultaneously and anonymously** — no player names are revealed during voting
- The prompt is shown in the shared view
- As each eligible player submits their vote, their **avatar lights up** in the shared view (from greyed out) — indicating they have voted without revealing which answer they chose
- Once the voting timer expires or all eligible votes are in, all player avatars are revealed **simultaneously** on the side of the answer they voted for — votes are not shown in real-time to prevent players being swayed by others
- Player names and final vote counts are revealed at the same point

**Voting eligibility:**

| Player status | Behaviour |
|---|---|
| Did not answer this prompt | Sees voting buttons; must vote within 10 seconds |
| Answered this prompt | Cannot vote; sees a waiting screen |

- Voting timer: **10 seconds** per prompt
- If a player does not vote before the timer expires, their vote is excluded from scoring
- If **no eligible voters submit a vote**, neither answerer receives points for that prompt

#### 7.3.4 Scoring

Points are awarded per prompt after each vote phase:

| Outcome | Points |
|---|---|
| Base split | 1,000 points divided proportionally by vote share |
| Unanimous bonus | +250 points to the answer that received 100% of votes |

**Proportional split example:**

> 3 votes for Answer A, 1 vote for Answer B → Answer A earns 750 pts, Answer B earns 250 pts.

Points are cumulative across all rounds within a single game session. There is no cross-session persistence.

#### 7.3.5 Results Screen

Shown after voting closes on each individual prompt, before moving to the next prompt.

- Reveals the **authors** of each answer (names and avatars shown alongside their response)
- Where one answer was a fallback commit competing as the odd-player-out opponent, it is **revealed as a fallback commit** at this point — labelled clearly (e.g. *"[Fallback commit]"*) for the comedic payoff
- Displays the **vote breakdown** and **points awarded** to each player for that prompt
- Displayed in the shared view; no player interaction required
- Advances automatically via server timer

---

### 7.4 Final Round

The final round is announced dramatically before it begins (e.g. a full-screen transition with appropriate copy).

**Differences from regular rounds:**

| Property | Regular Round | Final Round |
|---|---|---|
| Prompt assignment | 2 players per prompt | All players answer the same single prompt |
| Voting eligibility | Players who did not answer | All players (cannot vote for own answer) |
| Answer display | Two answers shown side by side | All answers shown simultaneously as a card layout |
| Voting | Sequential per prompt | Simultaneous across all answers |
| Vote per player | One vote | One vote (pick your favourite) |
| Scoring model | 1,000pt proportional split between 2 answers | Per-vote fixed points (see below) |

**Final round voting:**

- All answers are displayed simultaneously in a **card layout** in the shared view, shown **anonymously** (no author names) until voting closes
- Each player sees the same cards in the shared view and a **scrollable selectable list** in the personal view, with their own answer greyed out and unselectable
- Each player casts **one vote** for their favourite answer
- As each vote is submitted, the voting player's **avatar appears on the corresponding card** in real-time, building tension as votes accumulate
- Voting closes when the **20-second timer expires** or all eligible votes are in, whichever comes first
- On close, **author names and avatars are revealed** on each card alongside vote counts and points awarded

**Final round scoring:**

The proportional split does not apply in the final round, as splitting a fixed pool across potentially 10 answers would dilute points to an anticlimactic level. Instead, each vote is worth a fixed amount:

| Outcome | Points |
|---|---|
| Each vote received | **500 points** (250pt base × 2× final round multiplier) |
| Unanimous bonus | **+500 points** (250pt base × 2× final round multiplier) |

**Example:** in a 10-player game, a player who receives all 9 votes earns 9 × 500 + 500 = **5,000 points** — enough to dramatically overturn the leaderboard.

The final round prompt is selected **at random from the remaining unused prompt pool**.

---

### 7.5 Round End Screen

Shown after all prompts in a regular round have been played through.

- Displays a **full leaderboard snapshot** — all players ranked by current score with names, avatars, and scores
- Shown in the shared view; no player interaction required
- Advances automatically via server timer into the next round announcement

---

### 7.6 Sudden Death Tiebreaker

Triggered automatically if two or more players are **tied on total score** at the end of the final round.

- Only the tied players answer a single prompt, selected **at random from the remaining unused prompt pool**
- All non-tied players vote
- Voting uses the **card layout** regardless of how many players are tied — consistent with the final round and avoids conditional UI logic
- Standard scoring rules apply (no multiplier)
- If players remain tied after sudden death, **victory is shared** between them — no further tiebreaker is played

---

### 7.7 Game Over Screen

Shown after the final scores are settled (post final round, or post sudden death if triggered).

- Displays the **final standings** — all players ranked by total score with names and avatars
- Prominently announces the **winner** (or joint winners in the event of a shared victory)
- Shown in the shared view
- Presents the **"Re-fork this game"** and **"Delete branch (abort game)"** options to players

---

### 7.8 Leaderboard

- A live leaderboard is shown in the shared (top) view throughout the game
- Updated after each vote phase completes
- Displays player name, avatar, and current score
- Visible to all players at all times during the game
- Single-session only; not persisted after the game ends

---

## 8. Disconnection & Rejoin

### 8.1 Mid-Game Disconnection

Socket.io automatically detects when a client's connection drops. The server updates the player's connected status in the in-memory room state and proceeds accordingly:

| Phase | Behaviour when player disconnects |
|---|---|
| Submit Phase | Fallback commit is used for that player's prompt |
| Vote Phase | That player's vote is excluded from scoring |

### 8.2 Rejoin

- A disconnected player may rejoin at any time **within the same server session** using the **same room code** and **same name**
- On rejoin, Socket.io re-subscribes the client to the room channel; the server immediately emits the current game state to the reconnecting socket
- The automated fallback (fallback commit or excluded vote) will already have been applied; the player resumes participation from the next applicable moment
- The rejoining client receives `phaseEndTime` in the emitted state and immediately calculates the correct remaining time — no special reconnection logic is required on the client

**Note on container restarts:** because state is held in memory, a container restart clears all active rooms. Players cannot rejoin a game after a restart. This is an accepted trade-off; sessions are short-lived and restart events during an active game are rare in a properly configured container environment.

### 8.3 Full Disconnection

- If **all players disconnect simultaneously**, the server detects zero connected sockets in the room, cancels any pending `setTimeout` for phase advancement, and removes the room from in-memory state
- No external cleanup is required

---

## 9. Prompt Content

| Property | Detail |
|---|---|
| Total pool size | ~200 prompts, hardcoded at development time |
| Difficulty tiers | None — single flat pool |
| Deduplication | Enforced per game session; no prompt repeats within a session |
| Player submission | Not supported; players cannot add prompts |

### 9.1 Content Tone

- Mix of general British humour and occasional software development references
- British spelling, British cultural references, dry wit
- Safe-for-work; no NSFW, offensive, or exclusionary content
- Prompts should be open-ended enough to invite creative, funny answers from any player regardless of technical background

### 9.2 Fallback Commits

Fallback commits are pre-written fallback responses used in three situations:

| Situation | Behaviour |
|---|---|
| Player reveals and uses a fallback commit | The fallback commit populates the player's text input; they may edit or submit it as-is |
| Player does not submit before the timer expires | A random fallback commit is substituted for their response automatically |
| Odd-player-out (odd number of players) | The last-place player competes against a randomly selected fallback commit |

Each player is assigned a fallback commit for their prompt at the **start of the submit phase** — before they interact with it. This ensures the answer is consistent if they reveal it at any point during the phase.

**In-game mechanic (Hidden → Reveal → Use):**

1. A *"Reveal fallback commit"* button is shown alongside the text input from the start of the submit phase — the answer itself is hidden
2. The player clicks the button; their assigned fallback commit is revealed and the button changes to *"Use fallback commit"*
3. The player clicks use; the fallback commit populates the text input, which they may edit or submit as-is

Fallback commits used via this mechanic are **anonymous** — no indicator is shown to other players during voting or the results reveal.

**Pool size:** ~20–30 answers, hardcoded at development time alongside the prompt pool. No mechanism for players or administrators to add or modify fallback commits.

**Tone:** Fallback commits are deliberately absurd, context-free, dev-flavoured non-answers. They should be obviously not written by a real player, yet funny enough to occasionally earn genuine votes when competing as the odd-player-out opponent. Examples:

- *"It depends."*
- *"Works on my machine."*
- *"I'll fix it in the next sprint."*
- *"undefined"*
- *"Have you tried turning it off and on again?"*
- *"That's a known issue."*
- *"It's not a bug, it's a feature."*
- *"Just use jQuery."*
- *"Stack Overflow said no."*

Fallback commits are selected randomly and may repeat across a session (unlike prompts, they are not deduplicated).

---

## 10. Audio

| Sound | Trigger | Notes |
|---|---|---|
| Lobby music | Plays in the lobby while players wait | Subtle, quiet "elevator" style; loops continuously |
| Submit phase music | Plays during the prompt submission phase | Whimsical/funky; loops for the duration of the phase |
| Vote phase music | Plays during the voting phase | Thematically similar to submit phase music but a distinct track; loops for the duration of the phase |
| Submit phase ticking | During the submit phase countdown | Subtle; not distracting |
| Submit phase urgency | Final 10 seconds of the submit timer | Escalating tension |
| Submit phase time's up | Submit timer reaches zero | Distinct, clearly different from ticking |
| Vote phase ticking | During the vote phase countdown | Subtle; not distracting |
| Vote phase urgency | Final 3 seconds of the vote timer | Louder, more emphatic ticks |
| Vote phase time's up | Vote timer reaches zero | Cuckoo sound |

- Each player controls their own audio independently — the mute/unmute toggle is a **per-player, per-device** setting
- The audio control is available from the **lobby** onwards, before the game starts
- Default state: audio **on**
- No voice-over

---

## 11. Avatars

- A curated set of **quirky animal illustrations** (suggested 15–20; exact count TBD)
- Players select their avatar in the lobby before the game starts
- Each avatar can only be held by **one player per room** at a time
- Claimed avatars are **greyed out** in the selection UI for all other players in the same room
- Avatars persist for the full duration of the session
- Avatars are used throughout the game UI (leaderboard, voting screen, results)

---

## 12. GitHub-Flavoured Copy

The following table maps standard game actions to their WitHub UI equivalents. All other copy should follow the same GitHub-pun style and British English tone.

| Standard phrase | WitHub copy |
|---|---|
| Create room | "Fork a new game" |
| Join room | "Clone this repo (Join room)" |
| Enter room code | "Enter branch name" |
| Submit answer | "Push your answer" |
| Waiting for others to submit | "Waiting for commits..." |
| Vote | "Merge your vote" |
| Results / reveal | "Pull request results" |
| Game over | "Repository closed" |
| Play again | "Re-fork this game" |
| Abort game | "Delete branch (abort game)" |

---

## 13. Non-Functional Requirements

| Requirement | Detail |
|---|---|
| Hosting | Azure Container Apps (single container instance) |
| Authentication | None — no user accounts or login |
| Data persistence | Single game session only; no cross-session storage; no external database |
| State management | All game state held in memory on the Node.js server process; cleared on container restart |
| Real-time updates | All clients receive phase transitions, avatar events, and score updates via Socket.io room broadcasts |
| Scaling | Single container instance; no multi-instance scaling required for target player count (3–10) |
| Offline support | Not required |
| Internet connectivity | Required for all players |
| Browser targets | Modern evergreen browsers (Chrome, Edge, Firefox, Safari); no IE support |
| Mobile support | Nice-to-have; primary target is laptop/desktop |

---

## 14. Architecture Decisions

### 14.1 Server Entry Point — SvelteKit + Socket.io

SvelteKit's `adapter-node` build output exposes a standard `handler` function compatible with Node's `http.IncomingMessage` / `http.ServerResponse` interface. The custom server entry point (`server.js`) wires this together with Socket.io on a single port:

```
HTTP request
  └─► Node.js http.Server
        ├─► Socket.io (WebSocket upgrade requests)
        └─► SvelteKit handler (all other HTTP — page routes, +server.ts API routes)
```

All Socket.io event handlers and game logic live in `server.js` (or modules imported by it). SvelteKit `+server.ts` routes handle HTTP actions (room creation, answer submission, vote submission). Socket.io handles all real-time push from server to clients.

### 14.2 Game Loop — Finite State Machine

The game loop is implemented as a **finite state machine (FSM)**. Each room's state is a plain JavaScript object held in a server-side `Map<roomCode, RoomState>`. Because the server process is persistent, no external store is needed.

State transitions:

```
LOBBY
  → GAME_INTRO
  → ROUND_ANNOUNCE
  → SUBMIT_PHASE
  → VOTE_PHASE
  → RESULTS
  → (repeat SUBMIT_PHASE → VOTE_PHASE → RESULTS per prompt)
  → ROUND_END
  → ROUND_ANNOUNCE (next round)
  → (repeat per configured round)
  → FINAL_ROUND_ANNOUNCE
  → FINAL_ROUND_SUBMIT
  → FINAL_ROUND_VOTE
  → FINAL_ROUND_RESULTS
  → SUDDEN_DEATH_ANNOUNCE (if tied)
  → SUDDEN_DEATH_SUBMIT
  → SUDDEN_DEATH_VOTE
  → SUDDEN_DEATH_RESULTS
  → GAME_OVER
```

At any point the game may also transition to `ABORTED`.

The server is the **sole authority on game progression**. Clients are displays and input devices — they submit data (answers, votes) during a phase but never drive state transitions. The game marches on regardless of client connectivity.

### 14.3 Timers — Server-Authoritative, Client-Rendered

Timers are **server-authoritative** but **client-rendered**, avoiding the need to push per-second ticks via Socket.io.

**How it works:**

1. When any phase begins — including interstitials — the server sets `phaseEndTime` to an absolute UTC timestamp on the room's in-memory state, schedules a `setTimeout` to fire at that moment, and broadcasts the full phase state (including `phaseEndTime`) to all connected clients in the Socket.io room
2. Each client calculates its own local countdown as `phaseEndTime - now` and renders the timer independently
3. When the `setTimeout` fires, the **server advances the FSM state** — no client call is required or expected
4. The server broadcasts the new phase state to all connected clients in the Socket.io room

**On reconnect:** Socket.io re-subscribes the client to the room; the server emits the current state (including `phaseEndTime`) directly to the reconnecting socket. The client calculates the correct remaining time immediately.

**If all clients are disconnected:** the `setTimeout` continues to run in the Node.js event loop. When it fires and no connected sockets are in the room, the server cancels further advancement, transitions to `ABORTED`, and removes the room from the `Map`. If clients reconnect before the timeout fires, they receive the current state on connection and the game proceeds normally.

---

## 15. Out of Scope

The following are explicitly excluded from this version of WitHub:

- Voice chat or video integration
- Custom prompt submission by players during a game
- Cross-session leaderboards or persistent player profiles
- Dark mode
- Offline play or service worker caching
- Native mobile application
- Localisation beyond British English
- Accessibility compliance beyond basic semantic HTML (not a current requirement, but not to be actively broken)
