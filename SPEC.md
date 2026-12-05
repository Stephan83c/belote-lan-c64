# BELOTE LAN C64 — networked belote on the C64 (C / cc65) + chat

*English · [Français](SPEC.fr.md)*

**Consolidated specification — version 4**

Commodore 64 Ultimate client  •  Python table server  •  4 seats

*Update of the consolidated version of 27 October 2026. v3: network hardware, protocol, screen, scoring. v4: official rules of classic belote, central mat removed.*

Version 4 — 7 November 2026; last updated: 14 November 2026 (v1.7, see section 13)

Status: functional and protocol specification

C64 network hardware: C64 Ultimate (Ultimate Command Interface, TCP)

*This is a translation of SPEC.fr.md; the two are kept in step. Protocol keywords (JOIN, ENCH, PASSE, COUP...) are French and are not translated: they are what travels on the network. Screen texts are given in English; the client shows them in French, English, German or Spanish (see 2.1). Terms: the **taker** is the player who chooses trumps; **dedans** ("inside") means the taker failed the contract; a **litige** is a tie; **dix de der** is the 10-point bonus for the last trick; **capot** means one team takes all 8 tricks.*

## Contents

0. Changes in versions 3 and 4

1. Overview

2. Game flow

3. Keys

4. Players, seats and bots

5. Belote rules

6. Architecture and server

7. Protocol

8. Interface, colours and sounds

9. Chat

10. Code conventions

11. Decisions

12. To do / open questions

13. Decision history

*Marks: (v3) = changed in version 3; (v4) = changed in version 4.*

## 0. Changes in versions 3 and 4

### Version 4 *(v4)*

| Topic | v4 change | Origin |
|---|---|---|
| Rules | The usual rules of classic belote apply: direction of play, trump obligations, no under-trumping, capot, contract including belote. No declarations (tierce, carré...): only belote-rebelote is announced, automatically. | Decision |
| Direction of play | Play and deal go anticlockwise. P1 becomes EAST and P3 becomes WEST; teams do not change. | Rule |
| In trumps | Going higher is compulsory even when the partner is winning. | Rule |
| Declarations | No combination declarations (tierce, fifty, hundred, four of a kind). Only belote-rebelote exists, announced automatically by the server. | Decision |
| Capot | 252 points for the team that takes all 8 tricks. | Rule |
| Screen | Central mat removed: each card played is shown under its player's name. Log enlarged to 6 lines. | Decision |
| Protocol | CAPOT added. | Completed |
| Settings | Server address typed on the C64; bots at 1 s; name colour per seat in the chat; F1: target score and idle timeout. | Decision |
| End of game | The first team to reach the target (1000 by default) wins; checked at the end of a round. An unclaimed reserve is lost. | Decision |

### Version 3 *(v3)*

| Topic | v3 change | Origin |
|---|---|---|
| Network hardware | C64 Ultimate chosen. Direct TCP connection from the C64 to the server through the Ultimate Command Interface. RS232, SwiftLink and WiFi modem dropped. | Decision |
| Transport / framing | Text protocol kept: one line per message, ending in LF (10), upper case ASCII, 64 bytes at most. Port 6400. | Completed |
| Screen | The C64 has 25 lines: the grid goes from L0–L25 to L0–L24 (the former empty line L11 is removed). | Correction |
| Key bar | Shorter labels: each bar fits in 39 characters at most. | Correction |
| Rules key | F8 (code 140). The HELP key does not exist on the C64 (it belongs to the C128). | Correction |
| Relative view | Each player sees themselves as SOUTH. The client receives its seat (BIENVENUE) and rotates the display. US/THEM are relative to the player. | Correction |
| Deal | Classic deal in two parts: 5 cards each + turned-up card, then 3 cards (2 + the turned-up card for the taker). The former "5 then 3 per seat + turned-up card" went over 32 cards. | Correction |
| COUP | COUP C sends the card code (0–31) instead of the position in the hand; MAIN is sent again after each change. | Correction |
| Messages | BIENVENUE, SIEGE, DONNEUR, RETOURNE, ENCHERES, TOUR P (broadcast), PREND, PASSE P, REDONNE, BELOTE, REBELOTE, NBCARTES, TAPIS, MANCHE, LITIGE, GAGNANT, INFO, PARAM added. | Completed |
| Scoring | Dedans: 162 to the defence, belote stays with the team that announced it. 81–81 tie: the taker's points go to a reserve. Raw points, no rounding. | Decision |

## 1. Overview

The project is a four-seat networked belote game, with a Commodore 64 client written in C and compiled with cc65, and an authoritative server on Linux in Python asyncio. At most four humans can sit at the table; empty or abandoned seats are played by bots on the server. The chat is public and built into the game screen. The client polls the keyboard and the network in turn, including while the chat is being typed.

| Item | Consolidated specification |
|---|---|
| Game | French belote for 4 players, two opposing teams. |
| Client | Commodore 64, C compiled with cc65: display, non-blocking keyboard and network exchange in turn. |
| PC client *(v1.8)* | Windows, macOS or Linux terminal (pc/belote_lan.py, Python 3.8 or later, standard library; belote-lan.exe for Windows): same protocol, same table as the C64s. |
| Server | Python 3 asyncio server on Linux; sole authority on state, cards, rules, score and bots. |
| Seats / teams | P0 + P2 against P1 + P3; partners face each other. |
| Game | Several rounds; target score 1000 by default, set by the host. |
| C64 network hardware *(v3)* | C64 Ultimate: TCP sockets opened by the C64 program through the Ultimate Command Interface (registers $DF1C–$DF1F). The "Command Interface" option must be enabled in the Ultimate's menu. |
| Server address *(v4)* | Typed on the C64 at startup (host name or IP, port 6464 by default), with a default set at build time. Development: server on a PC of the local network; production: Linux VPS. |

## 2. Game flow

### 2.1 Connection and waiting *(v4)*

At startup, the client shows the connection screen, which only shows the NAME, centred *(v1.8)*. The server is a slightly hidden setting: F3 replaces the name with two fields, IP (host or IP, 29 characters at most) and PORT (digits, 6464 if empty), pre-filled with the default address (SERVEUR_IP and SERVEUR_PORT in config.mk); DEL erases, up, down or RETURN on the IP switch fields, RETURN on the port or F3 goes back to the name. The C64 Ultimate resolves the host name itself. On failure, the message "CANNOT CONNECT" is shown and the name is offered again (F3 to fix the server).

```
L0  BELOTE LAN C64                          V2.1
L5               NAME : JEAN_
L7  (messages: CONNECTING..., CANNOT CONNECT...)
L11            [A♠] [Q♥]
L12       [J♣]           [K♥]
L16  4 SEATS: BOTS FILL THE EMPTY ONES
L20 ────────────────────────────────────────
L22   FRANCAIS  ENGLISH  DEUTSCH  ESPANOL
L24 RETURN CONFIRM  F1 LANGUAGE  F3 SERVER

After F3:
L3   IP      :203.0.113.42
L5   PORT    :6464_
```

The screen follows the look of the others: black bars at the top and bottom, thin yellow line, felt, table cards, keys on the bottom bar in light grey, current choice in yellow. The cards are those of the title screen (jack of clubs, ace of spades, then the belote), dealt one at a time from the top with the sliding card and its snap, the first time only; their face cards follow the language.

**Language**: F1 switches to the next language (French, English, German, Spanish); each name is written in its own language, the current one in yellow, and the screen texts change at once. The choice holds for the whole session; the startup language is set at build time (`make LANGUE=0..3`). Everything is upper case without accents: extended colour mode only has 64 characters (UE for Ü, N for Ñ). Face cards follow the language: V D R (French), J Q K (English, Spanish), B D K (German). The protocol does not change: its keywords stay French and the client translates for display the ERR and INFO messages it recognises (an unknown text is shown as is). The texts live in tools/textes.py, which generates c64/textes.c and checks their widths. With the joystick (port 2) *(v1.7)*: right and left change the language (next, previous), up and down move between fields in the server setting, the button acts as RETURN.

Next, the client asks for a name of up to 6 characters (A–Z, 0–9), then joins the table. The server assigns a seat and confirms it with BIENVENUE. The first human connected becomes the host and first dealer. Bots fill the empty seats but do not play until the host starts the game with F2.

### 2.2 Cycle of a round *(v4)*

- First deal: 5 cards to each seat (20 cards), then the 21st card is turned face up to open the bidding.

- Two rounds of bidding following the classic belote rules described in section 5.

- Second deal: the taker receives the turned-up card and 2 cards, the three other seats receive 3 cards. Everyone then has 8 cards (32 in total).

- Eight tricks: each player plays one card; the winner of a trick leads the next one.

- Points are counted, the cumulative score is updated, then the end of the game is checked, only at the end of a round.

- If the game goes on, the next round starts by itself after a 10-second pause (time to read the result), with a countdown on the status line; any player can cut it short with F5. The deal moves on, including after a tie or a cancelled deal.

### 2.3 End of game

The target score is 1000 by default and can be changed by the host in the server settings. The score shown is cumulative from one round to the next. **The first team to reach or pass the target wins the game** *(v4)*. The check happens at the end of each round, after the full count (never in the middle of a round, as points are only known at the end: dedans, capot, reserve). If both teams reach the target in the same round, the higher one wins; on a perfect tie, an extra round is played and the deal moves on. Points still in reserve (tie) at the end of the game are lost.

```
L0  BELOTE LAN C64               GAME OVER
L6                US   : 1040
L8                THEM :  870
L11                  WE WIN!
L14          F5 OR BUTTON: NEW GAME
L16          F7: QUIT
L24             F5 NEW GAME F7 QUIT
```

## 3. Keys

On the waiting table, F1 is reserved for the server settings. The game rules are shown with F8. F2 starts the game, F3 opens the chat, F5 moves to the next round straight away at the end of a round, without waiting for the pause to end (cumulative score kept, any player) and F7 quits. On the end-of-game screen, F5 (or the joystick button, v2.1) starts a new game and resets the scores; only the host sees that line, the others read "THE HOST STARTS THE NEW GAME". During bidding, 1 to 4 choose an option; during play, 1 to 8 play the numbered cards of the hand; RETURN confirms the name on the connection screen. Since v1.7, the joystick in port 2 (or the cursor keys and RETURN / SPACE) does everything without the keyboard: see the last two lines of the table.

| Key | C64 code | Action / availability |
|---|---|---|
| F1 | 133 | Connection screen: next language. Waiting table: table settings, host only: target score and idle timeout (section 3.1). |
| F2 | 137 | Start the waiting game; host only. |
| F3 | 134 | Open the public chat, type then send a message. On the connection screen: server setting, IP and PORT (2.1). |
| F4 | 138 | Host, game started: wipe the game in progress, after confirmation (Y; O, J or S in the other languages). |
| F5 | 135 | End of round: next round without waiting for the pause to end, cumulative score kept (any player). End-of-game screen: new game, scores reset (host only). |
| F6 | 139 | No action. |
| F7 | 136 | Leave the table. |
| F8 *(v3)* | 140 | Show / hide the rules (local screen, network reception goes on). HELP does not exist on the C64. |
| 1 to 4 | Ordinary keys | Bidding choice, only on your bidding turn. |
| 1 to 8 | Ordinary keys | Play the card with this number, only on your turn and if the rules allow it (the card stands out of the hand). |
| RETURN | 13 | Confirm the name / join; send the chat message. In game *(v1.7)*, like SPACE: play the chosen card, confirm the chosen bid, at the end of a round go to the next one. |
| CRSR ← → *(v1.7)* | 157, 29 | In game: choose the next playable card, or the next bid. |
| Joystick, port 2 *(v1.7)* | — | Left / right: like CRSR ← → (on the connection screen: language). Button: like RETURN (title screen: start). Up / down, on the connection screen: change field. |

### 3.1 F1 settings *(v4)*

F1 opens a small settings screen, for the host while waiting. Two settings, each changed with the + and − keys, confirmed with RETURN, cancelled with F1:

| Setting | Default | Range |
|---|---|---|
| Target score | 1000 | 500 to 5000, in steps of 100 |
| Idle time before a bot takes over | 3 min | 1 to 10 min, in steps of 1 |

Network reception goes on during this screen; new values are broadcast to all with PARAM.

### 3.2 Key bar (L24) *(v3)*

The bar shown depends on the state and the role. Each bar is 39 characters at most. Since v1.7, it is written on a black bar, the keys (F1 to F8, 1-8, 1-4) in yellow and the rest in light grey. The texts below are the English ones; every language has its own, checked by tools/textes.py.

| Situation | Bar shown (≤ 39 chars) |
|---|---|
| Host, waiting | F1 SETUP F2 GO F3 CHAT F7 QUIT F8 HELP |
| Other player, waiting | F3 CHAT F7 QUIT F8 HELP |
| Bidding, your turn | 1-4 BID F3 CHAT F7 QUIT F8 HELP |
| Play, your turn | 1-8 CARD F3 CHAT F7 QUIT F8 HELP |
| Not your turn | F3 CHAT F7 QUIT F8 HELP |
| Host, game started | F4 WIPE is added; F3 CHAT becomes F3 MSG when the line would go over 39 characters (e.g. 1-8 CARD F3 MSG F4 WIPE F7 QUIT F8 HELP) |
| Host, end of round | F3 MSG F4 WIPE F5 NEXT F7 QUIT F8 HELP |
| Other player, end of round | F3 CHAT F5 NEXT F7 QUIT F8 HELP |
| Host, end of game | F5 NEW GAME F7 QUIT |
| Other player, end of game | F7 QUIT |
| Host, after F4 | WIPE THE GAME? Y YES, OTHER KEY NO |
| Typing the chat | RETURN SEND  DEL DELETE  F3 CANCEL |

## 4. Players, seats and bots

### 4.1 Seats and teams

| Seat | Absolute position | Team | Order of play |
|---|---|---|---|
| P0 | SOUTH | Team 0 (P0 + P2) | 1 |
| P1 | EAST *(v4)* | Team 1 (P1 + P3) | 2 |
| P2 | NORTH | Team 0 (P0 + P2) | 3 |
| P3 | WEST *(v4)* | Team 1 (P1 + P3) | 4 |

Seats go round P0 → P1 → P2 → P3 → P0, that is SOUTH → EAST → NORTH → WEST: play goes anticlockwise, as in classic belote; the next player is always on the right. P0 and P2 are partners, as are P1 and P3. The server seats the first human at P0; the other free seats are bots.

**Relative display** *(v3)* — The positions above are the server's. Each client shows itself as SOUTH: the screen position of a seat P seen by player M is r = (P − M + 4) mod 4, with 0 = SOUTH, 1 = EAST, 2 = NORTH, 3 = WEST. US is the player's team, THEM the other.

### 4.2 Host

- The first human connected is the host and first dealer. They have the F1 settings and the F2 start.

- If the host leaves or is replaced for being idle, their seat becomes a bot and the first remaining human in the order P0→P3 becomes host. If no human is left, there is no host and the table waits.

- After the start, the former host leaving does not stop the game. The new host can start a new game (F5) at the end of the game; they do not restart the game in progress.

- The limit is four human connections. A fifth connection (and any after it) is refused with ERR TABLE PLEINE, then closed by the server; the C64 shows "TABLE FULL (4 PLAYERS): TRY LATER" on the connection screen. Bots do not count as human connections.
- Server limits *(server v2.0)*, across all tables (planned for several rooms): 64 open connections at most, and 8 at most from one IP address (four C64s behind one router fit). Beyond that, the connection gets ERR TABLE PLEINE as soon as it opens, then is closed: the clients already released translate it ("try later"). Options `--max-connexions` and `--max-par-ip`.

### 4.3 Names, replacement and presence

- Displayed name: 6 characters at most, letters A–Z and digits; unique among the players. On a duplicate, the last character is replaced by a numeric suffix (e.g. JEAN → JEA2), from 1 to 9; otherwise the connection is refused. The final name is sent back in BIENVENUE.

- Reserved names: BOT and BOT followed by digits (bot names: BOT1 to BOT5, BOT12, BOT13… in v2.1). The C64 refuses them before connecting; the server answers ERR NOM RESERVE without closing the connection, and a duplicate suffix never produces such a name. The C64 shows "NAME RESERVED FOR BOTS: CHOOSE ANOTHER" and puts the cursor back on the NAME field.

- Idle player (3 minutes by default, set by the host with F1): a bot takes over the seat. There are no spectators; an idle user who was released must reconnect. Before the game starts *(server v2.0)*, a human who sends nothing for 10 minutes (`--delai-attente`, in seconds) gives up their seat the same way, with the same messages: a waiting table can no longer be held by silent connections. Each table checks this for itself.

- On reconnection, the user gets back their seat and the hand still held by the bot if that seat is still available. If another human has it, a free bot seat is given; if there is none, the reconnection is refused.

- Ghost connection: a restarted C64 (reset, new program) does not send LEAVE and its old TCP connection may stay open. A JOIN with the name of a human still seated, from the same IP address, takes back their seat: the old connection is closed, the client receives BIENVENUE and the full state, the other players an INFO NOM RECONNECTE. From another address, the duplicate rule applies.

- Explicit disconnection or connection loss during your turn: the bot plays at once, without waiting for the 3 minutes. It keeps the current hand; a later return picks up the updated state (see 7.4).

### 4.4 Bot strategy

Bots are computed by the server and only act after the start. They always play a legal move (section 5.3) *(v2.0)*:

- **Bidding**: the hand is valued for each possible trump, the turned-up card included (jack 20, 9 14, ace 11, 10 10, king 4, queen 3, 8 and 7 2; ace outside trumps 10, a 10 outside trumps guarded by its ace 5, belote 10). The bot takes if it is worth at least 32: in the first round in the turned-up card's suit, in the second in the best of the other three; otherwise it passes.
- **Taker**: when leading, it draws the opponents' trumps with its master trump while some are still out, or with its smallest trump if it holds at least three.
- **Lead**: otherwise, the highest card left in a non-trump suit (the ace, or the 10 once the ace has fallen): it remembers the cards already played in the deal.
- **Opponent winning**: the smallest card that wins, otherwise the weakest.
- **Partner winning**: if it plays last, or if the partner's card can no longer be beaten in its suit, it loads the trick (its 10 or ace outside trumps); otherwise it plays its weakest card.

- **Cards (PIMC)** *(v2.1)*: when `--pimc N` is active (2 by default), the bot picks its card by simulating the rest of the deal: for each playable card, 100 plausible distributions of the hidden cards (void suits deduced from the tricks, turned-up card with the taker), finished with the simple strategy above; it keeps the card with the best average point difference. The computation runs in N processes (the server loop stays free); after 3 s or on error, the simple strategy plays. `--pimc 0` restores it alone. Measured (`tools/pimc.py`): about 56% of the points against the simple strategy. PIMC bidding only gains 0.8 points of share (threshold 5): not kept.

- **Styles** *(v2.1)*: each bot has a style, drawn at random at each new game, at each reset (RAZ, Stéphan's request) and when it replaces a human, never the same name twice at a table. The style sets the taking threshold and the PIMC objective: attacker (BOT1, threshold 26, aims at big rounds), defender (BOT2, threshold 34, aims at winning the round), moderate (BOT3, threshold 32, point difference), adaptive (BOT4: attacks when 150 points behind or when the opponents near the target, defends when 150 points ahead), feinter (BOT5, like the moderate one, but sometimes plays a card almost as good as the best and other than the expected one, never while its partner holds the trick). Variants: BOTx for the first, BOTx2 and BOTx3 for the others; they shift the thresholds by -2, 0 and +2 (15 names in all). Measured with `tools/styles.py`: the styles are level at randomly drawn tables (49 to 51% of wins). `--sans-styles` brings back bots all named BOT, playing like the moderate one.

These choices are measured with `tools/duel_bots.py` (each deal played twice, teams swapped): 53.9% of the points against the v1.8 bots over 200,000 deals. More careful when bidding, four bots all pass in 18% of deals (redealt). Each bot action (bid or card) is played after a fixed delay of **1 second** *(v4)*, so that players can follow.

### 4.5 Rooms *(v2.0)*

The server has several independent tables, the rooms, numbered 1 to 9 (9 by default, `--salons N` at startup). Each room has its own seats, host, game, bots, chat and idle check; the connection limits (4.3) apply to the whole server.

- Before JOIN, a connection may ask for the list: `SALONS` gets `SALONS N`, then one line `SALON I H STATE` per room (humans seated, state of its table). It then has 5 minutes to choose, instead of the 60 seconds of a connection without JOIN.
- `JOIN NAME I` joins room I; `JOIN NAME` without a number joins room 1, which is what clients from before v2.0 do, so they keep working. A name is only unique within its room.
- Chosen room full: `ERR TABLE PLEINE`, and the connection stays open to choose another; invalid number: `ERR SALON`. A JOIN without a number on a full room 1 is refused then closed, as before.
- The C64 and the PC client ask for the list after connecting and show it (number, players out of 4, WAITING or PLAYING); you choose with the arrows, the joystick or a digit, RETURN joins, F7 (Esc on PC) goes back to the name. A server without rooms answers ERR to SALONS: the client then sends JOIN without a number.
- Server console: `RAZ` wipes the game of every room, `RAZ N` that of room N.

## 5. Belote rules

### 5.1 Deck, codes and order

32-card deck: 7, 8, 9, 10, Jack, Queen, King, Ace in the four suits. Card C = SUIT × 8 + RANK; suit 0=♠, 1=♥, 2=♣, 3=♦; rank 0=7, 1=8, 2=9, 3=10, 4=J, 5=Q, 6=K, 7=A. Cards are coded 0 to 31.

| Context | Order of strength (low → high) | Points |
|---|---|---|
| Not trumps | 7, 8, 9, J, Q, K, 10, A | 7/8/9 = 0; J=2; Q=3; K=4; 10=10; A=11 |
| Trumps | 7, 8, Q, K, 10, A, 9, J | 7/8=0; Q=3; K=4; 10=10; A=11; 9=14; J=20 |

Suits are sorted in the hand as spades, hearts, clubs, diamonds (0, 1, 2, 3). Trump values replace the non-trump values of the Jack and the 9.

### 5.2 Deal and bidding *(v4)*

- The first dealer is the first human connected. At each following round, the deal moves one seat on (to the right); this also applies after a tie and after a cancelled deal.

- The server shuffles the deck at each deal (the cut by the player on the left has no effect online).

- First deal, starting with the player to the dealer's right: 3 cards then 2 cards to each seat (5 cards). The 21st card is turned up and proposes the trump suit.

- First round: each player, starting to the dealer's right, can take the suit of the turned-up card or pass. If nobody takes, second round: each player can choose one of the three other suits or pass.

- As soon as a player takes, bidding stops: the trump suit and the taking team are set. The taker receives the turned-up card and 2 cards; the others receive 3 cards.

- If everyone passes in both rounds, the deal is cancelled (REDONNE) and dealt again by the next dealer.

### 5.3 Play and legal moves *(v4)*

The player to the dealer's right leads the first trick. The winner of a trick leads the next one; there are eight tricks. A trick is won by the highest trump or, without trumps, by the highest card of the suit led.

| Situation | Obligation |
|---|---|
| Suit led (not trumps), the player has it | Follow suit (any card of that suit). |
| Trumps led | Play a trump and go higher (play a trump higher than the highest already played) if possible, even when the partner is winning. Without a higher trump: a lower trump. Without trumps: free discard. |
| Suit led missing, partner winning | Free: discard or trump. |
| Suit led missing, opponent winning | Trumping is compulsory if possible. If an opponent has already trumped, over-trump if possible. |
| Cannot over-trump *(v2.1)* | Play a lower trump anyway (under-trump, « pisser »), as in the classic rules. Up to v2.0, under-trumping was forbidden (discard another suit): the server still accepts that discard so as not to block v2.0 clients, but the clients and the bots play the trump. |
| No card of the suit and no trump | Free discard. |

The server checks the turn, the card in hand and these obligations; on refusal, it sends ERR COUP REFUSE and waits for a new action from the same player. The client may grey out forbidden cards, but the server is authoritative.

### 5.4 Belote-rebelote *(v4)*

The player who holds the King and Queen of trumps scores 20 points. The server announces "belote" automatically when the first of these cards is played, then "rebelote" when the second one is; the player has nothing to do. These 20 points always stay with the team that announces them, even if it is dedans.

**No other declarations**: tierces, fifties, hundreds and four of a kind are not played.

### 5.5 Points and contracts *(v4)*

Total card points: 152, plus 10 points for the last trick (dix de der): 162 points per round, plus 20 points for a belote-rebelote, if any.

| Case | Rule |
|---|---|
| Contract made | The taker scores strictly more points than the defence, cards + dix de der + belote included (82 out of 162 without belote). Each team scores its points. |
| Dedans | The taker scores less than the defence: the defence scores 162 (+ its own belote, if any). The taker scores 0, plus their belote-rebelote if they announced it. |
| Litige (tie) | The defence scores its points. The taker's points go to a reserve and go to the team that wins the next round (the taker if they make it, or the defence if the taker is dedans). A cancelled deal does not settle the reserve. |
| Capot | The team that takes all 8 tricks scores 252 points (instead of 162) + its belote; the other scores only its belote, if any. If the defence makes capot, the taker is dedans. |
| Rounding | None: points are added raw to the cumulative score. |

The round score (MANCHE) and the cumulative score (SCORE) are sent after the eighth trick.

## 6. Architecture and server

### 6.1 Technical stack

- **Server** — Python 3 asyncio on Linux: asyncio.start_server on port 6464, one coroutine per client, central game state, line-by-line text protocol (StreamReader.readline()).

- **Client** — C for the C64 compiled with cc65 (cl65 -t c64); 40×25 screen in extended colour mode (ECM), written directly to memory ($C000, characters at $C800); non-blocking main loop alternating keyboard (KERNAL GETIN, cbm_k_getin) and network, so as to keep receiving while typing. Two sprites for the sliding card and the trick being taken (8.1); multicolour bitmap title screen; music and sound effects on the SID (8.3).

- **PC client** *(v1.8)* — A single Python file (pc/belote_lan.py): one thread reads the network, another the keyboard (msvcrt on Windows, termios elsewhere); the main loop keeps the game state from the messages (class Partie, with no display, tested against the real server) and redraws an 80×24 grid with ANSI sequences (16 colours). Same rules as the C64: relative view, playable cards (coups_legaux copied from the server), PASS offered first when bidding, last card played by itself, end-of-round pause. belote-lan.exe is built by PyInstaller in GitHub Actions (.github/workflows/client-windows.yml) and attached to every published release.

- **C64 network** *(v3)* — Ultimate Command Interface of the C64 Ultimate, network target: a TCP connection is opened, then non-blocking reads happen at each pass of the loop. The client gathers bytes up to LF, then handles the line.

- **Encoding** *(v3)* — The network carries ASCII. In upper case/graphics mode, letters A–Z have the same codes in ASCII and PETSCII. cc65 would convert literals for the c64 target: c64/ascii.h forces the identity for $40–$5F, so literals, keyboard and network share the same code, with no conversion when sending or receiving.

### 6.2 Division of responsibilities

| Linux server (Python 3 asyncio) | C64 client (C / cc65) |
|---|---|
| asyncio.start_server; one coroutine per client; central game state and line-by-line text protocol. | Shows the table and its own hand only, in relative view (itself as SOUTH). |
| Deals, runs the bidding, validates moves and counts points. | Receives and interprets messages; sends key choices and chat. |
| Plays the bots and acts at once on a disconnection during the turn. | Never receives the hidden cards of the other seats. |
| Handles connections, the host, states, timers and selective broadcast. | Non-blocking loop: polls keyboard and network in turn; reception goes on while the chat is typed. |

The server is the sole authority; opposing hands are never sent to clients. A client receives its private hand, the number of cards left to the others, the cards played and public table events.

### 6.3 Table states

| State | Meaning |
|---|---|
| ATTENTE | Table open; humans join/leave; bots idle; only the host can start. |
| LANCEE | Start accepted; the first round begins. |
| EN COURS | Bidding or play of a round in progress. |
| FIN MANCHE | Result published; the next round starts by itself after 10 seconds (SUITE), or sooner on any player's F5. With no human at the table, it waits for the next one to arrive. |
| FIN PARTIE *(v3)* | The target is reached at the end of a round; winner shown. F5 (host) starts a new game, scores reset. |

### 6.4 Historical conceptual data

```
PT(P) = 0 bot / 1 human, P=0..3
PN$(P) = displayed name
MAIN(P,K) = card, K=1..8 ; -1 if played
NMAIN(P) = number of cards left
DONNEUR = dealer's seat ; CHEF = host's seat, -1 if none
ATOUT, PRENEUR, ENTAMEUR, PLI(P), RETOURNEE
BELOTE(P)
POINTS(E), SCORE(E), RESERVE ; E=0 : P0+P2, E=1 : P1+P3
```

## 7. Protocol *(v3)*

### 7.1 Transport and framing

| Point | Rule |
|---|---|
| Transport | TCP, port 6464. One connection per client. A connection without a seat at the table 60 s after opening (no JOIN accepted) is closed by the server. |
| Frame | One line per message, ending in LF (code 10). A CR before the LF is ignored. |
| Fields | Upper case keyword, then parameters separated by a space. For TCHAT, INFO and ERR, the text is the rest of the line. |
| Encoding | ASCII 32–95 (upper case, digits, punctuation). The server converts to upper case and replaces any other character with "?". |
| Length | 64 bytes at most, LF included. The server ignores a longer line (ERR TROP LONG). |
| Values | Seats 0–3 (absolute), cards 0–31, suits 0–3, teams 0–1, numbers in decimal. |
| Errors | A refused action gets ERR TEXT; the server state does not change. |

### 7.2 Server → client

| Message | Audience | Meaning / data |
|---|---|---|
| BIENVENUE NAME P *(v3)* | Client | Connection accepted: final name (possibly changed) and seat P. |
| SIEGE P T NAME *(v3)* | All | Occupant of seat P: T = H (human) or B (bot). Replaces TABLE P0 P1 P2 P3. Sent for the 4 seats on connection and on each change. A bot's NAME is that of its style (BOT1, BOT12… *(v2.1)*); a v2.0 server sends BOT. |
| CHEF P | All | Host's seat, 0..3; -1 if none. |
| ETAT X | All | ATTENTE, LANCEE, EN COURS, FIN MANCHE or FIN PARTIE. |
| PARAM CIBLE N *(v3)* | All | Current target score. |
| PARAM INACTIF M *(v4)* | All | Current idle timeout, in minutes. |
| DONNEUR P *(v3)* | All | Dealer of the round. |
| MAIN C1 .. Cn | Client | Its full hand (n ≤ 8), sorted. Sent again after each deal and each accepted move. |
| NBCARTES N0 N1 N2 N3 *(v3)* | All | Number of cards of each seat (after a deal and on reconnection). |
| RETOURNE C *(v3)* | All | Turned-up card for the bidding. |
| ENCHERES T *(v3)* | All | Start of bidding round T (1 or 2). |
| TOUR P *(v3)* | All | Seat P must act (bid or card depending on the phase). Broadcast to all. |
| PREND P C *(v3)* | All | Seat P takes; trumps are suit C. |
| PASSE P *(v3)* | All | Seat P passes. |
| REDONNE *(v3)* | All | Everyone passed: deal cancelled. |
| JOUE P C | All | Seat P played card C. |
| BELOTE P / REBELOTE P *(v3)* | All | Automatic announcement when the King or Queen of trumps is played. |
| PLI P | All | Seat P wins the trick. |
| PLICOURS C0 C1 C2 C3 *(v4)* | Client | Cards of the current trick per seat (-1 = not played yet); on reconnection. Replaces TAPIS. |
| CAPOT E *(v4)* | All | Team E took all 8 tricks. |
| MANCHE E0 E1 *(v3)* | All | Round points of team 0 (P0+P2) and team 1 (P1+P3). |
| LITIGE N *(v3)* | All | N points put in reserve (tie). |
| RESERVE N *(v2.1)* | All | Pending reserve (0: no more reserve), after a tie, when it is won, at a new game, and when a player arrives (after SCORE). The client shows it in the header (RES 81 instead of BELOTE). v2.0 clients ignore it. |
| SCORE E0 E1 | All | Cumulative score per absolute team; the client shows US/THEM according to its seat. |
| GAGNANT E *(v3)* | All | Winning team of the game. |
| SUITE S | All | After ETAT FIN MANCHE (and on reconnection during the pause): the next round starts in S seconds. A client that does not know this message ignores it. |
| TCHAT NAME TXT | All | Public message, name and content. |
| INFO TXT *(v3)* | Client or all | Information shown in the log (name changed, player replaced by a bot, etc.). Fixed texts, which the client recognises to translate them: NOM CHANGE EN NAME, NAME RECONNECTE, NAME REMPLACE PAR UN BOT, NAME INACTIF REMPLACE PAR UN BOT, INACTIF : PLACE RENDUE AU BOT, PARTIE EFFACEE, RESERVE N POUR EQUIPE E. |
| ERR TEXT | Client | ERR CHEF SEUL, ERR TABLE PLEINE, ERR PAS TON TOUR, ERR COUP REFUSE, ERR DEJA LANCEE, ERR PAS LANCEE, ERR NOM, ERR NOM RESERVE, ERR PARAM, ERR INCONNU, ERR TROP LONG (details in protocol.md). The client shows them translated in the log ("REFUSED: …"). |

### 7.3 Client → server

| Message | Trigger | Meaning / server check |
|---|---|---|
| CLIENT TYPE VERSION *(v2.1)* | First line after connecting | Client type (C64 or PC) and version, written to the server logs. Answer CLIENT OK; an older server answers ERR NOM. The client drops this first reply, whatever it is. |
| SALONS *(v2.0)* | After connecting | Room list: SALONS N, then SALON I H STATE per room (4.5). |
| JOIN NAME [I] | RETURN after typing the name (and choosing the room) | Join; name of 6 characters at most, uniqueness enforced by the server; I: room (1 if no number). |
| LANCER | F2 | Host only, in ATTENTE; otherwise ERR CHEF SEUL or ERR DEJA LANCEE. |
| PARAM CIBLE N *(v3)* | F1 then setting | Host only, in ATTENTE; N from 500 to 5000. |
| PARAM INACTIF M *(v4)* | F1 then setting | Host only, in ATTENTE; M from 1 to 10 minutes. |
| ENCH C | Keys 1–4 during bidding | Take with suit C. In round 1, C must be the turned-up suit; in round 2, another suit. |
| PASSE | PASS bidding key | Pass. |
| COUP C *(v3)* | Key 1–8 | Play the card with code C (the client turns the displayed number into a code). Valid only on your turn. On the last trick, the client sends it by itself (8.1). |
| TCHAT TXT | F3, typing, RETURN | Public message, cut to 30 characters by the client and the server; at most 3 messages per 10 s, the next ones are ignored. |
| REJOUER | F5 | Any player in FIN MANCHE: next round without waiting for the pause to end. Host only in FIN PARTIE: new game. |
| RAZ | F4 then Y (O, J, S) | Host only, game started: wipes the game (scores, reserve, reserved seats) and goes back to ATTENTE; clients receive INFO PARTIE EFFACEE, SCORE 0 0, ETAT ATTENTE. Otherwise ERR CHEF SEUL or ERR PAS LANCEE. |
| LEAVE | F7 | Leave; the seat goes to a bot. |

### 7.4 Sequences

**Connection and start**

```
C64 -> srv : JOIN JEAN
srv -> C64 : BIENVENUE JEAN 0
srv -> all : SIEGE 0 H JEAN / SIEGE 1 B BOT12 / SIEGE 2 B BOT4 / SIEGE 3 B BOT3
srv -> all : CHEF 0 / ETAT ATTENTE / PARAM CIBLE 1000 / PARAM INACTIF 3
host-> srv : LANCER
srv -> all : ETAT LANCEE / SCORE 0 0
```

**A round**

```
srv -> all : ETAT EN COURS / DONNEUR 0
srv -> each: MAIN c1..c5          (private)
srv -> all : NBCARTES 5 5 5 5 / RETOURNE 12 / ENCHERES 1
srv -> all : TOUR 1 / PASSE 1 / TOUR 2 / PREND 2 1
srv -> each: MAIN c1..c8          (private)
srv -> all : NBCARTES 8 8 8 8 / TOUR 1
P1  -> srv : COUP 14
srv -> all : JOUE 1 14 / TOUR 2 ...
            (srv -> P1 : MAIN ...)
srv -> all : PLI 3 / TOUR 3 ...   (x 8 tricks)
srv -> all : MANCHE 72 110 / SCORE 72 110 / ETAT FIN MANCHE / SUITE 10
            (10 s later, or sooner: P2 -> srv : REJOUER)
srv -> all : ETAT EN COURS / DONNEUR 1 ...
```

**Reconnection** — after BIENVENUE, the server sends the full state: SIEGE ×4, CHEF, ETAT, PARAM, SCORE, DONNEUR, GAGNANT in FIN PARTIE, then depending on the phase RETOURNE or PREND, MAIN, NBCARTES, PLICOURS and TOUR.

## 8. Interface, colours and sounds

### 8.1 Reference screen grid *(v4)*

Grid of 40 columns (0–39) and 25 lines (L0–L24). The central mat is removed: the card played by each player is shown under their name. A bot bears the name of its style (BOT1, BOT12… *(v2.1)*, see 4.4), sent by the server, on the table as in the log: the same name on every screen. With a v2.0 server, which calls every bot BOT, the client names them BOT1 to BOT4 after their real seat (P0 to P3). Names, points and cards are examples (the player is P0), with the English texts. The table is symmetrical *(v1.8)*: WEST and EAST cards four columns from the edge (4 to 7, 32 to 35), names aligned on the outer edge of their card, NORTH and SOUTH names centred on theirs.

```
    0         1         2         3
    0123456789012345678901234567890123456789
L0  BELOTE   TRUMP: ♥    US 0000   THEM 0000
L2                    BOT3
L3                    [Q ]
L4                    [♥ ]
L5      BOT4                        BOT2
L6      [K ]                        [10]
L7      [♣ ]                        [♦ ]
L8  
L9  
L10                   JEAN
L11 ────────────────────────────────────────
L12 BOT3 : PASSES
L13 BOT2 : TAKES Q♥
L14 BOT2 : BELOTE
L15 LEA  : WELL PLAYED!
L16 BOT2 : REBELOTE
L17 BOT2 : WINS THE TRICK
L18 YOU  : _
L19 YOUR TURN: 1-8 OR JOYSTICK
L20 [J ] [9 ] [Q ] ──────────────────────
L21 [♠ ] [♠ ] [♠ ] [10] [7 ] [K ]
L22                [♦ ] [♦ ] [♥ ]
L23  1    2    3    4    5    6
L24 1-8 CARD F3 CHAT F7 QUIT F8 HELP
```

**Play area (L2–L10)**: each player's name at their relative position (NORTH = partner, EAST = on the right, WEST = on the left, SOUTH = yourself). Under each name, the card they played in the current trick, or nothing; a finished trick is gathered towards its winner (8.1). The turn shows through the incoming card and the status line (no more asterisk before the name). Opposing hands are not drawn. Humans are shown by name (followed by "(HOST)" while waiting), bots by the name of their style (BOT1, BOT12… *(v2.1)*), the same for all players. In the centre (L5–L7): during bidding, the turned-up card under "TURNED UP"; after the take, the card taken under "TAKEN", until the first card is played.

**Log (L12–L17)**: six lines for bids, belote-rebelote, tricks, chat and INFO; a player event fits in 33 characters after "NAME : ", a server message takes the whole line (40); new events replace the oldest ones. **L18** is used to type the chat. From L12 to L19, between the two yellow lines, the background is plain green, without the felt dots *(v2.0)*.

**L19** is the status line. While waiting: "HOST: <NAME>   TARGET: 1000 POINTS". During play, on your turn: "YOUR TURN: 1-8". At the end of a round: "ROUND TO US - NEXT ONE IN 10 S" or "ROUND TO THEM - …", after the team that scored more points, in that team's light colour (light blue or light red), counted down every second (with an older server that does not send SUITE: "ROUND OVER: F5 FOR THE NEXT ONE" for the host, "…: WAITING FOR THE HOST" for the others). During bidding, first round: "[1 TAKE <turned-up suit>] [2 PASS]". Second round: the 3 other suits then PASS (e.g. "[1 ♠] [2 ♣] [3 ♦] [4 PASS]"). On another player's turn: "BIDDING: <NAME> TO PLAY...". On the right of the line, the current bidding round ("ROUND 1" or "ROUND 2", up to column 38 as the choices start at column 1 *(v2.0)*), as the log does not always show the passes of the first round. The player concerned uses keys 1 to 4.

**Hand (L20–L23)** *(v1.7)*: up to 8 cards numbered 1 to 8, in the server's order (spades, hearts, clubs, diamonds). On your turn, the cards the rules allow stand out of the hand (lines L20–L21, over the line); for this the client applies the server's rules (section 5.3), which remains the judge. The card chosen with the joystick or cursor keys has its number in black on white; the other playable numbers are yellow, the others light grey, and dark grey when it is not your turn. L0, on the black bar: BELOTE in yellow, the trump in its colour (? during bidding), then US and THEM in each team's colour and the cumulative score on 4 digits.

**Bidding with the joystick** *(v1.7)*: on L19, the choices are labels ("1 TAKE ♥", "2 PASS"; in round 2 the three suits and "4 PASS"); the chosen one is on white. The choice goes back to PASS on each bidding turn, so that an accidental press never takes.

**End of round** *(v1.7)*: a large white card with rounded corners in the middle of the table (columns 10 to 29, lines 3 to 9): THE ROUND, each team's points (dark blue or red), CONTRACT MADE, SET!, CAPOT!, TIE: RESERVE N (pending reserve) or +N FROM RESERVE (reserve won, v2.1) in the colour of the team concerned, then OVERALL and the scores. It stays during the countdown; the joystick button (or RETURN) acts as F5.

**Sliding card**: each card played (JOUE) slides to its place on the table in 14 frames (about a quarter of a second), drawn with two sprites: the white body with rounded corners (sprite 1, X-expanded) and, in front, the rank and suit in the card's colour (sprite 0); data at $C400. Your own card starts from its slot in the hand (remembered when JOUE arrives, before the MAIN that follows); the partner's from the top of the screen, the opponents' from the right (EAST) or left (WEST) edge. During that quarter of a second, the client does not read the network: messages wait in the Ultimate. The table and the hand are redrawn in place, without being cleared first: nothing flickers.

**Trick taken**: when PLI arrives, the complete trick stays visible for half a second, then the cards join the middle of the table one at a time (10 frames each *(v2.0)*), in the order of the seats after the winner, the winner's card last, on top of the pile. The pile then leaves, speeding up, towards the winner: to their name for yourself (16 frames), off the screen through the top for the partner, through the right (EAST) or left (WEST) for the opponents (28 frames). Only one card moves at a time, with the two sprites of the sliding card; the cards already gathered are drawn as text in the middle. The trick sound (cards sliding) starts with the pile. The client does not read the network during these 2 s or so; bots wait at least 1 s before playing.

**Last trick**: the last card is played automatically half a second after the player's TOUR (a single COUP per card).

### 8.2 C64 colours

| Area / item | Value | Rendering |
|---|---|---|
| Board | C64 green = 5 | Green background; empty cells carry a felt pattern (light green dots = 13, the redrawn # character), except the log and chat (L12–L19), in plain green *(v2.0)*. |
| Border *(v1.7)* | C64 brown = 9 | The table's frame (green, then black and dark grey were tried). |
| Bars *(v1.7)* | Black background (ECM, $D023 = 0) | L0 (title, trump, scores) and L24 (keys in yellow). On black, ♥ ♦ in light red, ♠ ♣ in white. |
| Separators *(v1.7)* | C64 yellow = 7 | Thin continuous line (the redrawn < character, 2 pixels) on L11 and L20, instead of dashes. |
| Cards | White background (ECM, $D022 = 1), rounded corners | Rank and suit in the card's colour. The corners are four redrawn characters (" $ % &): a 2-pixel arc in the board's green. |
| Hearts and diamonds | C64 red = 2 | Red rank and suit on the white card. |
| Spades and clubs | C64 black = 0 | Black rank and suit on the white card. |
| Colour RAM | Address $D800 | Colour attributes of the screen cells. |

Colour codes per suit: FC(0)=0, FC(1)=2, FC(2)=0, FC(3)=2.

### 8.3 Sounds

The client plays the music and sound effects on the SID, only from messages already received: the server and the protocol know nothing about them.

| Moment | Trigger | Sound |
|---|---|---|
| Title screen | image shown, until a key | Original 3-voice musette waltz, looping: accordion melody (breathing pulse width, light fast vibrato imitating the beating of musette reeds), low bass, arpeggiated chords. |
| Card played | JOUE (any player) | Short snap (noise). |
| Trick taken | PLI | A soft, low knock (triangle) for each card joining the middle, then cards sliding when the pile leaves towards the winner (8.1). |
| Chat | TCHAT (any player message) | Two bright notes. |
| Game won | GAGNANT, the player's team | Rising fanfare. |
| Game lost | GAGNANT, the other team | Descent ending in minor. |

The player (c64/son.s) runs in the KERNAL interrupt, 60 times a second, so also during network commands. Tunes use voices 1 to 3 and sound effects voice 3: an effect requested while another plays waits for it to end. Notes, durations and envelopes are written in tools/musique.py, which generates c64/son_donnees.s.

## 9. Chat

- Public only: no private chat. Opened with F3, sent with RETURN.

- Displayed name limited to 6 characters (5 up to v1.5, whose client cuts a longer name). Text limited to 30 characters: the client limits typing and the server cuts for safety.

- Flood protection: at most 3 messages per player over 10 seconds; the server ignores the next ones, without answering.

- The message is broadcast to all with TCHAT NAME TXT and shown in the log L12–L17; typed in L18.

- Typing the chat does not stop network reception: the main loop checks the keyboard without blocking (KERNAL GETIN) and handles network data in turn.

- Name colour, on the table and in the log: one fixed colour per seat, the same on every screen, in two shades per team: P0 light blue (14) and P2 blue (6) for team P0+P2; P1 light red (10) and P3 red (2) for team P1+P3. Light red, left out in v1.3 as too close to green in brightness, is taken back at Stéphan's request for a blue team and a red team. The message text stays white; INFO and server messages in light grey (15).

- Each bot has a unique name at the table (BOT1, BOT12… *(v2.1)*): in the chat, "BOT2" means the same bot for everyone.

## 10. Code conventions

The C/cc65 client (c64/) and the Python server (server/) are written and in service. The BASIC extracts below come from the original design: their conventions (card codes, seats, colours) are still those of the code.

### 10.1 Card and seat coding

```
REM Card C = SUIT*8 + RANK, C=0..31
REM SUIT : 0=Spades, 1=Hearts, 2=Clubs, 3=Diamonds
REM RANK : 0=7, 1=8, 2=9, 3=10, 4=J, 5=Q, 6=K, 7=A
REM Seats : P0=SOUTH, P1=EAST, P2=NORTH, P3=WEST (absolute)
REM Direction : P0 -> P1 -> P2 -> P3 (anticlockwise)
REM Screen : relative position r = (P - ME + 4) MOD 4
REM Teams : E0 = P0+P2 ; E1 = P1+P3
```

### 10.2 Graphic conventions

```
REM Board colour : 5 (green); border: 9 (brown); black bars; yellow lines
REM Cards : white background, rank and suit red=2 or black=0
REM Extended colour mode (ECM) ; colour RAM : $D800
REM FC(0)=0 spades ; FC(1)=2 hearts ; FC(2)=0 clubs ; FC(3)=2 diamonds
```

### 10.3 Server logic

```
DEAL       : shuffle ; 3 then 2 cards per seat ; TURNED-UP = 21st
BIDDING    : round 1 on the turned-up suit ; round 2 another suit
COMPLETE   : taker = turned-up + 2 ; others = 3
LEADER     = (DEALER + 1) MOD 4
BELOTE     : auto when the K or Q of trumps is played if the player has both
TRICK      : 4 valid moves ; winner = LEADER of the next trick
END ROUND  : count (contract/dedans/tie/capot) ; SCORE ; DEALER+1
BOT        : always a legal move (section 5.3)
```

### 10.4 Project layout *(v3)*

```
Belote_C64/
  c64/         C client (cc65), built by the Makefile at the root (cl65 -t c64)
  c64/vice/    simulated network for VICE (make vice-demo SCENARIO=1..7)
  pc/          PC client in a terminal (make pc), belote_lan.py
  .github/     build of belote-lan.exe (GitHub Actions)
  server/      Python asyncio server + pytest tests
  tools/       generators: texts (4 languages), music, title screen; belote.service
  docs/        screenshots (FR and EN), systemd service guide
  config.mk    addresses: default server, C64 Ultimate
  protocol.md  extract of section 7 (protocol.fr.md in French)
  CLAUDE.md    build/deploy instructions (French)
  SPEC.md, README.md, protocol.md: English translations (*.fr.md: French)
```

Development deployment: make deploy sends build/belote_lan.prg to the C64 Ultimate through its REST API (POST /v1/runners:run_prg). The server can be tested without a C64 with nc or telnet on port 6464.

## 11. Decisions

These decisions override contradictory or older wording.

| Topic | Consolidated decision | Status |
|---|---|---|
| Keys | F1 settings (host); F2 start (host); F3 chat; F4 wipe the game (host); F5 next round (any player) / new game (host); F7 quit; F8 rules; 1–4 bidding; 1–8 cards; RETURN confirm; joystick in port 2, cursor keys and SPACE *(v1.7)*. | Adopted; F8 *(v3)*; joystick (client v1.7) |
| Seats / partners | P0=SOUTH, P1=EAST, P2=NORTH, P3=WEST; order P0→P1→P2→P3, anticlockwise; teams P0+P2 against P1+P3; relative display, each player as SOUTH. | Adopted; direction *(v4)* |
| Deal and bidding | Classic belote: 3 + 2 cards + turned-up card, two rounds of bidding, then 3 cards (taker: turned-up card + 2). Everyone passes: redeal, next dealer. | Adopted; deal *(v3)* |
| Play *(v4)* | Follow suit; in trumps always go higher; trump if the opponent is winning, over-trump if possible; under-trumping forbidden unless only trumps are left; free if the partner is winning. | Adopted *(v4)*; under-trumping compulsory since v2.1 (step 54) |
| Declarations *(v4)* | Only belote-rebelote (+20), announced automatically by the server. No tierce, fifty, hundred or four of a kind. | Adopted *(v4)* |
| Points | 162 per round (152 + dix de der), belote-rebelote +20; target 1000 by default, configurable; the first team to reach the target wins (checked at the end of a round); both in the same round: the higher; perfect tie = new round; unclaimed reserve lost. | Adopted; end *(v4)* |
| Contract | Taker: strictly more than the defence, belote included. Dedans: 162 to the defence, belote stays with the team that announced it. Tie: the taker's points in reserve. Capot: 252. Raw points. | Adopted *(v3)*; capot *(v4)* |
| Presence | No spectators. Idle timeout 3 min by default (F1: 1 to 10 min): bot. Return to your seat possible if free. Disconnection on your turn: the bot plays at once. | Adopted |
| Chat | Public; name 6 characters; message 30 characters; non-blocking loop; name colour per seat, two shades per team (light blue and blue, light red and red); bots BOT1 to BOT4. | Adopted; bot colours and names (client v1.3) |
| Graphics | Board green 5 with felt pattern, brown border 9, black bars and yellow lines *(v1.7)*; white cards with rounded corners, rank and suit red 2 / black 0; colour RAM $D800; sliding played card (two sprites). | Adopted; white cards (client v1.3); corners and sliding (client v1.5) |
| Sounds | Music on the title screen; sound effects for card played, trick, chat; win and loss jingles. Client side only (section 8.3). | Adopted |
| Languages | French, English, German, Spanish, chosen with F1 on the connection screen; upper case without accents; protocol unchanged, ERR and INFO translated by the client (section 2.1). | Adopted (client v1.5) |
| Screen | 40 × 25 grid (L0–L24), no central mat: card played under each player's name; opposing hands not shown; 6-line log; key bar ≤ 39 characters on L24; * before the player on turn (removed at step 30). | Adopted; no mat *(v4)* |
| Server | Python asyncio on Linux (VPS in production), port 6464; address typed on the C64; deals, validates, counts, plays the bots (1 s delay); 4 humans max. | Adopted; address *(v4)* |
| F1 settings *(v4)* | Target score (500–5000, default 1000) and idle timeout (1–10 min, default 3). | Adopted *(v4)* |
| Network hardware *(v3)* | C64 Ultimate, Ultimate Command Interface, direct TCP. | Adopted *(v3)* |
| Protocol *(v3)* | ASCII text, one line per message ending in LF, 64 bytes max; messages of section 7. | Adopted *(v3)* |

## 12. To do / open questions

- **Bots** — Strengthened in v2.0 (4.4): bidding on the hand's value, trumps drawn by the taker, partner's trick loaded. Next ideas: count the fallen trumps to know when to ruff, the last-trick 10, play according to the taker's seat; to be measured with tools/duel_bots.py.

- **End-of-game screen (C64)** — Finished in v2.1 (step 58): F5/F7 block aligned, bar centred, joystick button for the host.

- **Client type in the logs** — Done in v2.1 (step 60): CLIENT line, CLIENT OK answer.

- **Join and leave sounds** — Done in v2.1 (step 59), with a dealing sound.

- **Bidding-round change sound** — Covered in v2.1 by the dealing sound (step 59), also played at each redeal.

- **Joystick everywhere** — The joystick is not yet usable: to confirm the connection screen (with the language choice), to select the room, and to start a new game as host (F5). To do: fire to confirm, up/down to pick the room and the language, and a way to start the new game without the keyboard. An overall analysis comes first: list every screen and every key (F1, F2, F5, F7…) to make the game as fully playable as possible with the joystick alone. The joystick is added to the keyboard: all existing features (name, chat, F keys) stay as they are. The goal is that a player who does not chat can, once the name is typed, do everything with the joystick without going back to the keyboard.

- **Connection-screen joystick (bug)** — Fixed in v2.1 (step 57): `touche_connexion` returns as soon as a joystick action is recognised.

- **Bot names and styles** — Done in v2.1 (4.4, step 56).

- **Oscar64 port** — Tried (step 52) then abandoned: the current compiler generates wrong code at every optimisation level. To be taken up again only if those errors are fixed.

- **Several tables** — Done in v2.0: 9 rooms (4.5). Beyond 9, the C64 would need two columns or pages, and it is short of memory.

- **Accessibility** — A C64 Ultimate (or Ultimate 64 / Ultimate-II+) is needed: VICE does not emulate the Command Interface. A version using VICE's emulated network (RR-Net) would allow trying it without the hardware.

## 13. Decision history

| Step | Decision / change | Outcome |
|---|---|---|
| 1 | Initial concept: networked belote, server in charge of the game; messages JOIN, COUP, ENCH, PASSE, TCHAT, REJOUER, LEAVE. | Kept and detailed. |
| 2 | First human: host role, F2 start and host handover. | Kept; F1 reassigned to settings. |
| 3 | Simplified bidding and provisional scoring. | Replaced by classic bidding and 162 points. |
| 4 | Classic rules: turned-up card then another suit; belote/rebelote; trump obligations. | Integrated. |
| 5 | 40-column text screen, hidden opponents, mat, * for the turn. | Kept; brought down to 25 lines in v3. |
| 6 | 4 humans at most, bots, names, reconnection, idle players. | Consolidated. |
| 7 | Target score 1000, checked at the end of a round, deal moving on after a tie. | Kept. |
| 8 | Decisions: keys, seats/teams, C64 colours, chat, Linux VPS. | Applied. |
| 9 | Bidding area and end-of-game screen. | Kept. |
| 10 | Stack: Python asyncio + cc65 client. | Adopted. |
| 11 *(v3)* | C64 Ultimate chosen; protocol completed (transport, framing, new messages, COUP by code); 25-line screen; F8; relative view; deal corrected; dedans / tie / raw points rules. | Version 3 (7 November 2026). |
| 12 *(v4)* | Official rules of classic belote: direction of play, obligations, capot, belote included in the contract; only belote is announced (automatically); the first team to 1000 wins; address typed on the C64, bots at 1 s, chat colours, F1 settings. Central mat removed. | Version 4 (7 November 2026). |
| 13 | Sounds on the SID: title screen music, sound effects (card, trick, chat), end-of-game jingles. No protocol change. | Client v1.2 (13 November 2026). |
| 14 | Bots named BOT1 to BOT4 after their real seat (and no longer after their relative position, which differed from one screen to another); name colours per team: cyan and blue, orange and red. | Client v1.3. |
| 15 | White cards, rank and suit in the card's colour (red or black), instead of red or black cards with white text. | Client v1.3. |
| 16 | Names BOT and BOT + digits refused to players (ERR NOM RESERVE); refusal messages in plain words on the connection screen (table full, name reserved or refused). | Server and client v1.4. |
| 17 | Client in four languages (French, English, German, Spanish), chosen with F1 on the connection screen; face cards of the language; ERR and INFO translated by the client; on the title screen, a drawn SPACE key replaces "ESPACE POUR JOUER". No protocol or server change (see 2.1). English translation of the documentation (SPEC.md, README.md, protocol.md, docs/server-service.md), French kept as *.fr.md. GitHub release v1.5 (notes in English and French), repository description in English. | Client v1.5 (14 November 2026). Public server updated. |
| 18 | Bots, after a full game on the public server (Stéphan against Claude, 1115 to 687) and an analysis of its log: the 10s the bots gave away were forced moves, not mistakes. Memory of the cards played; lead with the highest card left in a suit (master 10 once the ace has fallen), +1 % points over 40,000 deals simulated against the former strategy. Trumping or winning with a master card rather than the lowest winning card was tried and dropped (−6.8 %). | Server v1.5, fix after the release (14 November 2026): release notes completed, tag unchanged, public server updated. |
| 19 | Cards with rounded corners (2-pixel arc, preferred to 3 after trying it on the C64); the characters " $ % & become the corners and show as "?" in the chat; tools/textes.py refuses them in translations; documentation screenshots redone (FR and EN). | Client v1.5, update (14 November 2026): release PRG replaced, tag unchanged. |
| 20 | Sliding card (two sprites) from the hand or the screen edge to the table; table and hand redrawn in place, without flicker; your card starts from the chosen slot; last card played automatically. Tuned by trying it on the C64: the first version flickered (table and hand were cleared then redrawn, twice per card); the card rose in a zigzag (cc65 got a negative difference multiplied by the step wrong); it started from under the table (MAIN arrives with JOUE and had already removed the card: its slot is now remembered as soon as JOUE arrives). Demo 6 matches the server (MAIN after JOUE). No protocol or server change. | Client v1.5, update (14 November 2026): release PRG replaced, tag unchanged. |
| 21 | Full review of the server: a player reconnecting in FIN PARTIE now receives GAGNANT (their end screen showed the score without the winner). Test added, which fails without the fix. | Server v1.5, fix (14 November 2026). Public server updated. |
| 22 | Public server protections: a connection without a seat at the table after 60 s is closed; chat limited to 3 messages per player over 10 s (the next ones are ignored, with no new error message so the client does not change). Tests on the table and on a real socket. | Server v1.5, fix (14 November 2026). Public server updated and checked: a connection without a seat is closed there after 60 s. |
| 23 | Full review of the client: during bidding, the status line showed "BOT TO PLAY" instead of BOT1 to BOT4; a single function (nom_place) now names the seats on the table, in the log and on the status line. Screenshots redone. An animated GIF of the sliding card (one VICE capture per screen frame, 19,656 cycles apart in PAL, torn frames left out) was added to the README then removed, found too big. | Client v1.5, update (14 November 2026): release PRG replaced (41,902 bytes), tag unchanged; release notes completed with this fix and the server ones (steps 21 and 22). |
| 24 | Title screen: card corners slightly rounded (3 pixels per corner, black border following the curve); in the fan, the corner shows the card behind instead of a green pixel that cut into it. Image regenerated by tools/titre.py, screenshot docs/titre.png redone (the GitHub copy checked identical; an old image shown comes from the browser cache). | Client v1.5, update (14 November 2026): release PRG replaced, tag unchanged, release notes completed. |
| 25 | A single table for now; a server with several tables could become a project if the game finds its players. "What's next?" section in the READMEs and the release notes; Discussions tab enabled and bilingual announcement published (https://github.com/Stephan83c/belote-lan-c64/discussions/1), pinned. | 14 November 2026. |
| 26 | Animated trick taking: the cards join the middle one at a time, the winner's last on top, then the pile leaves towards the winner (to their name for yourself, as Stéphan suggested, rather than to the bottom of the screen); trick sound when the pile leaves (it used to start when PLI arrived, while the last card was still sliding, and could even wipe out its snap). A first version gathered the four cards at once with eight sprites; one card at a time, with the two existing sprites, looks more like picking up a trick and keeps the code simpler. Checked in VICE (demo 6, SOUTH, EAST, NORTH, WEST winners). No protocol or server change. | Client v1.6 (14 November 2026). |
| 27 | End of round without the host's F5: the next round starts by itself after 10 seconds, time to read the result, with a countdown on the status line ("NEXT ONE IN 9 S (F5)"); F5 cuts it short and is open to every player; a new game is still up to the host. The host is no longer removed for being idle at the end of a round (they blocked the table when away). New message SUITE S, ignored by older clients (they show "WAITING FOR THE HOST", the round starts anyway); server option --delai-manche. 7 tests added; demo 7 (countdown checked in VICE). Idea suggested by Claude, adopted by Stéphan. | Client and server v1.6 (14 November 2026); public server updated (step 32). |
| 28 | Same look everywhere. Connection screen: cursor first on NAME when the server is filled in; header like the other screens (version on the right), dashes, the title screen's fan as table cards dealt one at a time (sliding card and snap), an information line, the languages and a key bar at the bottom as in the game; face cards redrawn when the language changes. Title screen: more discreet SPACE key (thin 48×17-pixel frame instead of 64×27, letters 12 lines high instead of 16, centred between the fan and the author line), screenshot docs/titre.png redone. cc65 C stack reduced from 2 to 1.5 KB (__STACKSIZE__ in the Makefile): the program went past $C000 by 216 bytes. Checked in VICE (FR, EN, DE). | Client v1.6 (14 November 2026). |
| 29 | Music less "beep beep": every note stayed frozen (same pulse width, same pitch). The SID player now varies the pulse width per voice (back and forth between $300 and $800, a thicker sound) and adds a fast vibrato (7.5 Hz, about a dozen cents) imitating the beating of the reeds of a musette accordion; melody held a little longer, chords less narrow. After listening ("too much effect"): effects halved; bass one octave lower, pulse instead of triangle (which carries poorly in the low range) and held a little: twice the energy on its fundamental. Same notes, except the transposed bass. Per-voice settings in tools/musique.py (two more bytes per voice). Checked on a VICE recording: sidebands at ±7.5 Hz around high C (39 and 36 against 5 and 1 before). | Client v1.6 (14 November 2026). |
| 30 | Touch-ups: no more asterisk before the name of the player on turn (the incoming card and the status line are enough); a soft, low knock for each card joining the middle when the trick is gathered (new RAMASSE sound effect; a first try played the chat ding by mistake: sound effect inserted at the wrong rank in tools/musique.py, whose order must follow the FX_ numbers of c64/son.h); during the countdown, "ROUND TO US" in yellow or "ROUND TO THEM" in grey, "(F5)" removed from the line since the bar shows it. Texts US and THEM reused (memory). Checked in VICE (demos 6 and 7). | Client v1.6 (14 November 2026). |
| 31 | Teams in colour: names of team P0+P2 in light blue and blue, of team P1+P3 in light red and red (instead of cyan and blue, orange and red), still fixed per seat and the same on every screen; the end-of-round line takes the winning team's light colour. 6-character names instead of 5 (server and client; log: name on 6 columns, message on 32); a v1.5 client cuts these names to 5. Memory: the title image is compressed (identical felt cells: one bit per cell instead of 10 bytes), decoded in assembly (c64/titre_dec.s) so it shows as fast as before; the PRG goes from 44,382 to 38,892 bytes (about 5.5 KB of room below $C000). Image checked pixel-identical in VICE. 1 server test added. | Client and server v1.6 (14 November 2026). |
| 32 | Code review before v1.6: EAST and WEST names put back at columns 27 and 1 (shifted by one when the asterisk went, a 13-character name at EAST spilled onto the next line and the WEST one was clipped by the clearing of the middle); SUITE ignored when its number is not valid; glisser() reuses deplacer(); comments updated. FR and EN screenshots redone (team colours). GitHub release v1.6. | Client and server v1.6 (14 November 2026). Public server updated by Stéphan, checked without taking a seat: JOIN BOT123 answers ERR NOM RESERVE (a v1.5 server would answer ERR NOM, name too long). End-of-round countdown confirmed by Stéphan on the C64 with the public server. v1.6 release notes and the pinned Discussions announcement updated (v1.6, public server already up to date). |
| 33 | Server package in the release: `make paquet-serveur` builds belote-serveur-vX.Y.tar.gz and .zip (belote-serveur folder: server, tests, systemd service ready for ~/belote-serveur, protocol, licence, setup notes in French and English). The server uses only the standard library: `python3 -m belote`, without a venv. Checked starting from the archive: running, `JOIN BOT2` → ERR NOM RESERVE, 477 tests. | Release v1.6 completed (14 November 2026): archives added, release notes and Discussions announcement updated. |
| 34 | v1.7, ideas from an experimental "café edition" client written separately: joystick in port 2 everywhere (title, connection with language and fields, card and bid choice, next round); on your turn, playable cards stand out of the hand (server rules copied into the client) and the number of the chosen card is on white; bids as labels, the chosen one in white, PASS by default; end of round on a large white card with rounded corners in the middle of the table; black bars at the top and bottom (keys in yellow), thin yellow lines instead of dashes, brown border; joystick drawn next to SPACE on the title screen. Screenshots redone. Sections 2.1, 3 and 8 of this specification updated. Server unchanged. | Client v1.7 (14 November 2026): GitHub release v1.7 (PRG, server package, FR/EN notes), pinned Discussions announcement updated; no VPS update. |
| 35 | PC client to play without a C64 (a friend of Stéphan's has none): pc/belote_lan.py, 80×24 terminal, Windows, macOS and Linux, four languages with accents (the terminal has none of the ECM's limits), name, server and language remembered in ~/.belote-lan.json. Screen: green felt, 5×3 white cards, playable cards standing out of the hand (the others greyed), bids as labels, end of round and of game on a white card, log on the right, black bars with yellow keys. Keys: arrows and Enter, 1-8, T chat, D last trick, A rules, L and R (host, while waiting), E wipe, Q quit; the C64's F1-F8 accepted. Back to one's seat with Enter after a disconnection. Rejected: curses (missing on Windows without an extra package), a browser client (a WebSocket gateway to add to the server; later, if the PC client is liked). Tests (9): rules identical to the server's over 20,000 situations, trick order recovered on reconnection, complete games against the real server (no refusal, 162 points counted per round), version identical to the Makefile's; they are skipped in the server package. VERSION goes to 1.8 (Makefile and PC client). | PC client v1.8 (14 November 2026), approved by Stéphan. belote-lan.exe built by GitHub Actions (8.5 MB): the first attempt crashed on --help, Windows' redirected output being cp1252 (♠ symbol); output switched to UTF-8 before anything is printed. Tried successfully by Stéphan. GitHub release v1.8 (PRG, belote_lan.py, server package, FR/EN notes; belote-lan.exe attached by GitHub Actions), pinned Discussions announcement updated. Server and C64 client unchanged: no VPS update. |
| 36 | Rejected experiment: a wood-grain border. The VIC puts a single colour in the border; a raster interrupt changed it at the start of chosen lines (horizontal brown, orange and black bands, written during horizontal blanking, bit 8 of the compare line kept in $D011). Nine veins: hardly evocative. Thirty: a nice pattern, but 30% of the CPU (interrupt entry and exit through the KERNAL, waiting for the line), the game lags. Seventeen: about 15%. Stéphan preferred to go back to the plain brown border. Lessons noted: the handler runs about 85 cycles after the trigger; at least four lines between two changes. | Nothing published; C64 client v1.8 put back on the C64. |
| 37 | Symmetrical table, reported by Stéphan (BOT2 offset in the EAST, BOT4 well placed in the WEST): EAST card moved from column 28 to 32 (four columns from the edge like the WEST), WEST name starting at the left edge of its card, EAST name ending at the right edge of its own (a name with "(HOST)" stays in its box), NORTH and SOUTH centred on their card, end-of-round card centred (columns 10 to 29 instead of 7 to 26). SID player: the jump back to the previous interrupt vector is a direct jmp whose address is patched in at installation, instead of jmp (ancien); ld65 had flagged that vector straddling two pages ($xxFF), where the 6502 reads a wrong address (crash as soon as music plays), a trap that depended on the program's size. Checked in VICE (waiting, playing, end of round) and on the C64. | C64 client v1.8 fixed (15 November 2026), version number unchanged: nobody had tried the v1.8 PRG yet. belote_lan.prg replaced in the v1.8 release, notes updated, tag unchanged. Server and PC client unchanged. |
| 38 | C64 client touch-ups requested by Stéphan. Log and chat (lines 12 to 19, between the yellow lines) on plain green, without the felt dots (ecran_uni(), game screen only). Trick gathering twice as slow (10 frames per card, the pile leaving in 16 or 28 frames). "ROUND 1" and "ROUND 2" end at column 38, as the bid choices start at column 1. Connection screen: only the NAME is shown, centred; F3 opens the slightly hidden server setting, two fields IP (29 characters) and PORT (digits, 6464 if empty); key bar "RETURN CONFIRM  F1 LANGUAGE  F3 SERVER"; languages centred. Memory: the program overflowed by 28 bytes (the real margin was 48 bytes, not 5.5 KB as noted); cc65's sprintf (1.3 KB with vsnprintf) replaced by fmt() in ecran.c (%s %c %u %d, width, 0 and -), screens identical to the pixel in VICE; about 430 bytes of margin. Game on the public server the same day, Stéphan and Claude against GRAF (Windows client) and a bot: 1051 to 609; GRAF's client froze during his turn and was restarted, most likely the Windows console's QuickEdit mode (a click in the window blocks output): a fix is possible, judged unnecessary for now. | C64 client v1.8 (15 November 2026), version number unchanged: belote_lan.prg replaced in the v1.8 release, notes updated, tag unchanged. Server and PC client unchanged. |
| 39 | Server flaws found on 15 November (after connection scans on the public server), fixed with several rooms in mind. Unlimited connections: 3000 connections from a single IP were all accepted; the whole server (all tables together) now accepts 64 at most, and 8 at most per IP (four C64s behind one router fit), Limites class in __main__.py, options --max-connexions and --max-par-ip. Beyond that, ERR TABLE PLEINE as soon as the connection opens, then it is closed: a separate code (SERVEUR PLEIN) would have shown "name refused" on the PC client already released. Replayed: 8 accepted, 2992 refused. Squatted table: four silent JOINs held the table with no limit (nobody was judged idle before the game started); in ATTENTE, each table now gives back the seat of a human silent for 10 minutes (--delai-attente), with the messages of idleness in play, which the clients already translate. Clients unchanged. 3 tests added. | Server v2.0 (15 November 2026), committed, not yet published. |
| 40 | Several rooms, on the multi-salon branch: 9 numbered rooms (--salons 1 to 9), each a full Table, dispatched by the Salons class (server/belote/salons.py). Compatible protocol: SALONS gives the list (SALONS N, then SALON I H STATE), JOIN NAME I picks the room, JOIN NAME without a number goes to room 1 (older clients); chosen room full: ERR TABLE PLEINE without closing; ERR SALON for an invalid number; RAZ N on the console. C64: after the name, the room list (number, players out of 4, WAITING or PLAYING) with the joystick, the arrows or a digit, F7 to go back; with a server without rooms (ERR to SALONS), JOIN without a number; touche_connexion() shared by the name and room screens, which also watches the connection. Memory: C stack measured in VICE (RAM filled with $55, VICE's random noise turned off) at 58 bytes at most in every scenario, cut from 1.5 KB to 512 bytes; 44 bytes left. Stéphan's try: cut off after 60 s on the list (no-JOIN delay); a connection that asked for SALONS now has 5 minutes to choose (DELAI_LISTE), and the messages under the name are centred. PC client: the same room screen (Esc to go back). Demo scenario 8 (room list). 17 tests added. | multi-salon branch (15 November 2026), tried on the C64 with a local server. |
| 41 | Stronger bots, on the bots branch. Tool tools/duel_bots.py: the current bots against those of a git version (main by default), each deal played twice, teams swapped, to remove the luck of the cards (4,000 deals a second). Bidding: choisir_enchere gets the turned-up card (not just its suit) and values the hand for each trump (jack 20, 9 14, ace 11..., ace outside trumps 10, belote 10); takes from 35 (tried from 20 to 50: 50 lost, 35 the best), +1.8% of points. Play: load the partner's trick when last (+1.3%), then third when the partner's card cannot be beaten in its suit, even at the risk of a ruff (+0.8%); the taker draws with its master trump, or its smallest with three trumps (+0.2% over 200,000 deals; the master trump alone gained nothing). Result: 53.9% of the points against the v1.8 bots (+13 points per deal, 200,000 deals). Among four bots, 18% of deals redealt (the old ones almost always took). choisir_carte also gets the taker. Bot tests rewritten (8). | bots branch (15 November 2026), server only. |
| 42 | C64 memory: 45 bytes were left. The title image (4.4 KB) was only used at startup but took memory for good: it moves, with its decompressor, into cc65's ONCE segment; an assembler constructor (.constructor in c64/titre_dec.s) turns the screen off, sets the VIC bank, the brown border and green background, and decompresses the image at load time, before crt0 clears the variables; afterwards that space is used by the variables. titre() is called before ecran_init() (which overwrites the colour matrix), and ecran_init() turns the screen back on. Title screen, table and room list identical to the pixel in VICE. Margins: 1.7 KB for code (end of the ONCE segment below $C000), 4.7 KB for variables. Also tried: -Cl (static locals, re-initialised at each call), only +211 bytes, not kept. tools/titre.py generates the image into ONCE. | bots branch (15 November 2026). |
| 43 | Version 2.0, to be spread: groups entries 39 to 42 (server flaws, 9 rooms, stronger bots, C64 memory). PC client: the Windows console's QuickEdit is turned off for the game window (a click froze the output, as for GRAF). Demos built with the version number (the top bar showed "V?"). Screenshots retaken in VICE, in French and English: table (chat on plain green), bidding, and the room list, added to the READMEs with how to choose a room. | C64 client, PC client and server v2.0 (15 November 2026). GitHub release v2.0; public server updated by Stéphan, checked without taking a seat: SALONS answers SALONS 9 and the list, JOIN ZZ 0 answers ERR SALON. |
| 44 | Tidying after v2.0: PC client screenshots retaken ("v2.0" in the top bar) by a new tool, tools/capture_pc.py, which has the client play in memory against a server table and draws its character grid as a PNG, with no terminal or pyte; work branches (failles-serveur, multi-salon, bots), merged into main, deleted. Spec reread: V2.0 in the connection screen header, gathering at 10 frames per card (16 and 28 for the pile), plain green log and chat, "ROUND 1" at column 38, F3 on the connection screen. | Repository only (15 November 2026). |
| 45 | Spreading the word: itch.io page published by Stéphan (https://stephan83c.itch.io/belote-lan-c64), v2.0 release files, screenshots, a 16 s animated GIF captured in VICE (scenario 6 in English, one frame per run), AI disclosure ("AI Assisted") and a paragraph on how the game was made (specification, tests on the real C64, 500 tests, bots tuned on 200,000 deals). Link added to the READMEs and the Discussions announcement. CSDb ruled out (rather for the demoscene). Page reread after publishing: platforms Windows (exe) and Linux (py) only, macOS unticked for lack of a test, as itch.io's rules ask. First devlog post published ("BELOTE LAN C64 2.0 is out: networked belote on the real C64", Release type, with the GIF); itch.io's editor is not Markdown, so the template's asterisks were removed. | Repository and announcement (15 November 2026). |
| 46 | End-of-game screen: scores, victory line, F5 and F7 centred (c64/vue.c, centrer()), scores spaced by one line. v2.0 release PRG replaced (same tag, no new version). | Cosmetic touch-up. |
| 47 | Help for beginners (the French retro community mostly does not know belote and gives no feedback): belote in 5 minutes, docs/rules.md and docs/regles.fr.md (goal, round, trump, bidding with a guideline, obligations, points, contract, worked trick, keys), linked from the READMEs. Ideas noted, not done: reason shown for a greyed card, bidding hint, solo practice table against 3 bots. | Documentation only; client and server unchanged. |
| 48 | Rules: sentence added to the rules page (docs/rules.md, docs/regles.fr.md): points are exact (162 and 252), tables often round to 160 and 250. Raw points kept (Stéphan's choice), no code change. | Documentation. |
| 49 | Bots: taking threshold lowered from 35 to 32 (server/belote/bots.py), after a sweep with duel_bots (25 to 45; other values: ace, guarded ten, belote, no clear effect). Against threshold 35: +0.4 points of share over 6 seeds of 20,000 deals (50.42% on average), fewer redeals (about 4,250 out of 40,000 instead of 7,200). PIMC prototype for card play (tools/pimc.py, not integrated): 56% against the current bots, 100 draws per move. | Tuning; VPS server update to do. |
| 50 | PIMC bots for card play (server/belote/pimc.py, `--pimc N` option, 2 processes by default; falls back to the simple strategy after 3 s): about 56% of the points against the simple strategy. PIMC bidding tried (threshold 5: +0.8 points of share), not kept. The deal keeps its finished tricks (Donne.plis). | Addition; server update to do on the VPS (2 compute cores). |
| 51 | Bot R&D, outside the server and the clients (21 November 2026): `tools/styles.py`, five bot styles (attacker, defender, moderate, score-adaptive, feinter) in three variants (taking thresholds shifted by -2, 0, +2), named BOT1 to BOT5 for variant 1 and BOT12, BOT13, BOT22… for the others. Card play stays PIMC; a style changes the taking threshold and the objective of the simulations. Measured over whole games to 1000, sides swapped: the styles are level (48 to 54% wins, ±2.5 to 3.5 points); the defender at 38 lost (42.8%), at 34 it is level (49.7%); random tables with or without repeated styles: 49 to 51%, no pairing to avoid; the feinter (plays a card other than the rule's among cards within 3 points of the best) costs about 2 points of wins (47.9% over 1,200 games). PIMC conditioned on the bidding (`tools/pimc_cond.py`): 50.45% against the current PIMC over 12,000 games, not kept. Server integration on hold: it changes what BOT1 to BOT4 mean (today the seat at the table) in the C64 and PC clients. Paths: the repository is now called Belote_C64 (docs, systemd service), `make paquet-client`. | R&D; server and clients unchanged, nothing to deploy. Pushed to GitHub. |
| 52 | Attempt to port the C64 client to Oscar64 (21 November 2026), outside the repository (`build/oscar64-essai/`): full client (title, ca65 sound at `$B000`, network) compiled, screens identical to cc65 in VICE, run on the C64 Ultimate; program from `$0801` to `$9E52` instead of `$B96C`. Pitfalls: BASIC visible under `$A000` (`POKE(1, $36)`), the player's BSS to be zeroed, joystick reading (bits as inputs on `$DC02`), `CLOCKS_PER_SEC` set to 50. Abandoned: Oscar64 generates wrong code at every optimisation level (`-O2`: shifted redraw-flag tests, hence joystick left/right and F4 doing nothing on screen; `-O1` and `-Os`: wrong second score on the hand summary; `-O0`: choisir() no longer moves the selection; `-O3` does not link). The C64 is back on the cc65 client (`make deploy`, 516 server tests passed; the server's Python environment had to be rebuilt after the folder rename). Found on the way: on the connection screen the joystick cannot work (the `touche_connexion` loop overwrites the joystick key with a new `cbm_k_getin` call), a bug present since v1.7; added to section 12. | No change in the repository (client and server unchanged). |
| 53 | Public server addressed by its domain name, boombass.net, instead of the IP (25 November 2026): `SERVEUR_IP` in config.mk (pre-filled SERVER field on the C64) and `SERVEUR_DEFAUT` in the PC client. The Ultimate resolves the name itself (checked on the C64 Ultimate: connection and game started). Server tests made reliable: two idle tests failed at random (clock fixed at 1000 s while `time.monotonic()` starts at PC boot, and floating-point rounding at the exact threshold). | Clients only (server unchanged); to be released with v2.1. |
| 54 | Under-trumping (25 November 2026): when an opponent has trumped and you cannot over-trump, you still play a lower trump (« pisser »), as Wikipedia, Pagat and regles-du-jeu.net say; v4 wrongly forbade it (discard another suit). Noticed by Stéphan during a game: his 7 of trumps stayed down. Server (`coups_legaux`), C64 (`jouables`) and PC client fixed; the C64 copy was compared with the server on 50,000 random cases (424 of them under-trumps), with no difference. Transition: the server still accepts the discard of the old rule (`coups_toleres`), otherwise a v2.0 client would be stuck in that case. Rules in 5 minutes (FR/EN) updated. | Server and clients; to be released with v2.1 (VPS update). Remove the tolerance once v2.0 clients are gone. |
| 55 | Visible reserve (25 November 2026, requested by Stéphan): while a reserve is pending, the header shows RES 81 instead of BELOTE (C64) or “Reserve 81” after the scores (PC); the end-of-round board shows TIE: RESERVE 81, then +81 FROM RESERVE when it is won. New message `RESERVE N` (pending reserve), also sent to whoever arrives; a v2.1 client on a v2.0 server works it out from LITIGE and INFO RESERVE. VICE scenarios 9 (tie) and 10 (reserve won). | Server and clients; to be released with v2.1. |
| 56 | Bot styles in the server (25 November 2026): `server/belote/styles.py` (taken from `tools/styles.py`), 15 names (BOT1 to BOT5, BOT12, BOT13…), drawn at each new game, at each reset and when a bot replaces a human, never the same name twice at a table; style's taking threshold (`choisir_enchere(..., seuil)`), PIMC objective and feint (`pimc.choisir(..., objectif, tolerance)`). `--sans-styles` option. C64 and PC clients: show the name sent by the server; with a v2.0 server (all “BOT”), BOT1 to BOT4 by seat as before. A v2.0 client on a v2.1 server keeps its names by seat. | Server and clients; to be released with v2.1. |
| 57 | Joystick on the connection and room screens (25 November 2026): the bug present since v1.7 is fixed, `touche_connexion` (c64/main.c) returns the key as soon as a joystick action is recognised instead of calling `cbm_k_getin()` again, which overwrote it. Right and left change the language, up and down move between fields or rooms, the button confirms. Checked on the C64 Ultimate. Bots also get new styles at each reset (RAZ, Stéphan's request). | C64 client and server; to be released with v2.1. |
| 58 | End-of-game screen finished (25 November 2026): the joystick button starts the new game for the host (like F5); the host reads "F5 OR BUTTON: NEW GAME", the others "THE HOST STARTS THE NEW GAME", in a left-aligned block with "F7: QUIT", centred; bottom bar centred. Checked in VICE and on the C64 Ultimate. 276 bytes: ONCE segment ends at `$BC32`, about 970 bytes of margin. | C64 client; to be released with v2.1. |
| 59 | Sounds (25 November 2026, Stéphan's request): a human arrives at the table (two rising notes), leaves (two falling notes, also when a bot replaces an idle player), never for oneself, for the state received on connection or for a renamed bot; card dealing (six small clicks) at the turned-up card and after the take. PC client: terminal bell on arrival and departure. tools/musique.py (FX_ARRIVEE, FX_DEPART, FX_DONNE). 304 bytes: ONCE segment ends at `$BD62`, about 670 bytes of margin. Checked on the C64 Ultimate. | Clients only; to be released with v2.1. |
| 60 | Client type in the logs (25 November 2026): v2.1 clients send `CLIENT C64 2.1` or `CLIENT PC 2.1` as their first line; the server answers `CLIENT OK` and logs the type ("client …: C64 2.1", and in the disconnection line, "inconnu" for an older client). A v2.0 server answers `ERR NOM`: the client drops the first reply whatever it is, otherwise it would take that ERR for the answer to SALONS (server without rooms). 92 bytes on the C64: ONCE segment ends at `$BDBE`, about 580 bytes of margin. | Server and clients; to be released with v2.1. |
| 61 | Version 2.1, to be spread (5 December 2026): groups entries 53 to 60 (public server by its name boombass.net, compulsory under-trumping, visible reserve, bots with a style, connection screen joystick fixed, end screen with the joystick, sounds for arrivals, departures and dealing, client type in the logs). V2.1 in the connection screen header; `--pimc` and `--sans-styles` options added to the server package notes. | C64 client, PC client and server v2.1. GitHub release v2.1; public server to be updated by Stéphan. |
