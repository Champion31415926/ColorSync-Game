# ColorSync-Game

A browser party game (色彩共鸣 / Color Sync) for two or more people. Each round, one player picks a color and describes it; the others try to find that color on a shared wheel. Closer guesses score more. The whole game is `index.html`.

The interface is in Chinese.

## How to play

1. Open the page on each device and enter a nickname (up to 12 characters).
2. One person chooses **创建房间** (Create room). The lobby shows a room id; tap it to copy.
3. Everyone else enters that id and chooses **加入** (Join).
4. The room creator chooses **开始游戏** (Start). The game requires at least two players.
5. Rounds rotate so each player describes once. The describer picks one of four colors. The page tells them to describe it to the group; that description is not sent by the game, so say it out loud or in another chat.
6. Everyone else taps the color wheel to guess. The describer chooses **公布答案** (Reveal).
7. A guess scores `floor(100 × e^(−0.01 × d))`, where `d` is the straight-line distance between the guess and the target in RGB (0–255 per channel). The describer scores the average of the guessers’ scores that round. A round score above 90 plays a short confetti burst.
8. After one round per player, the results screen ranks everyone and gives three awards from each player’s color distances (the describer’s own target is not counted):
   - **色彩大师** — lowest average distance
   - **离谱之王** — largest single distance
   - **运气选手** — highest variance
9. The room creator can start again. Leaving reloads the page.

The room creator’s browser holds the game. If that connection drops, other players are told and the page reloads. A player who leaves is not removed from the lobby.

## Run it

There is no install or build. Use a current browser with an internet connection.

Open `index.html` directly, or serve this folder with any static file server. The page loads PeerJS 1.4.7 from `unpkg.com` and connects players through PeerJS’s default public signaling service. Each joiner connects only to the room creator.

## Tech

- One static file: HTML, CSS, and vanilla JavaScript in `index.html`
- Canvas 2D color wheel. Horizontal position is hue (0–360°). Vertical position is lightness (60% at the top to 20% at the bottom). Saturation is always 100%.
- [PeerJS](https://peerjs.com/) 1.4.7 for WebRTC data connections. The room creator is the only source of game state and broadcasts it to the other players.
