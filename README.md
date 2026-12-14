# Chess post-mortem

**Chess post-mortem** reviews your chess.com games, all in a single HTML page. It has two views:

- **Game review.** Give it one game, as a chess.com link, a screenshot or the moves. It replays the moves on a board, grades every move with Stockfish, explains what went wrong, shows the best move, guesses your rating and builds a study plan.
- **Player view.** Give it a chess.com username. It lists your recent games, reports the patterns across them and builds a tree of the openings you play, showing what top players do in each position. It also finds the mistakes you keep making and compares you with any opponent.

The page opens empty. Nothing is fetched or graded, and the engine isn't downloaded, until you ask.

**Live page:** https://lewisjisaac.github.io/chess-post-mortem/

![The review screen: board with arrows for the best move and the punishing reply, a graded move card and the move list with times](docs/screenshots/review.png)

---

## Contents

- [Features at a glance](#features-at-a-glance)
- **Game review**
  - [Getting a game in](#getting-a-game-in)
  - [Reviewing the game](#reviewing-the-game)
  - [Your rating guess](#your-rating-guess)
  - [Move quality and time](#move-quality-and-time)
  - [What to study next](#what-to-study-next)
  - [Coach's read](#coachs-read)
- **Player view**
  - [Your games](#your-games)
  - [Player report](#player-report)
  - [Opening tree](#opening-tree)
  - [Recurring mistakes](#recurring-mistakes)
  - [Head to head](#head-to-head)
- **Using it**
  - [Phone and dark mode](#phone-and-dark-mode)
  - [Controls](#controls)
- **How it works**
  - [How the grading works](#how-the-grading-works)
  - [How the rating guess works](#how-the-rating-guess-works)
  - [How the study plan is built](#how-the-study-plan-is-built)
  - [Running it yourself](#running-it-yourself)
  - [Where each feature works](#where-each-feature-works)
  - [Privacy](#privacy)
  - [Limitations](#limitations)
  - [Credits and licences](#credits-and-licences)

---

## Features at a glance

**Game review**

| Feature | What you get |
| --- | --- |
| Import | Paste a chess.com game link or a move-list screenshot, or type or paste moves or a PGN |
| Replay | Step through the game with buttons, the keyboard, the mouse wheel or a swipe |
| Grading | Every move graded from Book and Best down to Blunder, with a plain-English reason |
| Best move | Blue arrow for the engine's move, red arrow for the reply that punishes yours |
| Engine lines | Step through the engine's best line on the board, then jump back to the game |
| Rating guess | An estimated rating with a likely range, plus accuracy overall and by phase |
| Breakdown | Move-quality counts for both sides, the opening and where theory ended, and time per move |
| Study plan | Openings to learn and skills to train, each linked to moves in your game and to free puzzles |
| Coach | A short written report and per-move explanations from Claude (on claude.ai only) |

**Player view** (web version only)

| Feature | What you get |
| --- | --- |
| Your games | Enter a chess.com username to see a profile card and your recent games, then pick one to review |
| Player report | Patterns across all your recent games: rating over time, results, how games end, openings, opponents, tilt, clock habits and accuracy |
| Opening tree | Step through the moves you actually play, with your score after each one and the games behind it |
| Top players | See what chess.com's top players play from any position in your tree |
| Recurring mistakes | Stockfish checks your last 10 to 30 games and ranks the kinds of mistakes you keep making |
| Head to head | Your record against any player, ratings side by side, and the openings you both play |

---

## Getting a game in

The page opens on an empty start screen. The import bar sits at the top, on the orange pattern. On the web version it leads with game links; on claude.ai it leads with screenshots.

![The empty start screen with the import bar and a summary of what you get](docs/screenshots/start.png)

### From a chess.com game link

On chess.com, open a finished game and copy its address from the browser bar, or press **Share** and copy the link. Then paste it anywhere on the page (Cmd+V or Ctrl+V), or press **Paste a link**.

chess.com's public API can't fetch a single game from its link. It only publishes each player's finished games, month by month. So the first time, the page asks for your chess.com username. It then searches your archive from the newest month back until it finds the game. Your username is remembered in this browser, so after that a pasted link loads straight away.

![The link form with a game link and a username](docs/screenshots/link.png)

A game loaded from a link brings in:

- the moves
- both players' names and ratings
- the result, the time control and the date
- the time you spent on every move, worked out from chess.com's clock times

It also marks which side you played, so the rating guess and study plan are about you.

The page tells you what went wrong if:

- no chess.com player has that username
- the game isn't in that player's archive (for example another player's game, or one that finished a minute ago)
- the game is Chess960 or another variant
- chess.com can't be reached or is busy

These link forms work: `chess.com/game/live/<id>`, `chess.com/game/daily/<id>`, `chess.com/game/<id>`, `chess.com/analysis/game/live/<id>` and the older `chess.com/live/game/<id>`.

> Links only work on the GitHub Pages version, or when you run the page yourself. Pages on claude.ai can't contact other websites, so there the page explains this and links to the web version. Use a screenshot on claude.ai instead.

### From a chess.com screenshot

Take a screenshot of the move list on chess.com. Then paste it anywhere on the page (Cmd+V or Ctrl+V), drop it on the import bar, or press **Choose image**.

Claude reads the move list, including chess.com's piece icons, the move times and the result. The page then checks every move for legality:

- It quietly fixes small misreads when only one legal move fits, for example a wrong piece icon or a missing `x`.
- If a move is still illegal, Claude looks at the screenshot again with the list of legal moves for that position.
- If that still fails, the move box opens at the problem move and shows the legal options, so you can correct it by hand.

If Claude isn't available, the page tells you which case applies. If the page isn't running inside Claude (for example on GitHub Pages), screenshots can't be read at all. If it is running inside Claude but Claude doesn't answer within 90 seconds, it asks you to reload and try again. Either way the move box opens so you can paste the moves instead.

Once the moves are in, Stockfish grades the game in your browser, with live progress. Press **Stop** to pause and **Resume analysis** to carry on.

![Progress bar while the engine grades each position](docs/screenshots/analysing.png)

> Screenshot reading needs Claude, so it only works when the page is opened as a Claude artifact on claude.ai. See [Where each feature works](#where-each-feature-works).

### From moves or a PGN

Press **Type or paste moves** and paste a full PGN or a plain move list such as `1. e4 e5 2. Nf3 Nf6`. Player names, ratings and the result are read from the PGN headers, and move times from chess.com's clock tags. Comments and variations are ignored. Castling with zeros (`0-0`) and figurine notation (with piece symbols) also work. If your remembered username matches one of the players, that side is marked as you.

You can also paste a PGN or move list anywhere on the page, and the move box opens with it filled in.

If a move is illegal, you see exactly which one, and what was legal in that position:

![The move box flagging an illegal move and listing the legal moves](docs/screenshots/import-fix.png)

### Engine strength

The **Engine** menu sets how hard Stockfish searches each position:

| Setting | Search depth | Time cap per position | Typical game |
| --- | --- | --- | --- |
| Fast | 14 | 1 second | About 15 seconds |
| Standard (default) | 18 | 3 seconds | About 30 to 40 seconds |
| Deep | 22 | 8 seconds | A few minutes |

Changing the setting re-grades the current game.

---

## Reviewing the game

![The review screen](docs/screenshots/review.png)

**Board.** The last move is highlighted, and the moved piece carries a badge with its grade. When a move isn't the engine's choice, a **blue arrow** shows the best move. When it's an inaccuracy, mistake or blunder, a **red arrow** shows the opponent's strongest reply. The bar on the left is the engine's evaluation, and the player strips show accuracy and any material lead.

**Move card.** Each move shows:

- its grade and whose move it was
- the evaluation before and after, from White's side
- a plain-English explanation, such as *"After 17...Nxc2, your opponent wins your rook on a1, and you only get a knight back. Better was 17.Nxd2."*
- the engine's best line as buttons you can step through
- a link that opens the position in the Lichess analysis board

The explanations come from the engine lines. The page checks for:

- forced mates allowed or missed
- forks
- pieces left hanging
- material lost a few moves later
- material wins that you missed
- winning positions that slipped
- missed chances to punish an opponent's error

**Move list.** Moves use piece icons like chess.com. Grades show as coloured dots, or as `?!`, `?` and `??` for errors. Move times are drawn as small bars when they're available.

**Evaluation graph.** The strip under the move list charts the evaluation over the whole game. Inaccuracies, mistakes and blunders are marked as dots, and you can click anywhere on the graph to jump to that move.

### Engine lines

Click any move in the best line to play it out on the board. The banner shows where you are, and **Back to game** (or Escape) returns you to the game.

![Stepping through the engine's best line instead of 17.Bxd2](docs/screenshots/engine-line.png)

### Game summary

At the start position, the card lists your costliest moves as shortcuts:

![Game summary card with key moments](docs/screenshots/summary.png)

---

## Your rating guess

![Rating guess, accuracy for both players and accuracy by phase](docs/screenshots/rating.png)

Use **I played White / I played Black** to say which side you were. The board flips so your side is at the bottom, and the rating guess, study plan and explanations all switch to your point of view.

The panel shows:

- an estimated rating, with a likely range
- what it's based on: your accuracy, average centipawn loss, and how many blunders and mistakes you made
- accuracy and a standalone rating estimate for both players
- your accuracy in the opening, middlegame and endgame
- the real chess.com ratings, when the link, PGN or screenshot includes them

---

## Move quality and time

![Move-quality counts for both players, the opening card and time per move](docs/screenshots/breakdown.png)

**Move quality** counts every grade for both players side by side.

**The opening card** names the opening (158 named lines from the main openings) and its ECO code. It says who left known theory, and on which move. It also gives a short note on the opening's key ideas and traps, with a link to explore the position on Lichess.

**Time per move** charts your thinking time per move, coloured by grade, when move times are known (from a game link, a chess.com PGN, or a screenshot that shows them). It points out your longest think and any errors made in under 3 seconds. Without times, this section lists the moves where the game turned instead.

---

## What to study next

![Openings to study and skills to train, with evidence from the game](docs/screenshots/study.png)

**Openings to study**

- the opening you played, with its main ideas and where theory ended
- two openings to add to your repertoire, chosen from your side and first moves (for example the Italian Game and the Alapin Sicilian if you play 1.e4 as White)

**Skills to train.** Up to five priorities, ranked by how much each cost you in this game. Each card has:

- the reason, in plain language
- how to practise
- buttons for the moves from your game that point to it
- a link to a matching free Lichess puzzle theme or practice section, where there is one

---

## Coach's read

On claude.ai, Claude writes a short report from the engine review:

- a one-line verdict on the game
- the story of the game
- two to four key moments (click one to jump to that move)
- study items tied to the game
- advice on the opening

It is told to use only the lines in the engine data. It runs on its own after a screenshot import, or press **Write my coach report**. Each move card also has an **Explain with Claude** button for a fuller explanation of that move.

---

## Your games

The **Player** view lists a chess.com player's finished games, so you can pick one to review without copying a link. Switch to it with **Game / Player** at the top, or press **Pick from your games** on the start screen.

Enter a username, choose a period (this month, 3, 6 or 12 months) and press **Load games**. The page reads that player's monthly archives from chess.com, newest first, with progress as it goes. Each game shows:

- the result, as W, L or D
- the colour you played, your opponent and their rating
- the opening, as chess.com names it
- how it ended, for example *Won on time* or *Lost by resignation*
- the time control and the date

At the top, a profile card shows the player's avatar, any title, their country and when they joined. Below it are their current and best ratings for rapid, blitz, bullet and daily, their highest puzzle rating and their best Puzzle Rush score, with a link to the chess.com profile.

Filter by time control (bullet, blitz, rapid or daily) and press **Show more** for older games. Click a game to review it on the board, with names, ratings and move times filled in. Your side is marked as you. Chess960 and other variants are left out.

![The Player view listing recent games with results, openings and how each one ended](docs/screenshots/player-games.png)

> Screenshots of the Player view use sample data, not a real chess.com account. Like game links, the Player view only works on the web version, not on claude.ai.

---

## Player report

The **Report** tab in the Player view looks across every loaded game, without running the engine, so it appears straight away. The time control filter applies here too.

It opens with up to five **key findings**, the strongest patterns in your games, each marked as a strength or something to work on. From the sample data in the screenshot:

- *Against lower-rated players you score 42%, below the 67% your ratings predict.*
- *Your best opening is the Italian Game as White: you score 62% in 29 games.*
- *36% of your bullet losses are on time.*

A finding only appears when there are enough games behind it (usually 6 to 10) and the gap is large (usually 10 points or more). Below the findings:

| Card | What it shows |
| --- | --- |
| Rating over time | Your rating after each game, one line per time control. Hover for the ratings on a date, or open the table view |
| Results | Won, drawn and lost, overall, by colour and by time control, with your score (a win counts 1, a draw a half) |
| How games end | How you win and how you lose (checkmate, resignation, time, abandonment), and how long your losses last |
| Your openings | Your score in the openings you play most as White and as Black, named by chess.com |
| Opponents | Your score against higher, similar and lower-rated players, against what the rating gap predicts, plus the players you meet most |
| When you play best | Your score after a win, after a loss and after two losses, late at night against other times, and early against late in a session |
| Clock | From chess.com's clock times: how often you get low on time, your score when you do, and how much clock your first 10 moves take |
| Accuracy | chess.com's own accuracy, from games you reviewed there, overall, in wins and losses, and by month |

![The player report: key findings, rating chart and the cards below](docs/screenshots/player-report.png)

---

## Opening tree

The **Openings** tab turns your loaded games into a tree of the moves you actually play. Choose **As White** or **As Black**, then click a move to go deeper.

At each position you see:

- the board, with the last move highlighted and the opening name where it's a known line
- how many of your games reached it, and your score from there
- every move played next, most common first, with the number of games, a won, drawn and lost bar, and your score. These are *Your moves here* on your turn and *Their replies* on your opponent's
- the most recent games that went through it. Clicking one opens the review at that exact move

Use the trail of moves at the top, or **Back**, to step back out. **Open in Lichess** opens the position on the Lichess analysis board. The tree follows each game for its first 12 moves and respects the time control filter.

![The opening tree as Black after 1.e4 c5, with White's replies and your score after each](docs/screenshots/player-openings.png)

### How top players continue

Under your own moves, **Top rapid players** shows what chess.com's best players play from the same position. Press **Load top players' games** once. The page reads the rapid leaderboard, then this month's games of the top four players (and last month's too, if they've played fewer than 40 games this month). It keeps them for the rest of the visit.

At each position it lists their next moves, with the number of games, a won, drawn and lost bar and the score for the side to move, plus three example games that open on chess.com. Their moves are clickable too, so you can follow a top player's line beyond where your own games stop. With the time control filter on **Daily** it uses the daily leaderboard instead.

Rapid is used rather than blitz or bullet because the top blitz and bullet players can play thousands of games a month, which would mean downloading tens of megabytes.

![Top rapid players' replies to 1.e4 c5, with example games](docs/screenshots/player-top.png)

---

## Recurring mistakes

The **Mistakes** tab runs Stockfish over your most recent 10, 20 or 30 games (for the chosen time control) and adds up what goes wrong. Press **Scan my games**. The check runs in your browser at a quick depth of 10, so it takes about 10 to 20 seconds a game, with progress shown as it goes. Results fill in as each game finishes.

You get:

- **Summary tiles:** games checked, average accuracy, and blunders, mistakes and inaccuracies per game.
- **What keeps costing you:** up to five priorities, ranked the same way as the single-game study plan (blunders count 3, mistakes 2, inaccuracies 1). Examples are hanging pieces, forks, missed tactics, not converting a winning position, endgame errors, fast moves that were mistakes, early queen moves, late castling and undeveloped pieces. Each card says how many games it showed up in, how to practise, and links to a matching Lichess puzzle theme. Up to three example moves open the full review at that exact move.
- **Accuracy by phase:** your average move accuracy in the opening, middlegame and endgame.

The engine is shared with the game review, so opening a game pauses the scan. Come back and press **Resume the scan** to carry on: finished games are kept for the visit. Grades at depth 10 are a little rougher than a full review at the Standard setting.

![Recurring mistakes after checking 10 games: summary tiles, ranked priorities with example moves, and accuracy by phase](docs/screenshots/player-mistakes.png)

> The sample games in these screenshots are random moves after the opening, which is why the mistake counts are so high.

---

## Head to head

The **Head to head** tab compares you with another chess.com player. Type a username and press **Compare**, or pick one of the **Most played** chips, which list the opponents you've met most often in the loaded games. The page reads their games for the same period, plus their profile and stats.

| Card | What it shows |
| --- | --- |
| Your record against them | Won, drawn and lost overall, by your colour and by time control, with your latest games against them (click one to review it) |
| Ratings | Both players' current and best ratings for rapid, blitz, bullet and daily |
| Openings you both play | Openings you both play with the same colour, with each player's games and score in them |
| What they play | Their most played openings as White and as Black, with their score in each |

The time control filter applies to all of it.

![Head to head with a regular opponent: record, ratings, shared openings and what they play](docs/screenshots/player-h2h.png)

---

## Phone and dark mode

The layout works down to phone width, and the page follows your system's light or dark setting. On a phone, swipe across the board or tap its right or left half to step through the moves.

![The review on a phone, in light and dark mode](docs/screenshots/mobile.png)

The Player view works on a phone too. The tabs scroll sideways, bar labels sit above their bars, and the rating tiles drop to three across.

![The player report on a phone, in light and dark mode](docs/screenshots/player-mobile.png)

---

## Controls

| Action | How |
| --- | --- |
| Next or previous move | Right or left arrow key, the arrow buttons, the mouse wheel over the board, a swipe, or a tap on the board's right or left half |
| First or last move | Home or End, or the first and last buttons |
| Jump to a move | Click it in the move list, the graph, the time chart, a key moment or a study card |
| Play through | The play button (one move per second) |
| Flip the board | The flip button or the F key |
| Step through an engine line | Click a move in the best line, then use the arrow keys. Escape returns to the game |
| Copy the game | **Copy PGN** |

---

## How the grading works

Stockfish evaluates every position in the game. Each evaluation is turned into a winning chance for the player to move, using the same curve as Lichess:

```
win% = 50 + 50 * (2 / (1 + exp(-0.00368208 * centipawns)) - 1)
```

A move's grade depends on how much winning chance the player lost by playing it rather than the engine's move:

| Grade | Rule |
| --- | --- |
| Forced | The only legal move |
| Book | Still inside a known opening line, and lost less than 5% |
| Best | The engine's top move, or lost less than 0.6% |
| Excellent | Lost less than 2.5% |
| Good | Lost less than 5% |
| Inaccuracy | Lost 5% to 10% |
| Mistake | Lost 10% to 20% |
| Blunder | Lost 20% or more |

Because it uses winning chances rather than raw centipawns, dropping from +15 to +8 in a won position barely counts. Throwing away a level position counts a lot.

**Accuracy** per move uses the Lichess formula, `103.1668 * exp(-0.04354 * loss) - 3.1669 + 1`, capped between 0 and 100. Game accuracy is the average of the arithmetic and harmonic means of those per-move scores, so a few big blunders pull it down more than a plain average would.

**Opening detection** matches the actual position after each move against 158 named opening lines, so transpositions are recognised.

---

## How the rating guess works

1. **Average centipawn loss (ACPL).** Evaluations are capped at plus or minus 10 pawns, so lost-anyway positions don't skew the result. The page averages how many centipawns each of your moves gave away.
2. **ACPL to rating.** That average maps to a rating along a curve. For example, an ACPL of 25 is about 2250, 50 is about 1650, 92 is about 1050 and 135 is about 650.
3. **Opponent adjustment.** Online pairings match similar ratings, so the final guess is 70% your estimate and 30% your opponent's, rounded to the nearest 50.
4. **Range.** The range widens for shorter games: plus or minus (125 + 1500 / your number of moves).

Each side needs at least 6 moves for a rating guess. Treat it as a rough guide from one game, not a real rating.

---

## How the study plan is built

Each inaccuracy, mistake and blunder gets tags from the explanation logic:

- hanging piece
- fork
- material lost
- missed tactic
- missed mate
- mate allowed
- winning position slipped
- missed punishment
- a general positional error, when none of the above fits

Errors made in the endgame are tagged as endgame. Tags are weighted by severity (blunder 3, mistake 2, inaccuracy 1). On top of that, the page checks a few habits:

- **Early queen moves:** two or more queen moves in your first 8 moves.
- **Castling:** none by move 12, in a game of 15 moves or more.
- **Development:** two or more minor pieces still on their starting squares after 10 moves.
- **Time trouble:** errors made in under 3 seconds, when move times are known.

The five highest-weighted topics become the **Skills to train** cards, each listing the moves that triggered it.

---

## Running it yourself

There's no build step. The whole app is `index.html`.

```bash
git clone https://github.com/LewisJIsaac/chess-post-mortem.git
cd chess-post-mortem
python3 -m http.server 8000
# open http://localhost:8000
```

Serve it over HTTP rather than opening the file directly: browsers block Web Workers from `file://` pages, and the engine needs a Web Worker.

### What's inside

| Part | Detail |
| --- | --- |
| Engine | Stockfish 18, the single-file JavaScript build of [stockfish.js](https://github.com/nmrugg/stockfish.js) (`stockfish@18.0.8`), loaded from unpkg into a Web Worker. About 10 MB on first load, then cached by the browser |
| Chess rules | [chess.js](https://github.com/jhlywa/chess.js) 0.10.3 from cdnjs, for move legality, notation and positions |
| Pieces | The maestro set from Lichess, embedded unchanged as data URIs |
| Fonts | Fraunces (headings), Geist and Geist Mono from Google Fonts |
| Charts | Drawn by the page in SVG and HTML, no chart library. Colours were checked for colour-blind safety in light and dark mode |
| Storage | Games are not saved: every visit starts empty. Only the engine setting (`debrief.depth`) and your chess.com username (`debrief.user`) are remembered, in the browser's local storage |
| chess.com data | chess.com's [Published-Data API](https://www.chess.com/news/view/published-data-api) (`api.chess.com`), called from your browser for game links and the Player view. Requests are made one at a time and retried up to three times. If chess.com doesn't allow a normal request from the page, it falls back to the API's documented JSONP mode (`?callback=`) |

---

## Where each feature works

The page runs in two places: on GitHub Pages (or your own computer), and as a Claude artifact on claude.ai. Pages on claude.ai can't contact other websites, so anything that reads from chess.com needs the web version. Anything that asks Claude needs claude.ai.

| Feature | claude.ai artifact | GitHub Pages or local |
| --- | --- | --- |
| Type or paste moves or a PGN | Yes | Yes |
| Engine grading, best moves, explanations | Yes | Yes |
| Rating guess, breakdown, study plan | Yes | Yes |
| Load a chess.com game link | No | Yes |
| Player view: games list and profile card | No | Yes |
| Player view: report and opening tree | No | Yes |
| Player view: top players, recurring mistakes and head to head | No | Yes |
| Read a chess.com screenshot | Yes | No |
| Coach's read | Yes | No |
| Explain with Claude | Yes | No |

On the web version, the import bar leads with game links, the screenshot button is hidden, and the **Game / Player** switch appears in the header. On claude.ai it's the other way round. Screenshots lead, the switch is hidden, and pasting a game link explains that links need the web version.

---

## Privacy

- **Nothing is saved.** Games, reviews and Player view data stay in the open tab and are gone when you reload or close it. Local storage keeps only the engine setting (`debrief.depth`) and the last chess.com username you used (`debrief.user`).
- **chess.com.** Game links and the Player view send the usernames you enter (yours, and anyone you compare with) to chess.com's public API at `api.chess.com`. They read public data from it: game archives, profiles, stats and, if you ask for top players, the leaderboard. Nothing is sent to chess.com otherwise, and you never sign in.
- **Claude.** On claude.ai, a screenshot you paste and the engine review are sent to Claude, to read the moves and write the coach's report.
- **Everything else runs in your browser.** Stockfish grades positions locally. The page loads its scripts from unpkg and cdnjs, and its fonts from Google Fonts.

---

## Limitations

- Reviews are not saved. Reloading or closing the page clears the game, so use **Copy PGN** if you want to come back to it.
- The rating guess comes from a single game and depends on the engine's time per position. Expect it to move by around 100 points between runs.
- Grades near the boundaries (for example Good versus Inaccuracy) can change between runs for the same reason.
- The explanations are rule-based summaries of the engine lines. They name concrete things such as forks, hanging pieces, lost material and missed wins, but they don't name every positional idea. Use **Explain with Claude** or the Lichess link to dig deeper.
- Game links need the username of one of the two players, and only finished games appear in chess.com's archive. A long history can take a few seconds to search, as the page reads one month at a time. chess.com sometimes turns away requests from web pages for a while. The page tries each request up to three times, a few seconds apart. If chess.com still says no, the page opens the moves box so you can paste the PGN instead, or you can try the link again a little later.
- The Player view reads chess.com month by month, so long periods for very active players take longer to load. The report needs at least 10 games, and each finding needs enough games behind it, so a short period may show fewer findings.
- Opening names in the Player view come from chess.com, which uses US spelling (for example *Defense*). The game review uses its own opening list.
- The recurring mistakes scan uses a quick engine depth (10), so its grades are a little rougher than a full review. It shares the engine with the game review and pauses while a review runs.
- Top players come from chess.com's rapid (or daily) leaderboard. Only the top four players' recent games are read, to keep downloads small.
- Screenshot reading works best on a clean crop of the chess.com move list. Unusual layouts may need a manual fix in the move box.
- The engine runs on a single thread, so speed depends on your device. It is slower on older phones and in Safari.

---

## Credits and licences

- **Stockfish** via [stockfish.js](https://github.com/nmrugg/stockfish.js) by Nathan Rugg and the Stockfish team, GPLv3. It is loaded at runtime from unpkg and not included in this repository.
- **chess.js** by Jeff Hlywa, BSD 2-Clause, loaded from cdnjs.
- **Chess pieces:** the maestro set by sadsnake1, from [Lichess](https://github.com/lichess-org/lila/blob/master/COPYING.md), [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). They are embedded unchanged in `index.html`, so this site stays non-commercial.
- **Fonts:** Fraunces, Geist and Geist Mono, SIL Open Font License.
- Game links and the Player view use chess.com's public Published-Data API.
- Puzzle and analysis links go to [Lichess](https://lichess.org).

Not affiliated with chess.com, Lichess or the Stockfish project.
