# Spades Scorer

A standalone React application for scoring the card game Spades. This application helps you track bids, tricks, and scores throughout a game of Spades.

## Features

- **Team Setup**: Configure team names and player names
- **Bid Tracking**: Enter bids for each team per round
- **Trick Counting**: Track tricks taken by each team
- **Automatic Scoring**: Calculates scores based on Spades rules:
  - Made bid: 10 points per bid + 1 point per overtrick
  - Failed bid: -10 points per bid
- **Game Progress**: Tracks total scores and declares winner at 500 points
- **Score History**: View all previous rounds and scoring details
- **Responsive Design**: Works on desktop and mobile devices

## How to Run

### Option 1: Python HTTP Server (Recommended)
1. Open terminal in the `spades-scorer` directory
2. Run: `python3 -m http.server 3000`
3. Open your browser to `http://localhost:3000`

### Option 2: Node.js HTTP Server
1. Install a simple HTTP server: `npm install -g http-server`
2. Open terminal in the `spades-scorer` directory
3. Run: `http-server -p 3000`
4. Open your browser to `http://localhost:3000`

### Option 3: Direct File Opening
Simply open the `index.html` file directly in your web browser.

## How to Play/Score

### Spades Rules Summary
- Spades is played with 4 players in 2 teams
- Each round, teams bid on how many tricks they think they'll take
- There are 13 tricks total per round
- Teams must take at least as many tricks as they bid

### Using the Scorer

1. **Setup**: Enter team names and player names
2. **Start Game**: Click "Start Game" to begin
3. **Each Round**:
   - Enter each team's bid (0-13)
   - After playing the hand, enter tricks taken by each team
   - Tricks must total 13
   - Click "Submit Round" to calculate scores
4. **Game End**: First team to reach 500 points (or opponent reaches -500) wins

### Scoring Rules
- **Made Bid**: Team gets 10 × bid + 1 point per overtrick
- **Failed Bid**: Team loses 10 × bid points
- **Example**: Bid 4, took 6 tricks = 40 + 2 = 42 points
- **Example**: Bid 5, took 3 tricks = -50 points

## Technical Details

- Built with React 18 (via CDN)
- Uses Babel for JSX transformation
- No build process required - runs directly in browser
- Responsive CSS Grid layout
- Local state management (no persistence)

## Browser Compatibility

Works in all modern browsers that support:
- ES6+ JavaScript
- CSS Grid
- React 18

## License

MIT License - feel free to modify and use as needed.