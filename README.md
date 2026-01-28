<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Game Hub</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        :root {
            --primary: #6a11cb;
            --secondary: #2575fc;
            --dark: #1a1a2e;
            --light: #f8f9fa;
            --success: #28a745;
            --warning: #ffc107;
            --danger: #dc3545;
            --shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
            --radius: 12px;
        }
        
        body {
            background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
            color: var(--light);
            min-height: 100vh;
            padding-bottom: 40px;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        /* Header Styles */
        header {
            background: rgba(0, 0, 0, 0.7);
            backdrop-filter: blur(10px);
            padding: 20px 0;
            position: sticky;
            top: 0;
            z-index: 100;
            border-bottom: 2px solid rgba(106, 17, 203, 0.5);
        }
        
        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 28px;
            font-weight: 800;
            background: linear-gradient(to right, #6a11cb, #2575fc);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }
        
        .logo i {
            font-size: 32px;
        }
        
        nav ul {
            display: flex;
            list-style: none;
            gap: 25px;
        }
        
        nav a {
            color: var(--light);
            text-decoration: none;
            font-weight: 600;
            font-size: 18px;
            padding: 8px 16px;
            border-radius: 30px;
            transition: all 0.3s;
        }
        
        nav a:hover, nav a.active {
            background: linear-gradient(to right, #6a11cb, #2575fc);
        }
        
        /* Hero Section */
        .hero {
            text-align: center;
            padding: 60px 0 40px;
        }
        
        .hero h1 {
            font-size: 48px;
            margin-bottom: 15px;
            background: linear-gradient(to right, #6a11cb, #2575fc);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }
        
        .hero p {
            font-size: 20px;
            max-width: 800px;
            margin: 0 auto 30px;
            color: #b8b8d1;
            line-height: 1.6;
        }
        
        /* Game Categories */
        .categories {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin-bottom: 40px;
            flex-wrap: wrap;
        }
        
        .category-btn {
            padding: 12px 25px;
            background: rgba(255, 255, 255, 0.1);
            border: none;
            color: white;
            border-radius: 30px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
        }
        
        .category-btn:hover, .category-btn.active {
            background: linear-gradient(to right, #6a11cb, #2575fc);
            transform: translateY(-3px);
        }
        
        /* Game Grid */
        .game-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 25px;
            margin-bottom: 50px;
        }
        
        .game-card {
            background: rgba(255, 255, 255, 0.08);
            border-radius: var(--radius);
            overflow: hidden;
            box-shadow: var(--shadow);
            transition: all 0.3s;
            border: 1px solid rgba(106, 17, 203, 0.2);
        }
        
        .game-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.3);
            border-color: rgba(106, 17, 203, 0.6);
        }
        
        .game-thumbnail {
            height: 180px;
            background-size: cover;
            background-position: center;
            position: relative;
        }
        
        .game-thumbnail::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            height: 60%;
            background: linear-gradient(to top, rgba(26, 26, 46, 0.9), transparent);
        }
        
        .game-info {
            padding: 20px;
        }
        
        .game-title {
            font-size: 22px;
            margin-bottom: 10px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .game-category {
            display: inline-block;
            padding: 4px 12px;
            background: rgba(37, 117, 252, 0.2);
            border-radius: 20px;
            font-size: 14px;
            margin-bottom: 15px;
        }
        
        .game-description {
            color: #b8b8d1;
            margin-bottom: 20px;
            line-height: 1.5;
            font-size: 15px;
        }
        
        .play-btn {
            display: block;
            width: 100%;
            padding: 12px;
            background: linear-gradient(to right, #6a11cb, #2575fc);
            color: white;
            border: none;
            border-radius: 8px;
            font-weight: 700;
            font-size: 16px;
            cursor: pointer;
            transition: all 0.3s;
        }
        
        .play-btn:hover {
            opacity: 0.9;
            transform: scale(1.03);
        }
        
        /* Game Area */
        .game-area {
            background: rgba(0, 0, 0, 0.4);
            border-radius: var(--radius);
            padding: 30px;
            margin-top: 30px;
            display: none;
            box-shadow: var(--shadow);
            border: 1px solid rgba(106, 17, 203, 0.3);
        }
        
        .game-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 25px;
            padding-bottom: 15px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .back-to-games {
            background: rgba(255, 255, 255, 0.1);
            border: none;
            color: white;
            padding: 10px 20px;
            border-radius: 30px;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 8px;
            font-weight: 600;
            transition: all 0.3s;
        }
        
        .back-to-games:hover {
            background: rgba(255, 255, 255, 0.2);
        }
        
        .game-container {
            min-height: 400px;
            display: flex;
            justify-content: center;
            align-items: center;
        }
        
        /* Individual Game Styles */
        #ticTacToeGame .board {
            display: grid;
            grid-template-columns: repeat(3, 100px);
            grid-gap: 10px;
            margin: 0 auto;
        }
        
        .cell {
            width: 100px;
            height: 100px;
            background: rgba(255, 255, 255, 0.05);
            border-radius: 8px;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 40px;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s;
        }
        
        .cell:hover {
            background: rgba(106, 17, 203, 0.2);
        }
        
        .cell.x {
            color: #6a11cb;
        }
        
        .cell.o {
            color: #2575fc;
        }
        
        #memoryGame .board {
            display: grid;
            grid-template-columns: repeat(4, 100px);
            grid-gap: 15px;
            margin: 0 auto;
        }
        
        .memory-card {
            width: 100px;
            height: 120px;
            perspective: 1000px;
            cursor: pointer;
        }
        
        .memory-card-inner {
            position: relative;
            width: 100%;
            height: 100%;
            text-align: center;
            transition: transform 0.6s;
            transform-style: preserve-3d;
        }
        
        .memory-card.flipped .memory-card-inner {
            transform: rotateY(180deg);
        }
        
        .memory-card-front, .memory-card-back {
            position: absolute;
            width: 100%;
            height: 100%;
            -webkit-backface-visibility: hidden;
            backface-visibility: hidden;
            border-radius: 8px;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 40px;
            font-weight: bold;
        }
        
        .memory-card-front {
            background: linear-gradient(135deg, #6a11cb, #2575fc);
            color: white;
        }
        
        .memory-card-back {
            background: white;
            color: #1a1a2e;
            transform: rotateY(180deg);
        }
        
        #snakeGame .game-board {
            border: 2px solid rgba(106, 17, 203, 0.5);
            border-radius: 8px;
            background: rgba(0, 0, 0, 0.3);
        }
        
        #clickSpeedGame .click-area {
            width: 300px;
            height: 300px;
            background: rgba(106, 17, 203, 0.2);
            border-radius: 50%;
            display: flex;
            justify-content: center;
            align-items: center;
            margin: 0 auto;
            cursor: pointer;
            transition: all 0.2s;
            border: 3px solid rgba(106, 17, 203, 0.5);
        }
        
        #clickSpeedGame .click-area:active {
            transform: scale(0.95);
        }
        
        /* Game Stats */
        .game-stats {
            display: flex;
            justify-content: center;
            gap: 30px;
            margin-top: 25px;
            flex-wrap: wrap;
        }
        
        .stat {
            background: rgba(255, 255, 255, 0.05);
            padding: 15px 25px;
            border-radius: var(--radius);
            text-align: center;
            min-width: 150px;
        }
        
        .stat-value {
            font-size: 32px;
            font-weight: 800;
            background: linear-gradient(to right, #6a11cb, #2575fc);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }
        
        .stat-label {
            font-size: 14px;
            color: #b8b8d1;
            margin-top: 5px;
        }
        
        /* Footer */
        footer {
            text-align: center;
            margin-top: 60px;
            color: #b8b8d1;
            padding-top: 30px;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .footer-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 20px;
        }
        
        .social-icons {
            display: flex;
            gap: 20px;
        }
        
        .social-icons a {
            color: #b8b8d1;
            font-size: 20px;
            transition: all 0.3s;
        }
        
        .social-icons a:hover {
            color: #6a11cb;
            transform: translateY(-3px);
        }
        
        /* Responsive Design */
        @media (max-width: 768px) {
            .header-content {
                flex-direction: column;
                gap: 15px;
            }
            
            nav ul {
                gap: 10px;
                flex-wrap: wrap;
                justify-content: center;
            }
            
            .hero h1 {
                font-size: 36px;
            }
            
            .game-grid {
                grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            }
            
            #ticTacToeGame .board {
                grid-template-columns: repeat(3, 80px);
            }
            
            .cell {
                width: 80px;
                height: 80px;
            }
            
            #memoryGame .board {
                grid-template-columns: repeat(4, 70px);
                grid-gap: 10px;
            }
            
            .memory-card {
                width: 70px;
                height: 90px;
            }
            
            .footer-content {
                flex-direction: column;
            }
        }
        
        @media (max-width: 480px) {
            .categories {
                gap: 8px;
            }
            
            .category-btn {
                padding: 8px 16px;
                font-size: 14px;
            }
            
            .hero h1 {
                font-size: 28px;
            }
            
            .hero p {
                font-size: 16px;
            }
            
            #ticTacToeGame .board {
                grid-template-columns: repeat(3, 70px);
            }
            
            .cell {
                width: 70px;
                height: 70px;
                font-size: 32px;
            }
            
            #memoryGame .board {
                grid-template-columns: repeat(4, 60px);
            }
            
            .memory-card {
                width: 60px;
                height: 75px;
            }
        }
    </style>
</head>
<body>
    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo">
                    <i class="fas fa-gamepad"></i>
                    <span>GameHub</span>
                </div>
                <nav>
                    <ul>
                        <li><a href="#home" class="active">Home</a></li>
                        <li><a href="#games">Games</a></li>
                        <li><a href="#about">About</a></li>
                        <li><a href="#contact">Contact</a></li>
                    </ul>
                </nav>
            </div>
        </div>
    </header>

    <main class="container">
        <section id="home" class="hero">
            <h1>Play Free Online Games</h1>
            <p>Welcome to GameHub! Enjoy a collection of fun, interactive games that you can play directly in your browser. No downloads required!</p>
            
            <div class="categories">
                <button class="category-btn active" data-category="all">All Games</button>
                <button class="category-btn" data-category="puzzle">Puzzle</button>
                <button class="category-btn" data-category="arcade">Arcade</button>
                <button class="category-btn" data-category="strategy">Strategy</button>
                <button class="category-btn" data-category="classic">Classic</button>
            </div>
        </section>

        <section id="games">
            <div class="game-grid">
                <!-- Tic Tac Toe -->
                <div class="game-card" data-category="classic" data-game="ticTacToe">
                    <div class="game-thumbnail" style="background: linear-gradient(135deg, #6a11cb, #2575fc);">
                        <div style="position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); font-size: 80px; color: white;">
                            <i class="fas fa-times"></i><i class="fas fa-circle" style="margin-left: -20px; opacity: 0.7;"></i>
                        </div>
                    </div>
                    <div class="game-info">
                        <div class="game-title">
                            <span>Tic Tac Toe</span>
                            <span><i class="fas fa-star" style="color: #ffc107;"></i> 4.5</span>
                        </div>
                        <div class="game-category">Classic</div>
                        <p class="game-description">The classic 3x3 grid game where two players take turns marking X and O. Get three in a row to win!</p>
                        <button class="play-btn" data-game="ticTacToe">Play Now</button>
                    </div>
                </div>
                
                <!-- Memory Game -->
                <div class="game-card" data-category="puzzle" data-game="memoryGame">
                    <div class="game-thumbnail" style="background: linear-gradient(135deg, #11998e, #38ef7d);">
                        <div style="position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); font-size: 80px; color: white;">
                            <i class="fas fa-brain"></i>
                        </div>
                    </div>
                    <div class="game-info">
                        <div class="game-title">
                            <span>Memory Cards</span>
                            <span><i class="fas fa-star" style="color: #ffc107;"></i> 4.3</span>
                        </div>
                        <div class="game-category">Puzzle</div>
                        <p class="game-description">Test your memory by matching pairs of cards. Find all matching pairs in the fewest moves possible.</p>
                        <button class="play-btn" data-game="memoryGame">Play Now</button>
                    </div>
                </div>
                
                <!-- Snake Game -->
                <div class="game-card" data-category="arcade" data-game="snakeGame">
                    <div class="game-thumbnail" style="background: linear-gradient(135deg, #f46b45, #eea849);">
                        <div style="position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); font-size: 80px; color: white;">
                            <i class="fas fa-snake"></i>
                        </div>
                    </div>
                    <div class="game-info">
                        <div class="game-title">
                            <span>Snake</span>
                            <span><i class="fas fa-star" style="color: #ffc107;"></i> 4.7</span>
                        </div>
                        <div class="game-category">Arcade</div>
                        <p class="game-description">Control a snake to eat food and grow longer. Avoid hitting the walls or your own tail!</p>
                        <button class="play-btn" data-game="snakeGame">Play Now</button>
                    </div>
                </div>
                
                <!-- Click Speed Test -->
                <div class="game-card" data-category="arcade" data-game="clickSpeedGame">
                    <div class="game-thumbnail" style="background: linear-gradient(135deg, #8e2de2, #4a00e0);">
                        <div style="position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); font-size: 80px; color: white;">
                            <i class="fas fa-mouse-pointer"></i>
                        </div>
                    </div>
                    <div class="game-info">
                        <div class="game-title">
                            <span>Click Speed Test</span>
                            <span><i class="fas fa-star" style="color: #ffc107;"></i> 4.2</span>
                        </div>
                        <div class="game-category">Arcade</div>
                        <p class="game-description">Test how fast you can click! Click as many times as you can within 10 seconds.</p>
                        <button class="play-btn" data-game="clickSpeedGame">Play Now</button>
                    </div>
                </div>
                
                <!-- More games can be added here -->
            </div>
        </section>

        <!-- Game Area (Hidden by default) -->
        <section class="game-area" id="gameArea">
            <div class="game-header">
                <button class="back-to-games">
                    <i class="fas fa-arrow-left"></i> Back to Games
                </button>
                <h2 id="currentGameTitle">Game Title</h2>
                <div></div> <!-- Empty div for spacing -->
            </div>
            
            <div class="game-container" id="gameContainer">
                <!-- Game will be loaded here -->
            </div>
            
            <div class="game-stats" id="gameStats">
                <!-- Game stats will be loaded here -->
            </div>
        </section>
    </main>

    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="copyright">
                    <p>&copy; 2023 GameHub. All rights reserved.</p>
                </div>
                <div class="social-icons">
                    <a href="#"><i class="fab fa-twitter"></i></a>
                    <a href="#"><i class="fab fa-facebook"></i></a>
                    <a href="#"><i class="fab fa-instagram"></i></a>
                    <a href="#"><i class="fab fa-youtube"></i></a>
                </div>
            </div>
            <p style="margin-top: 20px; font-size: 14px;">Designed with <i class="fas fa-heart" style="color: #dc3545;"></i> for game enthusiasts everywhere</p>
        </div>
    </footer>

    <script>
        // DOM Elements
        const gameArea = document.getElementById('gameArea');
        const gameContainer = document.getElementById('gameContainer');
        const gameStats = document.getElementById('gameStats');
        const currentGameTitle = document.getElementById('currentGameTitle');
        const backToGamesBtn = document.querySelector('.back-to-games');
        const playButtons = document.querySelectorAll('.play-btn');
        const categoryButtons = document.querySelectorAll('.category-btn');
        const gameCards = document.querySelectorAll('.game-card');
        
        // Game State Variables
        let currentGame = null;
        let ticTacToeState = {
            board: ['', '', '', '', '', '', '', '', ''],
            currentPlayer: 'X',
            gameActive: true,
            scores: { X: 0, O: 0, draws: 0 }
        };
        
        let memoryGameState = {
            cards: ['🍎', '🍌', '🍒', '🍇', '🍉', '🍓', '🥝', '🍑', '🍎', '🍌', '🍒', '🍇', '🍉', '🍓', '🥝', '🍑'],
            flippedCards: [],
            matchedPairs: 0,
            moves: 0,
            gameActive: true
        };
        
        let snakeGameState = {
            snake: [{x: 10, y: 10}],
            food: {x: 5, y: 5},
            direction: 'right',
            gridSize: 20,
            score: 0,
            gameActive: false,
            gameLoop: null
        };
        
        let clickSpeedState = {
            clicks: 0,
            timeLeft: 10,
            gameActive: false,
            timer: null
        };
        
        // Event Listeners
        document.addEventListener('DOMContentLoaded', () => {
            // Play button event listeners
            playButtons.forEach(button => {
                button.addEventListener('click', (e) => {
                    const game = e.target.getAttribute('data-game');
                    loadGame(game);
                });
            });
            
            // Back to games button
            backToGamesBtn.addEventListener('click', () => {
                gameArea.style.display = 'none';
                document.getElementById('games').scrollIntoView({ behavior: 'smooth' });
            });
            
            // Category filter buttons
            categoryButtons.forEach(button => {
                button.addEventListener('click', () => {
                    // Update active button
                    categoryButtons.forEach(btn => btn.classList.remove('active'));
                    button.classList.add('active');
                    
                    // Filter games
                    const category = button.getAttribute('data-category');
                    filterGames(category);
                });
            });
            
            // Initialize games
            shuffleMemoryCards();
        });
        
        // Filter games by category
        function filterGames(category) {
            gameCards.forEach(card => {
                if (category === 'all' || card.getAttribute('data-category') === category) {
                    card.style.display = 'block';
                } else {
                    card.style.display = 'none';
                }
            });
        }
        
        // Load Game Function
        function loadGame(game) {
            currentGame = game;
            gameArea.style.display = 'block';
            gameContainer.innerHTML = '';
            gameStats.innerHTML = '';
            
            // Scroll to game area
            gameArea.scrollIntoView({ behavior: 'smooth' });
            
            // Load the selected game
            switch(game) {
                case 'ticTacToe':
                    loadTicTacToe();
                    break;
                case 'memoryGame':
                    loadMemoryGame();
                    break;
                case 'snakeGame':
                    loadSnakeGame();
                    break;
                case 'clickSpeedGame':
                    loadClickSpeedGame();
                    break;
            }
            
            // Update game title
            const gameTitle = document.querySelector(`[data-game="${game}"] .game-title span`).textContent;
            currentGameTitle.textContent = gameTitle;
        }
        
        // Tic Tac Toe Game
        function loadTicTacToe() {
            // Reset game state if needed
            if (!ticTacToeState.gameActive) {
                ticTacToeState.board = ['', '', '', '', '', '', '', '', ''];
                ticTacToeState.currentPlayer = 'X';
                ticTacToeState.gameActive = true;
            }
            
            // Create game board
            const board = document.createElement('div');
            board.className = 'board';
            
            for (let i = 0; i < 9; i++) {
                const cell = document.createElement('div');
                cell.className = `cell ${ticTacToeState.board[i].toLowerCase()}`;
                cell.textContent = ticTacToeState.board[i];
                cell.setAttribute('data-index', i);
                
                cell.addEventListener('click', () => handleTicTacToeClick(i, cell));
                board.appendChild(cell);
            }
            
            gameContainer.appendChild(board);
            
            // Create game stats
            gameStats.innerHTML = `
                <div class="stat">
                    <div class="stat-value">${ticTacToeState.scores.X}</div>
                    <div class="stat-label">Player X Wins</div>
                </div>
                <div class="stat">
                    <div class="stat-value">${ticTacToeState.scores.O}</div>
                    <div class="stat-label">Player O Wins</div>
                </div>
                <div class="stat">
                    <div class="stat-value">${ticTacToeState.scores.draws}</div>
                    <div class="stat-label">Draws</div>
                </div>
                <div class="stat">
                    <div class="stat-value">${ticTacToeState.currentPlayer}</div>
                    <div class="stat-label">Current Player</div>
                </div>
            `;
        }
        
        function handleTicTacToeClick(index, cell) {
            if (!ticTacToeState.gameActive || ticTacToeState.board[index] !== '') return;
            
            // Update board
            ticTacToeState.board[index] = ticTacToeState.currentPlayer;
            cell.textContent = ticTacToeState.currentPlayer;
            cell.classList.add(ticTacToeState.currentPlayer.toLowerCase());
            
            // Check for win or draw
            if (checkTicTacToeWin()) {
                ticTacToeState.gameActive = false;
                ticTacToeState.scores[ticTacToeState.currentPlayer]++;
                setTimeout(() => {
                    alert(`Player ${ticTacToeState.currentPlayer} wins!`);
                    resetTicTacToe();
                }, 100);
                return;
            }
            
            if (checkTicTacToeDraw()) {
                ticTacToeState.gameActive = false;
                ticTacToeState.scores.draws++;
                setTimeout(() => {
                    alert("It's a draw!");
                    resetTicTacToe();
                }, 100);
                return;
            }
            
            // Switch player
            ticTacToeState.currentPlayer = ticTacToeState.currentPlayer === 'X' ? 'O' : 'X';
            
            // Update stats
            document.querySelectorAll('.stat-value')[3].textContent = ticTacToeState.currentPlayer;
        }
        
        function checkTicTacToeWin() {
            const winPatterns = [
                [0, 1, 2], [3, 4, 5], [6, 7, 8], // rows
                [0, 3, 6], [1, 4, 7], [2, 5, 8], // columns
                [0, 4, 8], [2, 4, 6] // diagonals
            ];
            
            return winPatterns.some(pattern => {
                const [a, b, c] = pattern;
                return ticTacToeState.board[a] && 
                       ticTacToeState.board[a] === ticTacToeState.board[b] && 
                       ticTacToeState.board[a] === ticTacToeState.board[c];
            });
        }
        
        function checkTicTacToeDraw() {
            return ticTacToeState.board.every(cell => cell !== '');
        }
        
        function resetTicTacToe() {
            ticTacToeState.board = ['', '', '', '', '', '', '', '', ''];
            ticTacToeState.currentPlayer = 'X';
            ticTacToeState.gameActive = true;
            loadTicTacToe();
        }
        
        // Memory Game
        function shuffleMemoryCards() {
            for (let i = memoryGameState.cards.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [memoryGameState.cards[i], memoryGameState.cards[j]] = [memoryGameState.cards[j], memoryGameState.cards[i]];
            }
        }
        
        function loadMemoryGame() {
            shuffleMemoryCards();
            memoryGameState.flippedCards = [];
            memoryGameState.matchedPairs = 0;
            memoryGameState.moves = 0;
            memoryGameState.gameActive = true;
            
            // Create game board
            const board = document.createElement('div');
            board.className = 'board';
            
            memoryGameState.cards.forEach((emoji, index) => {
                const card = document.createElement('div');
                card.className = 'memory-card';
                card.setAttribute('data-index', index);
                
                card.innerHTML = `
                    <div class="memory-card-inner">
                        <div class="memory-card-front">?</div>
                        <div class="memory-card-back">${emoji}</div>
                    </div>
                `;
                
                card.addEventListener('click', () => handleMemoryCardClick(index, card));
                board.appendChild(card);
            });
            
            gameContainer.appendChild(board);
            
            // Create game stats
            gameStats.innerHTML = `
                <div class="stat">
                    <div class="stat-value">${memoryGameState.matchedPairs}</div>
                    <div class="stat-label">Matched Pairs</div>
                </div>
                <div class="stat">
                    <div class="stat-value">${memoryGameState.moves}</div>
                    <div class="stat-label">Moves</div>
                </div>
                <div class="stat">
                    <div class="stat-value">8</div>
                    <div class="stat-label">Total Pairs</div>
                </div>
                <div class="stat">
                    <button class="play-btn" style="width: auto; padding: 10px 20px;" onclick="resetMemoryGame()">Reset Game</button>
                </div>
            `;
        }
        
        function handleMemoryCardClick(index, card) {
            if (!memoryGameState.gameActive || 
                memoryGameState.flippedCards.length >= 2 || 
                card.classList.contains('flipped') || 
                card.classList.contains('matched')) return;
            
            // Flip the card
            card.classList.add('flipped');
            memoryGameState.flippedCards.push({index, card});
            
            // Check for match if two cards are flipped
            if (memoryGameState.flippedCards.length === 2) {
                memoryGameState.moves++;
                updateMemoryStats();
                
                const [card1, card2] = memoryGameState.flippedCards;
                const isMatch = memoryGameState.cards[card1.index] === memoryGameState.cards[card2.index];
                
                if (isMatch) {
                    memoryGameState.matchedPairs++;
                    card1.card.classList.add('matched');
                    card2.card.classList.add('matched');
                    memoryGameState.flippedCards = [];
                    
                    // Check for win
                    if (memoryGameState.matchedPairs === 8) {
                        memoryGameState.gameActive = false;
                        setTimeout(() => {
                            alert(`Congratulations! You won in ${memoryGameState.moves} moves!`);
                        }, 500);
                    }
                } else {
                    memoryGameState.gameActive = false;
                    setTimeout(() => {
                        card1.card.classList.remove('flipped');
                        card2.card.classList.remove('flipped');
                        memoryGameState.flippedCards = [];
                        memoryGameState.gameActive = true;
                    }, 1000);
                }
            }
        }
        
        function updateMemoryStats() {
            document.querySelectorAll('.stat-value')[0].textContent = memoryGameState.matchedPairs;
            document.querySelectorAll('.stat-value')[1].textContent = memoryGameState.moves;
        }
        
        function resetMemoryGame() {
            loadMemoryGame();
        }
        
        // Snake Game
        function loadSnakeGame() {
            // Stop any existing game loop
            if (snakeGameState.gameLoop) {
                clearInterval(snakeGameState.gameLoop);
            }
            
            // Reset game state
            snakeGameState = {
                snake: [{x: 10, y: 10}],
                food: generateFood(),
                direction: 'right',
                gridSize: 20,
                score: 0,
                gameActive: false,
                gameLoop: null
            };
            
            // Create game board
            const canvas = document.createElement('canvas');
            canvas.id = 'snakeCanvas';
            canvas.width = 400;
            canvas.height = 400;
            canvas.style.border = '2px solid rgba(106, 17, 203, 0.5)';
            canvas.style.borderRadius = '8px';
            canvas.style.backgroundColor = 'rgba(0, 0, 0, 0.3)';
            
            gameContainer.innerHTML = '';
            gameContainer.appendChild(canvas);
            
            // Create game stats and controls
            gameStats.innerHTML = `
                <div class="stat">
                    <div class="stat-value" id="snakeScore">0</div>
                    <div class="stat-label">Score</div>
                </div>
                <div class="stat">
                    <div class="stat-value" id="snakeLength">1</div>
                    <div class="stat-label">Snake Length</div>
                </div>
                <div class="stat">
                    <div class="stat-value" id="snakeHighScore">0</div>
                    <div class="stat-label">High Score</div>
                </div>
                <div class="stat">
                    <button class="play-btn" style="width: auto; padding: 10px 20px;" id="startSnakeBtn">Start Game</button>
                </div>
            `;
            
            // Draw initial state
            drawSnake();
            
            // Add event listeners for controls
            document.getElementById('startSnakeBtn').addEventListener('click', startSnakeGame);
            document.addEventListener('keydown', handleSnakeKeyPress);
            
            // Control buttons for mobile
            const controlDiv = document.createElement('div');
            controlDiv.style.marginTop = '20px';
            controlDiv.style.display = 'flex';
            controlDiv.style.flexDirection = 'column';
            controlDiv.style.alignItems = 'center';
            controlDiv.style.gap = '10px';
            
            controlDiv.innerHTML = `
                <div>
                    <button style="padding: 10px 20px; margin: 5px; font-size: 20px;" id="upBtn">↑</button>
                </div>
                <div>
                    <button style="padding: 10px 20px; margin: 5px; font-size: 20px;" id="leftBtn">←</button>
                    <button style="padding: 10px 20px; margin: 5px; font-size: 20px;" id="downBtn">↓</button>
                    <button style="padding: 10px 20px; margin: 5px; font-size: 20px;" id="rightBtn">→</button>
                </div>
            `;
            
            gameContainer.appendChild(controlDiv);
            
            // Mobile control event listeners
            document.getElementById('upBtn').addEventListener('click', () => changeSnakeDirection('up'));
            document.getElementById('leftBtn').addEventListener('click', () => changeSnakeDirection('left'));
            document.getElementById('downBtn').addEventListener('click', () => changeSnakeDirection('down'));
            document.getElementById('rightBtn').addEventListener('click', () => changeSnakeDirection('right'));
        }
        
        function drawSnake() {
            const canvas = document.getElementById('snakeCanvas');
            const ctx = canvas.getContext('2d');
            
            // Clear canvas
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            
            // Draw food
            ctx.fillStyle = '#dc3545';
            ctx.fillRect(
                snakeGameState.food.x * snakeGameState.gridSize, 
                snakeGameState.food.y * snakeGameState.gridSize, 
                snakeGameState.gridSize, 
                snakeGameState.gridSize
            );
            
            // Draw snake
            snakeGameState.snake.forEach((segment, index) => {
                ctx.fillStyle = index === 0 ? '#28a745' : '#20c997';
                ctx.fillRect(
                    segment.x * snakeGameState.gridSize, 
                    segment.y * snakeGameState.gridSize, 
                    snakeGameState.gridSize, 
                    snakeGameState.gridSize
                );
                
                // Draw snake border
                ctx.strokeStyle = '#1a1a2e';
                ctx.strokeRect(
                    segment.x * snakeGameState.gridSize, 
                    segment.y * snakeGameState.gridSize, 
                    snakeGameState.gridSize, 
                    snakeGameState.gridSize
                );
            });
        }
        
        function generateFood() {
            let food;
            let onSnake;
            
            do {
                onSnake = false;
                food = {
                    x: Math.floor(Math.random() * (400 / snakeGameState.gridSize)),
                    y: Math.floor(Math.random() * (400 / snakeGameState.gridSize))
                };
                
                // Check if food is on snake
                for (let segment of snakeGameState.snake) {
                    if (segment.x === food.x && segment.y === food.y) {
                        onSnake = true;
                        break;
                    }
                }
            } while (onSnake);
            
            return food;
        }
        
        function startSnakeGame() {
            if (snakeGameState.gameActive) return;
            
            snakeGameState.gameActive = true;
            document.getElementById('startSnakeBtn').textContent = 'Restart Game';
            
            // Start game loop
            snakeGameState.gameLoop = setInterval(updateSnake, 150);
        }
        
        function updateSnake() {
            if (!snakeGameState.gameActive) return;
            
            // Get head position
            const head = {...snakeGameState.snake[0]};
            
            // Update head position based on direction
            switch(snakeGameState.direction) {
                case 'up': head.y--; break;
                case 'down': head.y++; break;
                case 'left': head.x--; break;
                case 'right': head.x++; break;
            }
            
            // Check for collision with walls
            if (head.x < 0 || head.x >= 400/snakeGameState.gridSize || 
                head.y < 0 || head.y >= 400/snakeGameState.gridSize) {
                gameOverSnake();
                return;
            }
            
            // Check for collision with self
            for (let segment of snakeGameState.snake) {
                if (head.x === segment.x && head.y === segment.y) {
                    gameOverSnake();
                    return;
                }
            }
            
            // Add new head
            snakeGameState.snake.unshift(head);
            
            // Check for food collision
            if (head.x === snakeGameState.food.x && head.y === snakeGameState.food.y) {
                snakeGameState.score += 10;
                snakeGameState.food = generateFood();
                updateSnakeStats();
            } else {
                // Remove tail if no food eaten
                snakeGameState.snake.pop();
            }
            
            // Draw updated game
            drawSnake();
        }
        
        function handleSnakeKeyPress(e) {
            if (!snakeGameState.gameActive) return;
            
            switch(e.key) {
                case 'ArrowUp': changeSnakeDirection('up'); break;
                case 'ArrowDown': changeSnakeDirection('down'); break;
                case 'ArrowLeft': changeSnakeDirection('left'); break;
                case 'ArrowRight': changeSnakeDirection('right'); break;
            }
        }
        
        function changeSnakeDirection(newDirection) {
            // Prevent reversing direction
            const oppositeDirections = {
                'up': 'down',
                'down': 'up',
                'left': 'right',
                'right': 'left'
            };
            
            if (oppositeDirections[newDirection] !== snakeGameState.direction) {
                snakeGameState.direction = newDirection;
            }
        }
        
        function updateSnakeStats() {
            document.getElementById('snakeScore').textContent = snakeGameState.score;
            document.getElementById('snakeLength').textContent = snakeGameState.snake.length;
            
            // Update high score
            const highScore = localStorage.getItem('snakeHighScore') || 0;
            if (snakeGameState.score > highScore) {
                localStorage.setItem('snakeHighScore', snakeGameState.score);
                document.getElementById('snakeHighScore').textContent = snakeGameState.score;
            } else {
                document.getElementById('snakeHighScore').textContent = highScore;
            }
        }
        
        function gameOverSnake() {
            snakeGameState.gameActive = false;
            clearInterval(snakeGameState.gameLoop);
            alert(`Game Over! Your score: ${snakeGameState.score}`);
        }
        
        // Click Speed Game
        function loadClickSpeedGame() {
            clickSpeedState.clicks = 0;
            clickSpeedState.timeLeft = 10;
            clickSpeedState.gameActive = false;
            
            // Create click area
            const clickArea = document.createElement('div');
            clickArea.className = 'click-area';
            clickArea.id = 'clickArea';
            
            const clickText = document.createElement('div');
            clickText.id = 'clickText';
            clickText.style.fontSize = '24px';
            clickText.style.fontWeight = 'bold';
            clickText.style.textAlign = 'center';
            clickText.innerHTML = 'Click to Start!<br><span style="font-size: 16px;">Click as fast as you can for 10 seconds</span>';
            
            clickArea.appendChild(clickText);
            gameContainer.innerHTML = '';
            gameContainer.appendChild(clickArea);
            
            // Create game stats
            gameStats.innerHTML = `
                <div class="stat">
                    <div class="stat-value" id="clickCount">0</div>
                    <div class="stat-label">Clicks</div>
                </div>
                <div class="stat">
                    <div class="stat-value" id="timeLeft">10</div>
                    <div class="stat-label">Seconds Left</div>
                </div>
                <div class="stat">
                    <div class="stat-value" id="cps">0.0</div>
                    <div class="stat-label">Clicks Per Second</div>
                </div>
                <div class="stat">
                    <div class="stat-value" id="highScore">0</div>
                    <div class="stat-label">High Score</div>
                </div>
            `;
            
            // Add click event listener
            clickArea.addEventListener('click', handleClickSpeedClick);
        }
        
        function handleClickSpeedClick() {
            if (!clickSpeedState.gameActive) {
                // Start the game
                clickSpeedState.gameActive = true;
                clickSpeedState.clicks = 0;
                clickSpeedState.timeLeft = 10;
                
                // Update UI
                document.getElementById('clickText').innerHTML = 'CLICK!<br><span style="font-size: 16px;">Keep clicking!</span>';
                document.getElementById('clickArea').style.background = 'rgba(220, 53, 69, 0.3)';
                
                // Start timer
                clickSpeedState.timer = setInterval(() => {
                    clickSpeedState.timeLeft--;
                    document.getElementById('timeLeft').textContent = clickSpeedState.timeLeft;
                    
                    if (clickSpeedState.timeLeft <= 0) {
                        endClickSpeedGame();
                    }
                }, 1000);
                
                return;
            }
            
            // Increment clicks
            clickSpeedState.clicks++;
            document.getElementById('clickCount').textContent = clickSpeedState.clicks;
            
            // Calculate CPS
            const timeElapsed = 10 - clickSpeedState.timeLeft;
            const cps = timeElapsed > 0 ? (clickSpeedState.clicks / timeElapsed).toFixed(1) : '0.0';
            document.getElementById('cps').textContent = cps;
            
            // Update high score
            const highScore = localStorage.getItem('clickHighScore') || 0;
            if (clickSpeedState.clicks > highScore) {
                localStorage.setItem('clickHighScore', clickSpeedState.clicks);
                document.getElementById('highScore').textContent = clickSpeedState.clicks;
            }
        }
        
        function endClickSpeedGame() {
            clearInterval(clickSpeedState.timer);
            clickSpeedState.gameActive = false;
            
            // Update UI
            document.getElementById('clickText').innerHTML = `Time's Up!<br><span style="font-size: 16px;">You clicked ${clickSpeedState.clicks} times</span>`;
            document.getElementById('clickArea').style.background = 'rgba(106, 17, 203, 0.2)';
            
            // Show final score
            setTimeout(() => {
                alert(`Game Over! You clicked ${clickSpeedState.clicks} times (${(clickSpeedState.clicks/10).toFixed(1)} clicks per second)`);
            }, 500);
        }
    </script>
</body>
</html>
